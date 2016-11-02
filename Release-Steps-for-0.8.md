If these instructions are wrong or incomplete, please make edits.

Before starting:

* Follow these instructions to add `sbt-pgp` as a global plugin: http://www.scala-sbt.org/sbt-pgp/ If you don't already have a public/secret PGP keypair, follow these instructions to generate one: http://www.scala-sbt.org/sbt-pgp/usage.html By default, your keyfiles will be generated in `~/.sbt/gpg/`.
* Go to http://pgp.mit.edu and upload your public key
* Make sure your Sonatype credentials (the login you'd use at oss.sonatype.org) are stored in `~/.sbt/0.13/sonatype.sbt`, which should look something like:

```Scala
credentials += Credentials("Sonatype Nexus Repository Manager", "oss.sonatype.org",
                           "<your-username>", "<your-password>")
```

* If you don't have sonatype credentials, create a JIRA ticket with sonatype as stated in the following [guide](http://central.sonatype.org/pages/ossrh-guide.html).

Now do:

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