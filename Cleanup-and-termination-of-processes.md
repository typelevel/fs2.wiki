Processes have following behaviour when they are terminated (due to input exhausted), Killed (due being killed by merging or pipe) or when unexpected Exception occurs (i.e. FileNotFound):

Given following code:

```scala 

val readFile: Process[Task,String] = ???
val closeFile : Process[Task,Unit] = ???
val removeFile : Process[Task,Unit] = ???

val cleanup = closeFile ++ removeFile

val readFromTempFile = readFile onComplete (closeFile ++ removeFile).drain

```

The execution is guaranteed as follows: 

* when `readFile` terminates normally or with arbitrary `Exception` or with `Kill`
  - then `closeFile` and `removeFile` are executed always, even when cleanup process may get (due to nondeterministic merge) interrupted.
  - then if `closeFile` terminates abnormally with arbitrary exception then `removeFile` is not executed. 


Given following code: 

```scala

val a: Process[Task,String] = emit("a").toSource
..
..
val z: Process[Task,String] = emit("z").toSource

val effect1: Process[Task,Nothing] = ???
val effect2: Process[Task,Nothing] = ???
val cleanup : Process[Task,String] = b ++ effect1 ++ c ++ effect2 ++ d


val p = (a onComplete cleanup) ++ z).take(2)


```

Then when `p` is run:

 - a, b, c, d are executed
 - effect1, effect2 are executed
 - z is not executed
 - result is Vector("a","b") meaning c and d values are dropped. 

