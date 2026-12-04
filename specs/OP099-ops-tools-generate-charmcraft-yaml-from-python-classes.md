# OP099 — ops-tools: generate charmcraft YAML from Python classes

| Field | Value |
| --- | --- |
| Type | Implementation |
| Created | Jun 20, 2026 |

## Abstract

Charms can define their config options and action parameters as Python classes, and load them with `CharmBase.load_config()` and `ActionEvent.load_params()`. However, Juju and Charmcraft still need the same schema as YAML in `charmcraft.yaml`, so a charm that uses classes has two copies of the schema to keep in sync.

This spec proposes `ops-tools`, a small command-line package on PyPI that generates the `config` and `actions` YAML from those classes. The Python code becomes the single source of truth, and the YAML is a build artefact that CI can check.

## Rationale

We would like the source of truth to be in the charm code. Python is more expressive than the Juju config schema language or the JSON Schema subset used for action parameters, so the classes can carry more complex types and validation than the YAML can (this is also true for Starlark). The charm already needs the classes to load config and parameters at runtime, so the YAML is the copy that should be derived.

`ops-tools` will be a separate package rather than part of `ops`, for the same reasons that `ops-scenario` and `ops-tracing` are. It's only needed while developing and building the charm, not at runtime, so putting it in `ops` would add to every charm's dependencies for no benefit.

## Specification

#### Example

This config class:

```py
@dataclasses.dataclass(frozen=True, kw_only=True)
class Config:
    log_level: str = 'info'
    """The level to log at."""
    api_token: ops.Secret | None = None
    """A secret holding the workload's API token."""
```

generates:

```
config:
  options:
    log-level:
      type: string
      default: info
      description: The level to log at.
    api-token:
      type: secret
      description: A secret holding the workload's API token.
```

And this action class:

```py
class Compression(enum.Enum):
    GZ = 'gzip'
    BZ = 'bzip2'

@dataclasses.dataclass(frozen=True, kw_only=True)
class RunBackupAction:
    """Back up the database."""

    filename: str
    """The name of the backup file."""
    compression: Compression = Compression.GZ
    """The type of compression to use."""
```

generates:

```
actions:
  run-backup:
    description: Back up the database.
    params:
      filename:
        type: string
        description: The name of the backup file.
      compression:
        type: string
        description: The type of compression to use.
        default: gzip
        enum: [gzip, bzip2]
    required: [filename]
    additionalProperties: false
```

Underscores in config option and parameter names become hyphens, which is the reverse of what `load_config()` and `load_params()` do. The action name comes from the class name, converted to kebab case, without the `Action` suffix.

#### Command line

There will be a single `ops-tools` command with a subcommand for each operation:

```sh
uvx ops-tools generate-config --class Config
uvx ops-tools generate-actions --class '.+Action' --path charms/machine/ --out actions.yaml
```

A single entry point is easier to discover (`ops-tools --help` lists everything) and works neatly with `uvx`. It also leaves room for more subcommands later without adding more console scripts.

The flags are short: `--class` takes a class, `--path` is the charm's root directory (the current directory by default), and `--out` is the file to write the YAML to (`charmcraft.yaml` by default). The subcommand already says what's being generated, so the flags don't need to repeat it. `--class` can be given more than once. A class is either a bare name (looked up in `src/charm.py`), a `module:Class` reference for classes elsewhere in the charm, or a regular expression matching class names. The default values are shown above: `Config` for `generate-config` and `.+Action` (any class ending in "Action") for `generate-actions`. Bare names and regular expressions match classes that are defined in `src/charm.py` and also classes that it imports. A regular expression skips any class that another matched class inherits from, so a library base class that a charm imports only to subclass doesn't become an action of its own.

The class can come from anywhere importable, including a charm library. For example, a library could provide an action class that charms subclass or import into `src/charm.py`, or that they name with `module:Class`. An update to the library then flows through to the charm's YAML the next time `ops-tools` is run.

#### Generate or edit

`ops-tools` writes the generated YAML to the file specified by the `--out` flag, which is `charmcraft.yaml` by default. If `-` is passed as the value, then the output is written to `stdout`.

If the output file already exists (and is not `stdout`) then `ops-tools` will search for `config:` or `actions:` at the start of a line, remove that line onwards until the last line before a line that starts with non-whitespace and not `#`, and insert the generated YAML in its place. This is done with simple text replacement in local code, not using a YAML library (PyYAML does not support surgical editing, and we don't want to lose comments and ordering elsewhere in the file, and don't want to adopt a new library such as `ruamel.yaml`).

With `--check`, `ops-tools` doesn't write anything. Instead, it compares the generated YAML with the existing file, prints a diff if they differ, and exits with a non-zero status. This can be used in CI or a pre-commit hook to make sure that the YAML hasn't drifted from the classes.

In the future we hope that running this command can be done in a `charmcraft.yaml` part (or even one day as an option for a Charmcraft plugin). Writing a new file (even losing comments and other layout) works well for that use-case (where the `actions.yaml` or `config.yaml` file that is packed into the charm, and only used by Charmhub and Juju, not humans, would be the destination).

#### Types

Config options map Python types to Juju config types:

| Python | Juju |
| :---- | :---- |
| `str` | `string` |
| `int` | `int` |
| `float` | `float` |
| `bool` | `boolean` |
| `ops.Secret` | `secret` |

Action parameters map to JSON Schema types: `str` to `string`, `int` to `integer`, `float` to `number`, `bool` to `boolean`, and lists and tuples to `array` (with `items` set from the element type). An `enum.Enum` becomes a `string` with an `enum` list of the member values. Fields without a default are listed in `required`, and `additionalProperties` is always `false`.

Optional types (`X | None`) generate the type of `X`. A union of types that Juju can't express (such as `int | str`) will fall back to `string`.

Annotations can use the `a | b`, `Union[a, b]`, or `Optional` forms. Before Python 3.14, `typing.get_type_hints()` returns a different type for `a | b` than for the other two, so `ops-tools` will handle both. The documentation uses `a | b`, which is always available because `ops` requires Python 3.10 or later.

#### Descriptions

A field's explicit description will be used: `field(metadata={'description': ...})` for a dataclass, or `Field(description=...)` for a Pydantic model. If there isn't one, then we will fall back to the attribute docstring, which is found by parsing the class source. The class docstring is used for the action's description.

The docstring form is much nicer to write, but it's also the more fragile of the two: it relies on the source being available and on walking the AST correctly. We will test it explicitly against inherited fields (a parent class's docstring mustn't overwrite the child's), Pydantic models, and conditional imports. The documentation will recommend explicit descriptions for new code.

#### Pydantic

`ops-tools` will not require Pydantic as a dependency. The default install will handle dataclasses (and any other class that `load_config()` and `load_params()` support), and `pip install ops-tools[pydantic]` will add support for reading Pydantic field metadata directly. The import is lazy, so both code paths are always present and the extra only controls what's installed. For the same class, both paths must generate exactly the same YAML.

#### Packaging

The package will be `ops-tools` on PyPI, and the import name will be `ops_tools`. The first public version will be 3.0, and it will be released in lockstep with the other `ops` packages (matching the `ops` and `ops-tracing` version numbers). This is more for the convenience and simplicity of package management than because there is a tight connection between `ops-tools` and the others.

#### Implementation

The code will live in a new `tools/` directory in `canonical/operator`, alongside `testing/` and `tracing/`, and is composed of three main pieces of work:

1. Config generation, including description extraction and its tests, and tests that check the exact YAML output for a set of example classes.
2. Action generation, reusing the description extraction from the config generation.
3. Packaging: `pyproject.toml`, the `ops-tools` command and its subcommands, the Pydantic extra, a documentation page, and adding the package to the release process.

## Further Information

### Prior work

We prototyped this in [canonical/operator#1975](https://github.com/canonical/operator/pull/1975). The prototype worked, but it was too large to review well, and the discussion covered several unrelated design questions at once. We will implement this spec as a few smaller PRs instead.

### Out of scope

* Using the classes in `ops.testing`, for example to validate config in a state-transition test. It's likely that this would be done in future work.
* Generating any part of `charmcraft.yaml` other than `config` and `actions` (in particular, there's nothing for `requires` or `provides`).
