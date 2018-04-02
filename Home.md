libffi 3.3 release status
---------------------------

Release candidate 0 is available for download here: https://github.com/libffi/libffi/releases/download/v3.3-rc0/libffi-3.3-rc0.tar.gz

Currently accumulating test results:

| Host | Compiler | Fail | Version | Who |
| ---- | ---- | ---- | ---- | --- | 
| aarch64-linux-gnu | GCC 7.3.0 | 0 | rc0 | debian |
| i686-linux-gnu | GCC 7.3.0 | 691 | rc0 | debian |
| mips-linux-gnu | GCC 7.3.0 | 8 | rc0 | debian |
| moxie-elf | GCC 8.0.1 20180305 (experimental) | 0 | rc0 | travis |
| powerpc64-linux-gnu | GCC 7.3.0 | 72 | rc0 | debian |
| powerpc64le-linux-gnu | GCC 7.3.0 | 0 | rc0 | debian |
| s390x-ibm-linux-gnu | GCC 7.3.0 | 24 | rc0 | debian |
| sparc64-unknown-linux-gnu | GCC 7.3.0 | 24 | rc0 | debian |
| x86_64-pc-linux-gnu | clang | 0 | rc0 | travis |
| x86_64-pc-linux-gnu | GCC 7.3.1 | 0 | rc0 | travis |
| x86_64-w64-cygwin | Visual Studio 12.0 | 0 | rc0 | fwg |

Many interesting results can be found on the Debian package auto-builder page:  https://buildd.debian.org/status/package.php?p=libffi&suite=experimental
