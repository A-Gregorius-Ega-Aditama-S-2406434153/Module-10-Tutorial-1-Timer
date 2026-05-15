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

## Experiment 1.3: Multiple Spawn and removing drop

In this experiment, the original spawned task is replicated into three spawned
tasks. Each task prints a `howdy` message, waits for the same two-second
`TimerFuture`, and then prints a matching `done` message.

Screenshot:

![Experiment 1.3 terminal output](assets/img_1.png)

Spawning multiple tasks puts all three tasks into the executor's queue. When
`executor.run()` starts, the executor polls each queued task once. That is why
all of the `howdy` messages appear before the timer finishes.

Each task then reaches `TimerFuture::new(...).await` and returns
`Poll::Pending`, so the executor stores the unfinished future back into the task.
After about two seconds, each timer thread wakes its task, the executor polls
the task again, and the `done` messages are printed.

The `drop(spawner)` line is commented out in this version. Because the original
`Spawner` still owns a sender side of the channel, the executor's
`ready_queue.recv()` call keeps waiting for more tasks after the three spawned
tasks finish. As a result, the visible output is printed, but the program does
not stop by itself until it is interrupted.
