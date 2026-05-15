# Timer Future

## Experiment 1.2: Understanding how it works

After adding a `println!` right after `spawner.spawn(...)`, the program was run with:

```bash
cargo run -q
```

Result:

![Experiment 1.2 terminal output](assets/img.png)

The output starts with `hey hey!` because `spawner.spawn(...)` only creates the
task and sends it to the executor's queue. It does not immediately run the async
block. The main function continues to the next statement, so the line after
`spawn` is printed first.

After `drop(spawner)`, `executor.run()` starts receiving and polling queued
tasks. The async task then prints `howdy!`, waits for `TimerFuture` to complete,
gets woken up by the timer thread, and finally prints `done!`.
