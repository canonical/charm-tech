# OP098 — Testing Pebble service and check behaviour

| Field | Value |
| --- | --- |
| Status | Approved |
| Type | Implementation |
| Created | Jul 31, 2026 |

*There's a proof-of-concept implementation on the `tonyandrewmeyer/operator` fork PRs [#29](https://github.com/tonyandrewmeyer/operator/pull/29), [#30](https://github.com/tonyandrewmeyer/operator/pull/30), [#33](https://github.com/tonyandrewmeyer/operator/pull/33) and [#34](https://github.com/tonyandrewmeyer/operator/pull/34).*

## Abstract

`ops.testing` treats a container's Pebble as stored state. This means that a service the charm starts always starts, a check's status never changes, only the charm can create a notice, and the output state shows where each service ended up but not how it got there. So the code that handles a misbehaving workload, which is often the code most worth testing, can't be unit tested without monkeypatching.

This spec lets a test declare what the workload does (a service that fails to start or exits later, a service that sends a notice, a check that comes up on the third poll), and `ops.testing` then does what Pebble would do in response. It also records what the charm asked Pebble to do, so a restart can be told apart from a start, and makes a check's change look like real Pebble's.

To some extent, it's a collection of related improvements and fixes, each that can land independently.

## Rationale

#### Distinguishing a restart from a start

If a charm restarts its service (on a configuration change, for example), and a later edit to the charm replaces that `restart()` with `start()`, this introduces a bug. Pebble does nothing for the `start`, because the service is already running. The `ops.testing` output state can't show this mistake, because the service is `ACTIVE` either way.

Charms that want to test that they restart a service currently monkeypatch `ops.model.Container.restart`, including the four `airflow-core-operators` charms, `postgresql-k8s-operator`, `kafka-operator` and `zookeeper-operator`. We would prefer to provide features rather than requiring charms to monkeypatch (which also tie the tests to Ops implementation details).

#### Testing what the charm does when the workload doesn't come up

128 of the 641 charm repositories surveyed (see [*Survey basis*](#survey-basis)) catch `ops.pebble.ChangeError` outside their tests, but only 11 of them mention it in a test. In ops.testing a service always starts, so there's no way to reach that code. Where it is tested, it's by patching. `cos-coordinated-workers` replaces `ops.model.Container.restart` with a function that raises, so the error doesn't look like it does when provided by Pebble.

#### Testing a charm whose layer has dependencies

A layer can say that one service requires another, or starts before or after it, but `ops.testing` doesn't model this. Only the named service changes status, so a charm that relies on `requires` to bring up a sidecar can't see in a test that the sidecar came up.

This matters more once a service can fail, because the charm then needs to know what happened to the services that depend on the one that failed.

#### Testing a charm that waits for a check

A charm that polls a health check until the workload is ready can only be tested against one outcome, because the initial `CheckInfo`'s status is constant for the whole run. To test both "still coming up" and "up" needs a check whose status can change.

A charm that sets `on-check-failure` is relying on Pebble to recover the workload. 19 of the surveyed repositories do, including `datahub-k8s-operator` and `mediawiki-k8s-operator`. However, `ops.testing` doesn't model the recovery, so the most a test can currently do is assert that the plan asks for it.

#### Testing a charm that responds to its workload

A workload can notify Pebble once it's ready, and the charm then handles a `pebble-custom-notice` event on a later run. Only seven of the surveyed repositories do this (`k6-k8s-operator` and `notary-k8s-operator` for example), but we encourage it, since there's no "workload ready" event and some services take a long time to become ready after they start.

`ops.testing` can include such a notice in the input state, but the test cannot produce one during the run. Currently, k6's tests hand-build the notice that the previous run should have produced, which tests the handler but not that starting the service is what produces the notice.

#### What charms do instead today

Mostly these are not tested today, or left to integration tests, where a workload failure is slow and potentially awkward to arrange. Where there are these tests, they typically assert on the plan: 44 of the surveyed repositories compare a plan or layer against an expected dictionary. That covers what the charm intended, but not what happens when the workload doesn't cooperate.

Asserting on the plan suits a reconciler charm, which writes a plan and lets Pebble decide what to restart, and this spec doesn't change our recommendation of that approach. Recording the charm's operations is the only way to observe a restart that Pebble does itself, which a reconciler charm relies on more than a delta one.

## Specification

This specification copies the design principle that `Exec` established: the test declares what the workload does, and `ops.testing` doesn't try to simulate the workload or derive its behaviour from the plan. What `ops.testing` does reproduce is Pebble's own reaction to what was declared, because that's deterministic and is what a charm actually has to handle.

#### Notices a charm records survive the run

Currently, notices that the charm records with `pebble.notify()` are visible to the charm through `get_notices()` while the run is in progress, but are dropped from the output state. They should survive the run, as they do in Pebble.

A test that asserted the old empty `notices` on the output container would change. I couldn't find any examples of tests that did this in our corpus of known charms.

#### Declaring what a service does when it starts

`testing.Container` gets a `service_behaviours` frozen set, mirroring `execs`. Each `ServiceBehaviour` says what happens when the charm starts one named service, and a container holds at most one per service. Unlike `Exec`, this isn't strict: a service with no declared behaviour acts as `ServiceBehaviour('<service>')` would, with every field at its default. It runs, as it does today, so existing tests are unaffected. The cost is that a typo in a service name silently does nothing. A consistency check can't catch it, because the charm may add the layer with that service during the run.

```py
def test_workload_fails_to_start():
    ctx = testing.Context(MyCharm)
    container = testing.Container(
        'workload',
        can_connect=True,
        layers={'base': layer},
        service_behaviours={
            testing.ServiceBehaviour('myapp', start=testing.ServiceStart.FAILS),
        },
    )
    state_out = ctx.run(ctx.on.config_changed(), testing.State(containers={container}))
    assert isinstance(state_out.unit_status, testing.BlockedStatus)
```

`ServiceStart` has three members:

* `RUNS`: the service comes up and stays up. This is the default.
* `FAILS`: the service never comes up, and `start()`, `restart()`, `replan()` and `autostart()` raise `ops.pebble.ChangeError`, as real Pebble does.
* `EXITS`: the service comes up, and exits some time later. The call that started it succeeds, and the crash shows up in the status afterwards.

This follows Pebble, which treats a start as successful once the service has stayed up for one second (and, for a service that latches on checks, once those checks have passed). A charm handles `FAILS` and `EXITS` differently (an exception to catch, or a status to notice on a later hook), so a test needs to be able to ask for either.

Two optional fields refine these. `failure_mode` says how a `FAILS` service fails: `CRASH` (the default, where the command runs and exits immediately) or `EXEC_ERROR` (the command can't be run, for example because the binary is missing). `exit_code` says whether an `EXITS` service exits cleanly (`SUCCESS`) or not (`FAILURE`, the default).

The resulting status is derived from the plan, as Pebble derives it:

| Declared | Status |
| :---- | :---- |
| `FAILS` with `CRASH`, or `EXITS` with `FAILURE` | Follows `on-failure`: `ERROR` for ignore, 'backoff' for restart |
| `FAILS` with `EXEC_ERROR` | `INACTIVE` |
| `EXITS` with `SUCCESS` | Follows `on-success`: `INACTIVE` for ignore, 'backoff' for restart. |
| `FAILS` with `CRASH`, or `EXITS` where the action is a shutdown | `ERROR`, then the container becomes unreachable (see [*Limitations*](#limitations)) |

With restart, Pebble restarts the service after the backoff delay, and because it never came up, waits for the okay delay and any latch checks again. That happens after the hook, so a test that cares about it sets the service up in the next run's input state.

A `FAILS` service raises a `ChangeError` with the same text, change kind, summary and tasks that Pebble gives. Other services started in the same call still come up.

#### Declaring the notices a service sends

A `ServiceBehaviour` can say what the workload notifies Pebble about when it starts:

```py
testing.ServiceBehaviour('myapp', emits=[testing.Notice('example.com/started')])
```

The notices are recorded whenever the service starts, and are visible to the charm during the run and in the output state, so the output can be fed straight into the run that handles the notice:

```py
state_out = ctx.run(ctx.on.config_changed(), state_in)
container_out = state_out.get_container('workload')
(notice,) = container_out.notices

ctx.run(
    ctx.on.pebble_custom_notice(container=container_out, notice=notice),
    state_out,
)
```

If a service `FAILS`, then the notices are not emitted. The type, key and data come from the declared `Notice`, and Pebble's rules assign the rest, so starting a service twice gives one notice with two occurrences.

#### Following the layer's dependency rules

`ops.testing` follows Pebble's service manager for the services around the ones the charm names. These rules apply whether or not any `ServiceBehaviour` is declared, so they're the only part of this spec that can change what an existing test sees. A layer with no `requires`, `before` or `after` is unaffected.

##### Ordering

The tasks in a start change, and the lines in a `ChangeError`, follow `before` and `after`, with Pebble's alphabetical tie-break for any pair the layer leaves unordered. A stop change uses the reverse order. `stop_services` gets a real task list (one `stop` task per service) where today it has none.

##### Membership

Starting a service also starts every service it transitively `requires`. Stopping a service also stops every service that transitively requires it. `restart` stops only the named services, then starts them along with everything they require. `before` and `after` don't affect which services are included, and `requires` doesn't affect the order they start in. Without an `after`, a required service can start after the service that requires it, because of the alphabetical tie-break.

##### Holding

Pebble groups a change's tasks into lanes, one per set of services connected by requires, and runs each lane in order. When a task fails, every later task in its lane is held: the task status is `Hold`, and the service stays `INACTIVE`, emits nothing, and isn't named in the error. Other lanes carry on. Because the rule follows the lane rather than the `requires` edges, a later service is held even if what it requires didn't fail, and a `FAILS` service behind an earlier failure is held rather than failing. Services related only by before or after aren't held.

For example, with `app` requiring `db`, a `db` that fails to start leaves `app` held:

```py
layer = pebble.Layer({
    'services': {
        'db': {'override': 'replace', 'command': 'db', 'startup': 'enabled'},
        'app': {
            'override': 'replace',
            'command': 'app',
            'startup': 'enabled',
            'requires': ['db'],
            'after': ['db'],
        },
    },
})

def test_app_held_when_db_fails():
    ctx = testing.Context(MyCharm)
    container = testing.Container(
        'workload',
        can_connect=True,
        layers={'base': layer},
        service_behaviours={
            testing.ServiceBehaviour('db', start=testing.ServiceStart.FAILS),
        },
    )
    state_out = ctx.run(
        ctx.on.pebble_ready(container),
        testing.State(containers={container})
    )
    statuses = state_out.get_container('workload').service_statuses
    assert statuses['db'] == 'backoff'
    assert statuses['app'] == pebble.ServiceStatus.INACTIVE
```

The test assumes `MyCharm` replans on `pebble_ready` and catches the `ChangeError`.

##### Loops

`add_layer` rejects a plan whose services form a `before`/`after` loop, raising the same "400 Bad Request" as Pebble. A test that currently asserts that a `requires` service stayed `INACTIVE` after its dependency started, or that a loop was accepted, would change, but neither is a state real Pebble can be in.

#### Declaring what a check does over a run

`CheckBehaviour` lets a test give a check a sequence of statuses instead of a single frozen one:

```py
testing.Container(
    'workload',
    check_infos={testing.CheckInfo('up-check', status=pebble.CheckStatus.UP)},
    check_behaviours={
        testing.CheckBehaviour(
            'up-check',
            statuses=[
                pebble.CheckStatus.DOWN,
                pebble.CheckStatus.DOWN,
                pebble.CheckStatus.UP,
            ],
        ),
    },
)
```

The seeded `CheckInfo` is the check's state before the first read, and each read of that check moves one entry along the sequence. A `CheckBehaviour` needs a `CheckInfo` for the same check, which still gives the check's level, startup and threshold. A check whose status doesn't need to change doesn't need a `CheckBehaviour`. Once the sequence runs out, the last entry repeats, so the test doesn't have to count reads exactly.

Advancing on reads rather than on service operations is a deliberate choice. In real Pebble a check's status changes when its own period elapses. Starting, stopping or replanning a service doesn't change it. `ops.testing` has no clock, so a read is the closest observable stand-in for time passing. Tying the sequence to service operations would model a causal link that doesn't exist, and would leave a polling handler seeing one frozen value. The cost is that reads are no longer side-effect free: a handler that logs the status and then branches on it consumes two entries.

The failure and success counts, the change ID and the `change-update` notices all follow from the declared statuses, derived as Pebble derives them.

An optional `failure_message` sets what Pebble puts in the failed change's error and task log (such as 'exit status 1'), which a charm reporting why a check failed has to read.

As with services, this isn't strict: a check with no declared behaviour keeps its seeded status.

#### Inspecting what the charm asked Pebble to do

The service statuses in the output state say where the workload ended up. A per-container operation history on `Context` says how it got there, following the `exec_history` precedent:

```py
state_out = ctx.run(ctx.on.config_changed(), state_in)
assert ctx.service_history['workload'] == [testing.ServiceOp('restart', ('myapp',))]
```

This is what distinguishes a `start()` from a `restart()`, and makes ordering assertions possible. `ctx.get_service_history('workload', service='myapp')` filters it to one service.

For `replan` and `autostart`, the recorded services are those with `startup: enabled` at the time of the call, including any already running. Calls that fail with `ConnectionError` aren't recorded.

`add_layer_history` records `Container.add_layer()` calls in the same shape, so a test can assert on layer ordering as well.

The history is on `Context` rather than the output `Container` because it would have no meaning on an input `Container`.

#### Modelling what Pebble does on its own

A service can name a check in its `on-check-failure`, and Pebble restarts the service when the check goes down. With `CheckBehaviour`, a test can make the check go down and see the restart in the history:

```py
layer = pebble.Layer({
    'services': {
        'myapp': {
            'override': 'replace',
            'command': 'myapp',
            'startup': 'enabled',
            'on-check-failure': {'up-check': 'restart'},
        },
    },
    'checks': {
        'up-check': {'override': 'replace', 'http': {'url': 'http://localhost:8080/health'}},
    },
})

def test_pebble_restarts_myapp_when_check_fails():
    ctx = testing.Context(MyCharm)  # Reads up-check in update-status.
    container = testing.Container(
        'workload',
        can_connect=True,
        layers={'base': layer},
        service_statuses={'myapp': pebble.ServiceStatus.ACTIVE},
        check_infos={testing.CheckInfo('up-check', status=pebble.CheckStatus.UP)},
        check_behaviours={
            testing.CheckBehaviour('up-check', statuses=[pebble.CheckStatus.DOWN]),
        },
    )
    ctx.run(ctx.on.update_status(), testing.State(containers={container}))
    assert ctx.service_history['workload'] == [
        testing.ServiceOp('restart', ('myapp',), caused_by='up-check'),
    ]
```

`caused_by` is the check whose failure made Pebble act, or `None` (the default) when the charm made the call.

The history is the only place this shows: the service ends up `ACTIVE` again and Pebble records no change for the restart, so the output state looks the same either way.

The action fires once each time the check goes down, not on every read while it stays down.

Pebble acts on a service that's running, in backoff, or exited, and ignores the failure otherwise. This spec models only the running case, which is the one charms `set on-check-failure` for. The other two need a service that's already crashed or in backoff when the check goes down.

#### Services that latch on checks

A service can name checks in its `on-check-success` with the latch action, and Pebble then doesn't count the service as started until each of those checks has passed a run that began after the one-second okay delay (this is new behaviour that is spec'd but not released at the time of writing). Pebble runs these checks separately from the check's normal runs, so a latch doesn't change the check's status, counts or change, and `CheckBehaviour` plays no part in it.

By default the latch passes, so a latching service with no declared behaviour starts as any other service does. A test can declare the two other outcomes on the ServiceBehaviour:

```py
testing.ServiceBehaviour('myapp', latches=False)
testing.ServiceBehaviour(
    'myapp',
    start=testing.ServiceStart.FAILS,
    failure_mode=testing.ServiceFailureMode.CRASH_WHILE_LATCHING
)
```

With `latches=False` the checks never pass. Pebble has no timeout for this, so the start change stays `Doing`, the call raises `ops.pebble.TimeoutError`, the service reports `ACTIVE` with `latching` set, and later services in its lane don't start. `CRASH_WHILE_LATCHING` raises a `ChangeError` with Pebble's text for a service that exits with a nonzero code while latching, and is only valid for a service with a latch. The resulting status follows `on-failure`, as it does for `CRASH`.

`on-check-failure` is ignored while a service is latching, just as Pebble ignores it. `add_layer` rejects an `on-check-success` action other than `latch` or `ignore` (including an empty one), or one naming a check that isn't in the plan, the way Pebble does.

#### Making a check's change look like Pebble's

A charm reporting why a check failed reads the check's change, and the change Scenario and Harness produce doesn't currently look like Pebble's. Both should give:

* Pebble's summary, such as 'Perform exec check "up"', rather than the bare check name.
* One task with the change's kind and summary, rather than none.
* A change that `get_change(info.change_id)` can find, with no ready time while it's `Doing`, and no change at all for an inactive check.
* For a stopped check, a change settled at `Done` and no change ID, rather than an aborted change and an empty-string ID.
* For a freshly started check, both counts reset, not just the failure count.

These are fixes, so they apply to Harness too (Scenario and Harness currently share a lot of mock Pebble code, so this is cheaper than excluding Harness). Everything else in this spec is Scenario only.

### Limitations

`ops.testing` has no clock, and this spec doesn't propose adding one. A check advances on reads, so it remains the case that nothing can express "after thirty seconds".

The workload isn't simulated. A check's status is declared, not derived from the plan or an `Exec` handler, because deriving it would need a workload mock with its own API.

The shutdown policies stop Pebble itself. When one is triggered, the service behaves as it otherwise would (a `FAILS` service still raises `ChangeError`, with Pebble's "will shutdown" text), and then the container is unreachable: any later Pebble call in the run raises `ops.pebble.ConnectionError`, and the output container has `can_connect=False`. The container restarting comes after the hook, so a test that cares about it sets that up in the next run's input state.

Service logs aren't modelled, because ops has no API for a charm to read them.

## Further Information

### Alternatives considered

Issue #1427 suggests a `restarted` flag on the output container. That only answers whether a restart happened, not in what order, to which services, or whether Pebble or the charm did it, and it can't grow to cover those.

The dependency rules could be left out, since reproducing them starts to look like simulating Pebble. But the line this spec draws is between the workload, which the test declares, and Pebble, which `ops.testing` already stands in for. Holding a dependant when its dependency fails is Pebble's behaviour, and leaving it out would mean every test author needs to re-derive Pebble's rules by hand.

Check status could be derived from the plan or from `Exec` handlers. That ties checks to exec mocking, doesn't work for HTTP or TCP checks, and still can't express a check that's down and then comes up.

Check status could advance on service operations rather than on reads. This reads naturally ("restart the service and the check recovers") but models a causal link that real Pebble doesn't have, and leaves a polling handler seeing a single frozen value.

### Survey basis

The counts come from grepping a local mirror of 641 public charm repositories. They're rough: each repository counts once, a monorepo counts as one, and catching `ChangeError` is only a proxy for handling a failed Pebble operation. They show which situations charms get into, not precise numbers. If anything, the 128-against-11 gap is understated, since mentioning `ChangeError` in a test file is a generous reading of testing it.

### Public API changes

This lists every public name that will be added or changed. The new `ops.testing` names will be exported from both `ops.testing` and `scenario`. The rest of this spec (the dependency rules, the shutdown policies, notices surviving the run, and the changes for checks) changes behaviour, but not any signatures.

```py
# New in ops.testing.

class ServiceStart(enum.Enum):
    """What happens when the charm asks Pebble to start a service."""

    RUNS = 'runs'
    FAILS = 'fails'
    EXITS = 'exits'

class ServiceFailureMode(enum.Enum):
    """How a ServiceStart.FAILS service fails to start."""

    CRASH = 'crash'
    EXEC_ERROR = 'exec-error'
    CRASH_WHILE_LATCHING = 'crash-while-latching'

class ServiceExitCode(enum.Enum):
    """Whether a ServiceStart.EXITS service exits cleanly."""

    SUCCESS = 'success'
    FAILURE = 'failure'

@dataclasses.dataclass(frozen=True)
class ServiceBehaviour:
    """How a Pebble service behaves when the charm starts it."""

    service_name: str
    start: ServiceStart = ServiceStart.RUNS
    # Ignored unless start is FAILS.
    failure_mode: ServiceFailureMode = ServiceFailureMode.CRASH
    # Ignored unless start is EXITS.
    exit_code: ServiceExitCode = ServiceExitCode.FAILURE
    emits: Sequence[Notice] = ()
    latches: bool = True

@dataclasses.dataclass(frozen=True)
class CheckBehaviour:
    """How a Pebble check's status changes as the charm reads it."""

    check_name: str
    # Must have at least one entry.
    statuses: Sequence[pebble.CheckStatus]
    failure_message: str | None = None

@dataclasses.dataclass(frozen=True)
class ServiceOp:
    """A service operation, made by the charm or by Pebble itself."""

    op: Literal['start', 'stop', 'restart', 'replan', 'autostart']
    services: tuple[str, ...]
    # The check that made Pebble act, or None when the charm made the call.
    caused_by: str | None = None

@dataclasses.dataclass(frozen=True)
class AddLayer:
    """A call to ops.Container.add_layer()."""

    label: str
    layer: pebble.Layer
    combine: bool = False

# Changed in ops.testing. Only new or changed members are shown.

class Container:
    # Widened from Mapping[str, pebble.ServiceStatus], for 'backoff'.
    service_statuses: Mapping[str, pebble.ServiceStatus | str]
    service_behaviours: frozenset[ServiceBehaviour]
    check_behaviours: frozenset[CheckBehaviour]

    def __init__(
        self,
        name: str,
        *,
        # Other arguments are unchanged.
        service_statuses: Mapping[str, pebble.ServiceStatus | str] = {},
        service_behaviours: Iterable[ServiceBehaviour] = (),
        check_behaviours: Iterable[CheckBehaviour] = (),
    ): ...

class Context:
    # Both are keyed by container name.
    service_history: dict[str, list[ServiceOp]]
    add_layer_history: dict[str, list[AddLayer]]

    def get_service_history(
        self, container: str, service: str | None = None
    ) -> list[ServiceOp]: ...

# Changed in ops.pebble, for services that latch on checks. Only new members
# are shown.

ServiceDict = TypedDict(
    'ServiceDict',
    {'on-check-success': dict[str, Any]},
    total=False,
)

class Service:
    on_check_success: dict[str, Any]

class ServiceInfo:
    latching: bool

    def __init__(
        self,
        name: str,
        startup: ServiceStartup | str,
        current: ServiceStatus | str,
        latching: bool = False,
    ): ...
```

#### Links

* [Add support for testing pebble services interaction](https://github.com/canonical/operator/issues/1427)
* [OP039: Process Execution Simulation in Ops Framework Testing](OP039-process-execution-simulation-in-ops-framework-testing.md), which established the "the test declares the outcome" precedent that this follows.
