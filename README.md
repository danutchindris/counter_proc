# counter_proc

## Erlang Accelerator Sessions Coding Challenge

Write an Erlang module that starts a process which maintains a counter as a state:
* Name: `counter_proc`. Exports: `start/0`, `start/1` (initial value), `stop/1` (Pid).
* The process communicates via messages; no global state.
* Accepted messages (from any process):
    - `ping` -> reply pong to the sender.
    - `{inc, N}` where `N` is integer (allow negative) -> update state `State + N`, reply `ok`.
    - `get` -> reply `{ok, State}` to the sender.
    - `stop` → reply stopped then terminate gracefully.
    - Unexpected messages -> ignore and reply `{error, unsupported}`.
* Must be tail-recursive; keep state in a loop argument.
* Add input validation: if `{inc, N}` where `N` is not integer -> reply `{error, badarg}` (no state change).

Write another module that starts a process which starts another process and monitors it:
* Name: `restarter`. Exports: `start_link/1` (MFA), `status/1` (Pid), `stop/1` (Pid).
* State must contain `{Module, Function, Args}` (MFA) used to (re)spawn the child.
* On init: if no child is alive, `spawn_link` (or `spawn_monitor`) the child using the MFA.
* Choose one signal style and stick to it:
    - Monitor path: `erlang:monitor(process, ChildPid)`; handle `'DOWN'` messages.
    - Trap-exit path: `process_flag(trap_exit, true)`; handle `{'EXIT', ChildPid, Reason}`.
* if the child stops for any reason, restart it with the same MFA.
* `status/1` should return `{ok, ChildPid}` (alive) or `{restarting, Reason}` when between restarts.
* clean shutdown: on stop, stop monitoring/trapping, terminate the child (if alive), and exit normally.
Try not to use gen_server, and supervisor if you already know them.
