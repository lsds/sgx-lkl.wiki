# fadvise/posix_fadvise does not work
By default fadvise/posix_fadvise is not enabled by default:
Adding `CONFIG_ADVISE_SYSCALLS=y` to `src/lkl/override/defconfig`
will followed by a `make clean && make` enable it.