Various combinators in scalaz-stream allows for merging processes. Process may terminate with certain reason expressed as `java.lang.Exception`. 

This document describes how the reasons are propagated in different combinators in scalaz-stream. 

Note that there are special exceptions used to control Process flow : 

- `End` indicates the process terminated normally or End of input
- `Kill` indicates the process has ben `killed` by some merging combinator (i.e. pipe, tee, wye, njoin) and will just perform it's cleanup. `Kill` has same semantics as arbitrary `Exception`, except it is converted to normal termination by `Process.runXX`. 

# Process.pipe

Given following code: 

```scala
val process: Process[Task,I] = ???
val transducer: Process1[I,O] = ???
val piped: Process[Task,O] = process.pipe(transducer)
```

then following termination behaviour apply:

- `process` terminated normally, `transducer` is disconnected, remaining output from `transducer` is emitted and `piped` terminates normally 
- `process` terminated normally, `transducer` is disconnected but terminates with **rsn**, remaining output from transducer is emitted and `piped` terminates with **rsn**
- `process` terminated with Exception, `transducer` is disconnected (and terminates normally or with Exception), remaining output from transducer is emitted and `piped` terminates with Exception
- `transducer` terminates early with some reason **rsn**, `process` is killed by `kill` and `piped` terminates with **rsn**
- `piped` terminates early (i.e. `take(3)`) process is killed and  `transducer` is killed.  
 
# Process.tee

Given following code: 

```scala
val processL: Process[Task,L] = ???
val processR: Process[Task,R] = ???
val tee: Tee[L,R,O] = ???
val output: Process[Task,O] = processL.tee(processR)(tee)
```

then following termination behaviour apply:

- `processL` terminated normally, `tee` is converted to read only on `R`, awaiting termination of `R` if `tee` can read from `R`. If tee expected to read from `L` then tee is disconnected, `R` is killed and any remaining output from `tee` is emitted and `output` terminates normally. The same behaviour applies when `L` and `R` are exchanged. 
- `processL` terminated normally, `tee` is converted to read only on `R` but terminates with **rsn**, `R` is killed with `kill`, remaining output from `tee` is emitted and `output` terminates with **rsn**
- `processL` terminates with Exception, `tee` is disconnected (and terminates normally or with Exception), `R` is killed, remaining output from `tee` is emitted and `output` terminates with Exception.
- `tee` terminates early with some reason **rsn**, `L` and `R` are killed by `kill` and `output` terminates with **rsn**
- `output` terminates early (i.e. `take(3)`), then `L` and `R` are killed and `tee` is killed as well. 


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
 