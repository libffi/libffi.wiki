libffi 3.3 release status
---------------------------

Release candidate 0 is available for download here: https://github.com/libffi/libffi/releases/download/v3.3-rc0/libffi-3.3-rc0.tar.gz

Currently accumulating test results:

| Host | Compiler | Fail | Version | Who | Notes |
| ---- | ---- | ---- | ---- | --- | ---|
| aarch64-unknown-linux-gnu | gcc | 0 | 2018-03-19 | green ||
| i386-pc-linux-gnu | GCC 7.3.1 | 611 | rc0 | green ||
| moxie-elf | GCC 8.0.1 20180305 (experimental) | 0 | rc0 | green ||
| powerpc64-unknown-linux-gnu | gcc | 0 | 2018-03-19 | green ||
| powerpc64le-linux-gnu | GCC 7.3.0 | 0 | rc0 | green || 
| s390x-ibm-linux-gnu | GCC 7.3.0 | 24 | rc0 | debian ||
| sparc64-unknown-linux-gnu | gcc | 30 | 2018-03-19 | green ||
| x86_64-pc-linux-gnu | clang | 0 | rc0 | green ||
| x86_64-pc-linux-gnu | GCC 7.3.1 | 0 | rc0 | green ||
| x86_64-w64-cygwin | Visual Studio 12.0 | 0 | rc0 | fwg ||

Many interesting results can be found on the Debian package auto-builder page:  https://buildd.debian.org/status/package.php?p=libffi&suite=experimental
