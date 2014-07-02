Various combinators in scalaz-stream allows for merging processes. Process may terminate with certain reason expressed as `java.lang.Exception`. 

This document describes how the reasons are propagated in different combinators in scalaz-stream. 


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

```scala
val processL: Process[Task,L] = ???
val processR: Process[Task,R] = ???
val tee: Tee[L,R,O] = ???
val output: Process[Task,O] = processA.tee(processB)(tee)
```

then following termination behaviour apply:

- `processL` terminated normally, `tee` is converted to read only on `R`, awaiting termination of `R` if `tee` can read from `R`. If tee expected to read from `L` then tee is disconnected, `R` is killed and any remaining output from `tee` is emitted and `output` terminates normally. The same behaviour applies when `L` and `R` are exchanged. 
- `processL` terminated normally, `tee` is converted to read only on `R` but terminates with **rsn**, `R` is killed with `killBy`, remaining output from `tee` is emitted and `output` terminates with **rsn**
- `processL` terminates with Exception, `tee` is disconnected (and terminates normally or with Exception), `R` is killed, remaining output from `tee` is emitted and `output` terminates with Exception.
- `tee` terminates early with some reason **rsn**, `L` and `R` are killed by `kill` and `output` terminates with **rsn**
- `output` terminates early (i.e. `take(3)`), then `L` and `R` are killed and `tee` is killed as well. 

