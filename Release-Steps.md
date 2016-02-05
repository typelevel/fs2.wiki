Rough draft:

- `git tag -a release/0.8a -m 'Tagging for release 0.8a'` (or whatever the release name/number)
- `find . -name target -type d -prune -exec rm -rf {} \;`   (for paranoia reasons)
- `sbt`
- `+test`
- `+set version := "0.7.X"` and `+set version := "0.7.Xa"` respectivelly (only required for series/0.7 or series/0.7a releases)
- `+publish-local`  (read carefully!)
- `+publish-signed`
    + You will need `~/.sbt/0.13/sonatype.sbt` to contain a `Credentials` entry for your sonatype login (the one you use for JIRA)
- `sonatypeReleaseAll`
    + If you get errors here, ASK FOR HELP IMMEDIATELY!
- note that this must be run in same sbt session, namelly the version change, publish-signed and sonatypeReleaseAll steps