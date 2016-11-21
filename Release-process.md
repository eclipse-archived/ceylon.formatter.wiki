Release process for `ceylon.formatter` 1.3.1:

Choose a timestamp: `date +%s`, round it a bit, check with `date -d @<rounded timestamp>` that it’s still plausible.

Copy the reproducible build script from the `1.3.0` tag. Update version and timestamp.

Create a Debian Jessie container.

```bash
time sudo mkosi -d debian -r jessie -t subvolume -o /var/lib/machines/Debian-Jessie-Base
```

Clone it into `Debian-Jessie-ceylondeps-1.3.1`.

```bash
sudo machinectl clone Debian-Jessie-{Base,ceylondeps-1.3.1}
```

Edit the build script to add an `exit` just before the “build project” step, and run it in the container.

```bash
time sudo systemd-nspawn -M Debian-Jessie-ceylondeps-1.3.1 < build
```

That image took quite some time to create, so let’s make sure we don’t accidentally taint it.

```bash
sudo machinectl read-only Debian-Jessie-ceylondeps-1.3.1 true
```

Clone the container again into a persistent container for the release.

```sh
sudo machinectl clone Debian-Jessie-{ceylondeps,formatter}-1.3.1
```

Edit the build script to move the “exit” above the “compare checksums” step, and to add a `version-` qualifier to the `git checkout` line, since the real tag hasn’t been created yet. Run the script in the container.

```sh
time sudo systemd-nspawn -M Debian-Jessie-formatter-1.3.1 /bin/bash < build
```

Enter the container.

```sh
sudo systemd-nspawn -M Debian-Jessie-formatter-1.3.1
```

Build the formatter documentation and the plugin.

```sh
cd /opt/ceylon.formatter/
ceylon doc ceylon.formatter/1.3.1
ceylon plugin pack ceylon.formatter
```

Create a Herd upload. Upload everything with `ceylon copy`.

```sh
ceylon copy --out https://modules.ceylon-lang.org/uploads/83804/repo/ --user lucaswerkmeister --pass 'XXX' --all ceylon.formatter/1.3.1
```

Verify that the upload contains everything and has no warnings. Most importantly: **do not forget the plugin script.** Herd does *not* warn about that if it’s missing. (See [ceylon/ceylon-herd#253](https://github.com/ceylon/ceylon-herd/issues/253).)

Edit the build script to change the repo URL to the upload’s public URL, and remove the exit. Run it in an ephemeral version of the container.

```sh
time sudo systemd-nspawn --ephemeral -M Debian-Jessie-ceylondeps-1.3.1 /bin/bash < build
```

Rejoice that it prints two identical checksums at the end.

Enter the persistent container again.

```sh
sudo systemd-nspawn -M Debian-Jessie-formatter-1.3.1
```

We want to run the tests now. But since they use some UTF-8 files, we’ll have to install locales first.

```sh
apt install locales
dpkg-reconfigure locales # enable en_US.UTF-8 (as of this writing: 146 on Jessie, 152 on Stretch)
export LC_ALL=en_US.UTF-8 # ignore bash’s warning
```

Run the tests, using the uploaded module.

```sh
cd /opt/ceylon.formatter
rm -rf modules
ceylon compile --rep https://modules.ceylon-lang.org/uploads/83804/public/repo/ test.ceylon.formatter
ceylon test --rep https://modules.ceylon-lang.org/uploads/83804/public/repo/ --rep modules test.ceylon.formatter
ls modules # check that the only folder inside is test, i. e., the ceylon.formatter module really came from the Herd upload
```

Publish the upload.

Run the tests again, this time from Herd.

```sh
rm -rf ~/.ceylon/cache
ceylon test test.ceylon.formatter
```

Edit the build script to change the repo URL back to Herd. Run it again:

```sh
time sudo systemd-nspawn --ephemeral -M Debian-Jessie-ceylondeps-1.3.1 /bin/bash < build
```

Rejoice that the checksums are still identical.

Remove the `version-` qualifier from the `git checkout` line in the build script. Write and create the tag.

```sh
git tag -s -F CHANGES 1.3.1
```

Verify one last time that the reproducible build works on a completely fresh Debian system. Since the tag hasn’t been pushed yet, we re-add the `version-` qualifier in `sed`.

```sh
git show --pretty=format:%m 1.3.1 | sed -n '/#!/,/exit 0/{s/^    //;s/checkout /checkout version-/;p}' | sudo systemd-nspawn --ephemeral -M Debian-Jessie-Base /bin/bash
```

Push the tag. Test the ultra-condensed “tweet” version of the reproducible build script:

```bash
mkdir deb
sudo debootstrap stretch deb
git show 1.3.1 | sed -n '/#!/,/exit 0/p' | sudo systemd-nspawn -D deb /bin/bash
```

At this point, the catastrophe happens. The “tweet” version produces a different hash. Running from `Debian-Jessie-Base` consistently produces the hash on Herd and running from a new `debootstrap` consistently does not, even though `Debian-Jessie-Base` is completely up to date (no new packages). The difference is just differently ordered manifest entries, but I couldn’t figure out how to resolve this issue. The tag message now simply reports it.

Go to the GitHub release page and edit the tag to turn the message into proper Markdown (mostly: undo line breaking).

Download the release files from Herd:

```sh
wget https://modules.ceylon-lang.org/repo/1/ceylon/formatter/1.3.1/ceylon.formatter-1.3.1.{src,car,scripts.zip}{,.sha1}
```

Verify that you have 6 files:

```sh
find -type f | wc -l
```

Add them all to the GitHub release, in groups of about 3 files. (If you upload them all at once, you get an error, and you’ll have to delete them all again one by one. Very annoying.)

Publish the GitHub release. Tweet about it once @ceylonlang has tweeted about the general release.

---

Release process for `ceylon.formatter` 1.3.1:

Choose a timestamp: `date +%s`, round it a bit, check with `date -d @<rounded timestamp>` that it’s still plausible.

Copy the reproducible build script from the `1.3.0` tag. Update version and timestamp.

Have a Debian container ready, for example created with `mkosi`. Clone it into `Debian-Stretch-ceylondeps-1.3.1`. (Note for the future: perhaps try an image with Java 7 next time?)

```bash
sudo machinectl clone Debian-Stretch-{Base,ceylondeps-1.3.1}
```

Edit the build script to add an `exit` just before the “build project” step, and run it in the container.

```bash
time sudo systemd-nspawn -M Debian-Stretch-ceylondeps-1.3.1 < build
```

That image took quite some time to create, so let’s make sure we don’t accidentally taint it.

```bash
sudo machinectl read-only Debian-Stretch-ceylondeps-1.3.1 true
```

Clone the container again into a persistent container for the release.

```sh
sudo machinectl clone Debian-Stretch-{ceylondeps,formatter}-1.3.1
```

Edit the build script to move the “exit” above the “compare checksums” step, and run it in the container.

```sh
time sudo systemd-nspawn -M Debian-Stretch-formatter-1.3.1 /bin/bash < build
```

Enter the container.

```sh
sudo systemd-nspawn -M Debian-Stretch-formatter-1.3.1
```

Build the formatter documentation and the plugin.

```sh
cd /opt/ceylon.formatter/
ceylon doc ceylon.formatter/1.3.1
ceylon plugin pack ceylon.formatter
```

Create a Herd upload. Upload everything with `ceylon copy`.

```sh
ceylon copy --out https://modules.ceylon-lang.org/uploads/XXX/repo/ --user lucaswerkmeister --pass 'XXX' --all ceylon.formatter/1.3.1
```

Verify that the upload contains everything and has no warnings. Most importantly: **do not forget the plugin script.** Herd does *not* warn about that if it’s missing. (See [ceylon/ceylon-herd#253](https://github.com/ceylon/ceylon-herd/issues/253).)

Edit the build script to change the repo URL to the upload’s public URL, and remove the exit. Run it in an ephemeral version of the container.

```sh
time sudo systemd-nspawn --ephemeral -M Debian-Stretch-ceylondeps-1.3.1 /bin/bash < build
```

Rejoice that it prints two identical checksums at the end.

Enter the persistent container again.

```sh
sudo systemd-nspawn -M Debian-Stretch-formatter-1.3.1
```

We want to run the tests now. But since they use some UTF-8 files, we’ll have to install locales first.

```sh
apt install locales
dpkg-reconfigure locales # enable en_US.UTF-8 (152 as of this writing)
export LC_ALL=en_US.UTF-8 # ignore bash’s warning
```

Run the tests, using the uploaded module.

```sh
cd /opt/ceylon.formatter
rm -rf modules
ceylon compile --rep https://modules.ceylon-lang.org/uploads/78977/public/repo/ test.ceylon.formatter
ceylon test --rep https://modules.ceylon-lang.org/uploads/78977/public/repo/ --rep modules test.ceylon.formatter
ls modules # check that the only folder inside is test, i. e., the ceylon.formatter module really came from the Herd upload
```

Publish the upload.

Run the tests again, this time from Herd.

```sh
rm -rf ~/.ceylon/cache
ceylon test test.ceylon.formatter
```

Edit the build script to change the repo URL back to Herd. Run it again:

```sh
time sudo systemd-nspawn --ephemeral -M Debian-Stretch-ceylondeps-1.3.1 /bin/bash < build
```

Rejoice that the checksums are still identical.

Remove the `version-` qualifier from the `git checkout` line in the build script. Write and create the tag.

```sh
git tag -s -F CHANGES 1.3.1
```

Verify one last time that the reproducible build works on a completely fresh Debian system. Since the tag hasn’t been pushed yet, we re-add the `version-` qualifier in `sed`.

```sh
git show --pretty=format:%m 1.3.1 | sed -n '/#!/,/exit 0/{s/^    //;s/checkout /checkout version-/;p}' | sudo systemd-nspawn --ephemeral -M Debian-Stretch-Base /bin/bash
```

Push the tag. Test the ultra-condensed “tweet” version of the reproducible build script:

```bash
mkdir deb
sudo debootstrap stretch deb
git show 1.3.1 | sed -n '/#!/,/exit 0/p' | sudo systemd-nspawn -D deb /bin/bash
```

(Needs Stretch for Java 8. Try to build on Java 7 next time, perhaps?)

---

Release process for `ceylon.formatter` 1.3.0:

Choose a timestamp: `date +%s`, round it a bit, check with `date -d @<rounded timestamp>` that it’s still plausible.

Copy the reproducible build script from the `1.2.2` tag. Update version and timestamp. Update dependency install step for Debian. Update Ceylon install step for Debian. Update the path in the `sed build.properties` command. The result may be found here: [gist](https://gist.github.com/lucaswerkmeister/5f92ceb6ddf968abdacbd702e36b7a3c)

Have a Debian container ready, for example created with `mkosi`. Clone it into `Debian-Stretch-ceylondeps`. Edit the build script to add an `exit` just before the “build project” step, and run it in the container.

```sh
time sudo systemd-nspawn -D /var/lib/machines/Debian-Stretch-ceylondeps /bin/bash < build
```

Clone the container again into a persistent container for the release.

```sh
sudo machinectl clone Debian-Stretch-ceylondeps Debian-Stretch-formatter-1.3.0
```

Edit the build script to move the “exit” above the “compare checksums” step, and run it in the container.

```sh
time sudo systemd-nspawn -D /var/lib/machines/Debian-Stretch-formatter-1.3.0 /bin/bash < build
```

Enter the container.

```sh
sudo systemd-nspawn -D /var/lib/machines/Debian-Stretch-formatter-1.3.0
```

Build the formatter documentation and the plugin.

```sh
cd /opt/ceylon.formatter/
ceylon doc ceylon.formatter/1.3.0
ceylon plugin pack ceylon.formatter
```

Create a Herd upload. Upload everything with `ceylon copy`.

```sh
ceylon copy --out https://modules.ceylon-lang.org/uploads/XXX/repo/ --user lucaswerkmeister --pass 'XXX' --all ceylon.formatter/1.3.0
```

Verify that the upload contains everything and has no warnings. Most importantly: **do not forget the plugin script.** Herd does *not* warn about that if it’s missing. (See [ceylon/ceylon-herd#253](https://github.com/ceylon/ceylon-herd/issues/253).)

Edit the build script to change the repo URL to the upload’s public URL, and remove the exit. Run it in an ephemeral version of the container.

```sh
time sudo systemd-nspawn --ephemeral -D /var/lib/machines/Debian-Stretch-ceylondeps /bin/bash < build
```

Rejoice that it prints two identical checksums at the end.

Enter the persistent container again.

```sh
sudo systemd-nspawn -D /var/lib/machines/Debian-Stretch-formatter-1.3.0
```

We want to run the tests now. But since they use some UTF-8 files, we’ll have to install locales first.

```sh
apt install locales
dpkg-reconfigure locales # enable en_US.UTF-8 (148 as of this writing)
export LC_ALL=en_US.UTF-8 # ignore bash’s warning
```

Run the tests, using the uploaded module.

```sh
cd /opt/ceylon.formatter
rm -rf modules
ceylon compile --rep https://modules.ceylon-lang.org/uploads/63635/public/repo/ test.ceylon.formatter
ceylon test --rep https://modules.ceylon-lang.org/uploads/63635/public/repo/ --rep modules test.ceylon.formatter
ls modules # check that the only folder inside is test, i. e., the ceylon.formatter module really came from the Herd upload
```

Publish the upload.

Run the tests again, this time from Herd.

```sh
rm -rf ~/.ceylon/cache
ceylon test test.ceylon.formatter
```

Edit the build script to change the repo URL back to Herd. Run it again:

```sh
time sudo systemd-nspawn --ephemeral -D /var/lib/machines/Debian-Stretch-ceylondeps /bin/bash < build
```

Rejoice that the checksums are still identical.

Write and create the tag.

```sh
git tag -s -F CHANGES 1.3.0
```

Verify one last time that the reproducible build works on a completely fresh Debian system.

```sh
git show --pretty=format:%m 1.3.0 | sed -n '/#!/,/exit 0/{s/^    //;p}' | sudo systemd-nspawn --ephemeral -D /var/lib/machines/Debian-Stretch-Base /bin/bash
```

Push the tag. Go to the GitHub release page and edit the tag to turn the message into proper Markdown (mostly: undo line breaking).

Download the release files from Herd:

```sh
wget https://modules.ceylon-lang.org/repo/1/ceylon/formatter/1.3.0/ceylon.formatter-1.3.0.{src,car,scripts.zip}{,.sha1}
```

Verify that you have 6 files:

```sh
find -type f | wc -l
```

Add them all to the GitHub release, in groups of about 3 files. (If you upload them all at once, you get an error, and you’ll have to delete them all again one by one. Very annoying.)

Publish the GitHub release. Tweet about it once @ceylonlang has tweeted about the general release.

And next time, don’t forget to update the README with the new version.