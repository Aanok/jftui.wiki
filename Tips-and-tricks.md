**NOTE**: since version 0.4.0, jftui supports loading a custom [mpv profile](https://github.com/Aanok/jftui/wiki/Settings#mpv_profile-string-optional). This way you can specify properties for jftui only without having to juggle multiple `mpv.conf` files.

# Disk cache
If you're running jftui on a resource-constrained system (or you're just a RAM taliban like me) you may have noticed it eats up a lot of memory when playing large files, like a movie. This is due to mpv internals, especially in-memory caching of remote resources.

You can mitigate the issue by tweaking mpv's [caching](https://mpv.io/manual/master/#cache) properties. In particular, I find it useful to tell mpv to write its cache to disk instead of memory, with something like so:

```
cache-on-disk=yes
cache-dir=/tmp
```

The disk cache clings to a bit of infamy as it used to be pretty bugged in the past, but it doesn't seem to be so anymore with recent mpv versions.