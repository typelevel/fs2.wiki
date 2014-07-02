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

- `process` terminated normally, `transducer` is disconnected, remaining output from transducer is emitted and `piped` terminates normally 
- `process` terminated normally, `transducer` is disconnected but terminates with **rsn**, remaining output from transducer is emitted and `piped` terminates with **rsn**
- `process` terminated with Exception, `transducer` is disconnected (and terminates normally or with Exception), remaining output from transducer is emitted and `piped` terminates with Exception
- `transducer` terminates early with some reason **rsn**, `process` is killed by `kill` and `piped` terminates with **rsn**
 

