# Tips

This page is sort of knowledge base. I'll add some tips, workaround etc, whenever I find it.

### How to install Chez v9.5 with `glibc` >= 2.26
Since `glibc` 2.26, the `xlocale.h` is removed and Chez v9.5 depends on this file. If you get the compilation error saying the file is missing, then you can execute the following command and deceive the compiler:
```shell
$ sudo ln -s /usr/include/x86_64-linux-gnu/bits/types/__locale_t.h /usr/include/x86_64-linux-gnu/xlocale.h
```