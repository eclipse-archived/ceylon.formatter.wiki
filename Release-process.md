Rough release process for `ceylon.formatter` 1.3.0:

**This release is currently in progress.**

Choose a timestamp: `date +%s`, round it a bit, check with `date -d @<rounded timestamp>` that it’s still plausible.

Create a base Debian image:
```sh
sudo mkosi -d debian -r stretch -o /var/lib/machines/Debian-Stretch-Base -t subvolume
```

Create an image for Ceylon 1.3.0:
```sh
sudo machinectl clone Debian-Stretch-Base Ceylon-1.3.0-Debian
```