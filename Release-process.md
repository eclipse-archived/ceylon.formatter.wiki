Meta release process: put three dashes (`---`) at the very top of this file, then start copying instructions from below as you update and run them. (Try to always update them first in here and then only run code you copy from here in the terminal, not vice versa.) When the release is done, remove the section about the old release.

Release process for `ceylon.formatter` 1.3.2:

We start off on the `version-1.3.2` that @bjansen already created for us (including the version bump). Add the bootstrap script:

```bash
ceylon bootstrap
```

Build the formatter, and test that the source code is formatted properly:
```bash
ant clean compile
ceylon run ceylon.formatter/1.3.2 source/
git status # check that there are no changes
```

Choose a timestamp: `date +%s`, round it a bit, check with `date -d @<rounded timestamp>` that it’s still plausible.

Copy the reproducible build script from ceylond’s `1.0.0` tag and adapt it.
The result can be found [here](https://gist.github.com/lucaswerkmeister/ab4b8e35b98d06b7a56b03358101eeaa).
(I considered going for `mkosi.default` + `mkosi.build`, but until the `ceylon` package is available from the Debian repositories, I’m afraid that’s too much of a hassle.)

Clone a new Debian Jessie container for all Ceylon 1.3.2 releases.

```bash
sudo machinectl clone Debian-Jessie-{Base,ceylondeps-1.3.2}
```

Edit the build script to add an `exit` just before the “build project” step, and run it in the container.

```bash
time sudo systemd-nspawn -M Debian-Jessie-ceylondeps-1.3.2 < build
```

That image took quite some time to create, so let’s make sure we don’t accidentally taint it.

```bash
sudo machinectl read-only Debian-Jessie-ceylondeps-1.3.2 true
```

Clone the container again into a persistent container for the release.

```sh
sudo machinectl clone Debian-Jessie-{ceylondeps,formatter}-1.3.2
```

Edit the build script to move the “exit” above the “compare checksums” step, and to add a `version-` qualifier to the `git checkout` line, since the real tag hasn’t been created yet. Run the script in the container.

```sh
time sudo systemd-nspawn -M Debian-Jessie-formatter-1.3.2 /bin/bash < build
```

---

Copy the reproducible build script from the `1.3.0` tag. Update version and timestamp.
Note: the 1.3.1 release was pretty messed up because of several issues: first the reproducible build didn’t work ([commit](https://github.com/lucaswerkmeister/strip-nondeterminism/commit/db22552f6ccbd062fb970a1460ab379f69d03d98)), then it turned out we’d been building Java 8 class files (the SDK as well; [commit](https://github.com/ceylon/ceylon.formatter/commit/d084e556533fb013695aea7dec9404c02b587352)), and then the reproducible build didn’t work *again* (see bottom). Perhaps try to take care of those problems in advance next time.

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

Remove the `version-` qualifier from the `git checkout` line in the build script. Write and create the tag. (Make sure you’re on the right branch for the tag!)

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
sudo debootstrap jessie deb
git show 1.3.1 | sed -n '/#!/,/exit 0/p' | sudo systemd-nspawn -D deb /bin/bash
```

**Make sure you use the right Debian version here.** I wasted half a day after getting a different hash because I did that very last build on Stretch instead of Jessie by accident (different Java version).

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

Publish the GitHub release. Update the README. Tweet about the release once @ceylonlang has tweeted about the general release.

---

Almost two months later, I noticed that I accidentally tagged `master` instead of `version-1.3.1`… :(

Delete the old tag, and recreate it (the date comes from `git show --pretty=fuller 1.3.1`).

```sh
git tag -d 1.3.1
GIT_COMMITTER_DATE="Tue Nov 22 14:09:50 2016 +0100" git tag -s -F CHANGES 1.3.1
```

Push it.

```sh
git push -f origin 1.3.1
```

Publicly fess up and tell everyone to please re-fetch the tag. `git-tag(1)` has some sample text that can be used