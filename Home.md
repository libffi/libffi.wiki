libffi 3.3 release status
---------------------------

Release candidate 1 is available for download here: https://github.com/libffi/libffi/releases/download/v3.3-rc1/libffi-3.3-rc1.tar.gz

Currently accumulating test results:

| Host | Compiler | Fail | Version | Who |
| ---- | ---- | ---- | ---- | --- | 
| aarch64-linux-gnu | GCC 7.3.0 | 0 | rc0 | debian |
| hppa-linux-gnu | GCC 7.3.0 | 0 | rc0 | debian |
| i386-pc-solaris2.11 | GCC 6.5.0 | 32-bit: 0 | RC1 | [Michal Nowak](https://github.com/Mno-hime) |
| i386-pc-solaris2.11 | GCC 6.5.0 | 64-bit: [108](https://github.com/libffi/libffi/issues/525) | RC1 | [Michal Nowak](https://github.com/Mno-hime) |
| i686-gnu | GCC 7.3.0 | 688 | rc0 | debian | 
| i686-linux-gnu | GCC 7.3.0 | 691 | rc0 | debian |
| mips-linux-gnu | GCC 7.3.0 | 8 | rc0 | debian |
| mipsel-linux-gnu  | GCC 7.3.0 | 8 | rc0 | debian |
| moxie-elf | GCC 8.0.1 20180305 (experimental) | 0 | rc0 | travis |
| powerpc-linux-gnu | GCC 7.3.0 | 0 | 2018-04-05 | debian |
| powerpc64-linux-gnu | GCC 7.3.0 | 48 | 2018-04-05 | debian |
| powerpc64le-linux-gnu | GCC 7.3.0 | 0 | rc0 | debian |
| s390x-ibm-linux-gnu | GCC 7.3.0 | 0 | 2018-04-05 | debian |
| sparc64-unknown-linux-gnu | GCC 7.3.0 | 0 | 2018-04-05 | debian |
| x86_64-pc-linux-gnu | clang | 0 | rc0 | travis |
| x86_64-pc-linux-gnu | GCC 7.3.1 | 0 | rc0 | travis |
| x86_64-w64-cygwin | Visual Studio 12.0 | 0 | rc0 | appveyor |

The Debian package auto-builder test results are at https://buildd.debian.org/status/package.php?p=libffi&suite=experimental.

Travis test results are at https://travis-ci.org/libffi/libffi.

AppVeyor test results are https://ci.appveyor.com/project/atgreen/libffi.