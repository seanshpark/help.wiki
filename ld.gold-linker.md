`ld.gold` is already inside. link `ld` to `ld.gold`

```
/usr/bin$ ll ld*
lrwxrwxrwx 1 root root       7  ld -> ld.gold*
-rwxr-xr-x 1 root root  498756  ld.bfd*
-rwxr-xr-x 1 root root    5340  ldd*
-rwxr-xr-x 1 root root 3102492  ld.gold*
lrwxrwxrwx 1 root root       6  ld.old -> ld.bfd*
```