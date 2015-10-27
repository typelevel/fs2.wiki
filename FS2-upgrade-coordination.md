There are a lot of functions that still need upgrading in the `topic/redesign` branch. If you'd like to help out, use this wiki page to coordinate so two people don't end up starting on the same thing. Just add a bullet below to claim your work on something. If you notice a really stale entry, try pinging the person about it in the [Gitter room](https://gitter.im/scalaz/scalaz-stream) before reassigning. If you notice an entry that's already done, go ahead and delete it.

If you're working on any of these, keep an eye out for any notifications mentioning you in the chat room.

* `process1.collect, collectFirst` @kaiserpelagic working on this, as of 2015-10-23
* `process1.drop, takeWhile, dropWhile, zipWithIndex, grouped` @ShengC working on this, as of 2015-10-23
* `process1.find` @fiadliel working on this, as of 2015-10-24
* `process1.scan, process1.scan1, process1.fold, process1.fold1, process1.reduce` @fiadliel working on this, as of 2015-10-26

Other notes: PRs should be merged into the `topic/redesign` branch. Committers can use a sub-branch or their own fork. I will also start using the PR process myself rather than pushing directly. -Paul