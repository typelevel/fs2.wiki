Various combinators in scalaz-stream allows for merging processes. Process may terminate with certain reason expressed as `java.lang.Exception`. 

This document describes how the reasons are propagated in different combinators in scalaz-stream. 

Note that there is special algebra used to control Process flow (`scalaz.stream.Cause`): 

- `End` indicates the process terminated normally, and if possible other values may be emitted 
- `Kill` indicates the process has ben `killed` by some merging combinator (i.e. pipe, tee, wye, njoin) or forcefully by user and will just perform it's cleanup.  After performing its cleanup actions the process terminates normally. Use `Process.onKill` to detect that process has been killed.
- `Error` indicates that process evaluation was interrupted by `java.lang.Throwable`. The error contains reference to this exception. If Error is not handled (i.e. `Process.onFailure`) the Process will terminate with exception that caused the `error`.

# Process.pipe

Given following code: 

```scala
val source: Process[Task,I] = ???
val p1: Process1[I,O] = ???
val process: Process[Task,O] = source.pipe(p1)
```

then following termination behaviour apply:

- `source` terminate normally : 
  - p1 is disconnected with `Kill` cause giving chance for any cleanup to be run. 
  - `Kill` cause is handled by `pipe` 
  - `process` will terminate normally.

- `source` is killed by `Kill` 
  - p1 is disconnected with `Kill` 
  - `Kill` is propagated to rest of `process` by pipe to run any cleanups
  - `process` will terminate normally

- `source` terminate due `Error`
  - p1 is disconnected with `Error`
  - in case the `p1` terminates with `Error` that is different from the `source` Error, the pipe combines these two errors with `CausedBy` exception to form new `Error`
  - `Error` is propagated by pipe to `process`
  - `process` will terminate with `Error`

- `p1` terminate normally 
  - `source` is killed by `Kill`
  - `process` will terminate normally

- `p1` terminate with `Kill`
  - `source` is killed by `Kill`
  - pipe propagate `Kill` to process giving chance for any cleanup
  - `process` will terminate normally

- `p1` terminate with `Error`
  - `source` is killed by `Kill`
  - pipe propagate `Error` to process giving chance for any cleanup
  - `process` will terminate with `Error`

- `process` is killed by `Kill` 
  - `p1` is disconnected with `Kill`

- `process` terminate with `Error`
  - `p1` is disconnected with `Error`

 
# Process.tee

Given following code: 

```scala
val sourceL: Process[Task,L] = ???
val sourceR: Process[Task,R] = ???
val tee: Tee[L,R,O] = ???
val process: Process[Task,O] = processL.tee(processR)(tee)
```

then following termination behaviour apply:

- `sourceL` terminate normally (analogous behaviour will be when sourceR terminate normally)
  - if `tee` awaits on Left side tee is disconnected by `Kill` from the left side giving chance for any cleanup and awaits on `Right` side
  - if `tee` awaits on Right side, the process continues up to time when `sourceR` terminate then: 
    - if `sourceR` terminate normally, tee is killed with `Kill` and process terminate normally
    - if `sourceR` terminate with `Kill` then `tee` is disconnected with Kill and `process` is killed with `Kill` as well
    - if `sourceR` terminate with `Error` then `tee` is disconnected with `Error`  and process terminate with `Error`

- `sourceL` is killed by `Kill`
  - `tee` is disconnected by `Kill`, `sourceR` is killed by `Kill`, process is killed by `Kill`
  - `process` is killed by `Kill` and terminates normally

- `sourceL` fails with `Error`
  - `tee` is disconnected with `Error`, `sourceR` is killed by `Kill`
  - `process` terminates with `Error`

    

- `tee` terminate normally
   - `sourceL` and `sourceR` is killed by `Kill`
   - process terminate normally

- `tee` terminate with `Kill`
   - `sourceL` and `sourceR` is killed by `Kill`
   - process terminates normally

- `tee` terminate with `Error`
   - `sourceL` and `sourceR` is killed by `Kill`
   - `process` terminate with `Error`   
 

- `process` is killed by `Kill`
   - `tee` is disconnected with `Kill`
   - `sourceL` and `sourceR` is killed by `Kill`
   - process terminate normally

- `process` fail with `Error` 
   - `tee` is disconnected with `Error`
   - `sourceL` and `sourceR` is killed by `Kill`
   - process terminate with `Error`




# Process.wye

Given following code: 

```scala
val processL: Process[Task,L] = ???
val processR: Process[Task,R] = ???
val wye: Wye[L,R,O] = ???
val output: Process[Task,O] = processL.wye(processR)(wye)
```
 
then following termination behaviour apply:

- `processL` terminated normally or with Exception, `wye` is fed with HaltL(). If wye expected to read from `L` then `wye` is disconnected, `R` is killed and any remaining output from `wye` is emitted and `output` terminates normally. The same behaviour applies when `L` and `R` are exchanged. 
- `processL` terminated normally or with Exception, `wye` is fed with HaltL() but terminates with **rsn**, then `R` is killed with `kill`, remaining output from `wye` is emitted and `output` terminates with **rsn**
- `wye` terminates early with some reason **rsn**, `L` and `R` are killed by `kill` and `output` terminates with **rsn**
- `output` terminates early (i.e. `take(3)`), then `L` and `R` are killed and `wye` is killed as well. 


# async.topic

Given following code: 

```scala
val processIn: Process[Task,I] = ???
val writer1: WriterTopic[W,I,O] = ???
val topic: Wye[L,R,O] = async.writerTopic(writer1, haltOnSource = ???)(processIn)
val subscriber1: Writer[Task,W,O] = topic.subscribe
...
val subscriberN: Writer[Task,W,O] = topic.subscribe
```

then following termination behaviour apply:

- if `processIn` terminates normally or with Exception and `haltOnSource` is set to `true` then writer1 is disconnected, remaining values are emitted to subscribers and `subscriber1 .. N` is terminated with `End` or `Exception`.
- if `processIn` terminates normally or with Exception and `haltOnSource` is set to `false` subscribers continue to read from `topic`.
- if `writer1` terminates normally or with Exception then `processIn` is killed and `subscriber1 .. N` is terminated with `End` or `Exception`.
- if `subscriber1 .. N` terminates normally or with Exception, then topic continues to consume from `processIn` and is ready to serve other subscribers.

# merge.nJoin

Given following code: 

```scala
//source of merged processes
val source: Process[Task,Process[Task,I]] = ???  
val output: Process[Task,I] = merge.nJoin(0,0)(source) 
```


then following termination behaviour apply:

- if `source` terminates normally  nJoin continues to consume `merged` processes, if at least one of them is not terminated. If there are no merged processes running, the `output` process terminates normally. 
- if `source` terminates with Exception, then all non terminated `merged` processes are killed, and `output` terminates with Exception.
- if `merged` terminates normally, and `source` is running or there are more `merged` processes still running then `output` continues to run
- if `merged` terminates normally and `source` is not running and there are no more `merged` processes to be run, then `output` terminates normally
- if `merged` terminates with Exception **rsn** then `source` is killed and all running `merged` processes are killed, then `output` is terminated with **rsn**
- if `output` terminates early (i.e. `take(3)`) then `source` is killed and any running `merged` processes are killed.
 