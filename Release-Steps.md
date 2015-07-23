Rough draft:

- `find . -name target -type d -prune -exec rm -rf {} \;`   (for paranoia reasons)
- `sbt`
- `+test`
- `+set version := "0.7.2"`  (only required for series/0.7 or series/0.7a releases)
- `+publish-local`  (read carefully!)
- `+publish-signed`
    + You will need `~/.sbt/0.13/sonatype.sbt` to contain a `Credentials` entry for your sonatype login (the one you use for JIRA)
- `+sonatypeReleaseAll`
    + If you get errors here, ASK FOR HELP IMMEDIATELY!