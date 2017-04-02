On UNIX-like systems, simply run:

```bash
xargs rm < install_manifest.txt # or sudo xargs rm < install_manifest.txt
```

from the build directory you created when instaling. The directory will
remain, however, so you will not lose any reference files.