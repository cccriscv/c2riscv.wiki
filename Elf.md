# ELF 目的檔


## 自製 objdump

經測試發現 https://github.com/cccbook/my_objdump 在 linux 上可編譯!

```
root@localhost:~/test# git clone https://github.com/ronanboiteau/my_objdump.git
Cloning into 'my_objdump'...
remote: Enumerating objects: 169, done.
remote: Total 169 (delta 0), reused 0 (delta 0), pack-reused 169
Receiving objects: 100% (169/169), 22.47 KiB | 280.00 KiB/s, done.
Resolving deltas: 100% (75/75), done.
root@localhost:~/test# make
make: *** No targets specified and no makefile found.  Stop.
root@localhost:~/test# cd my_objdump/
root@localhost:~/test/my_objdump# make
gcc -I include/ -Wall -Wextra -Werror   -c -o src/check_name.o src/check_name.c
gcc -I include/ -Wall -Wextra -Werror   -c -o src/add_extra_spaces.o src/add_extra_spaces.c
gcc -I include/ -Wall -Wextra -Werror   -c -o src/main.o src/main.c
gcc -I include/ -Wall -Wextra -Werror   -c -o src/objdump32.o src/objdump32.c
gcc -I include/ -Wall -Wextra -Werror   -c -o src/objdump64.o src/objdump64.c
gcc -I include/ -Wall -Wextra -Werror   -c -o src/error.o src/error.c
gcc -I include/ -Wall -Wextra -Werror   -c -o src/print_content_hex.o src/print_content_hex.c
gcc -I include/ -Wall -Wextra -Werror   -c -o src/tools/match.o src/tools/match.c
gcc -I include/ -Wall -Wextra -Werror   -c -o src/tools/my_char_isprintable.o src/tools/my_char_isprintable.c
gcc -I include/ -Wall -Wextra -Werror   -c -o src/tools/my_strcmp.o src/tools/my_strcmp.c
gcc -I include/ -Wall -Wextra -Werror   -c -o src/tools/my_strdup.o src/tools/my_strdup.c
gcc -I include/ -Wall -Wextra -Werror   -c -o src/tools/my_strlen.o src/tools/my_strlen.c
gcc -o my_objdump src/check_name.o src/add_extra_spaces.o src/main.o src/objdump32.o src/objdump64.o src/error.o src/print_content_hex.o src/tools/match.o src/tools/my_char_isprintable.o src/tools/my_strcmp.o src/tools/my_strdup.o src/tools/my_strlen.o
root@localhost:~/test/my_objdump# ls
include  Makefile  my_objdump  README.md  src
root@localhost:~/test/my_objdump# ls my_objdump
my_objdump
root@localhost:~/test/my_objdump# ls my_objdump/my_objdump
ls: cannot access 'my_objdump/my_objdump': Not a directory
root@localhost:~/test/my_objdump# ls my_objdump/
ls: cannot access 'my_objdump/': Not a directory
root@localhost:~/test/my_objdump# ls my_objdump
my_objdump
root@localhost:~/test/my_objdump# ls src
add_extra_spaces.c  check_name.o  main.c       objdump32.o  print_content_hex.c
add_extra_spaces.o  error.c       main.o       objdump64.c  print_content_hex.o
check_name.c        error.o       objdump32.c  objdump64.o  tools
root@localhost:~/test/my_objdump# my_objdump src/error.o
my_objdump: command not found
root@localhost:~/test/my_objdump# ./my_objdump src/error.o

src/error.o:     file format elf64-x86-64
architecture: i386:x86-64, flags 0x00000011:
HAS_RELOC, HAS_SYMS
start address 0x0000000000000000

Contents of section .text:
 0000 554889e5 48897df8 488b45f8 0fb6003c  UH..H.}.H.E....<
 0010 7f752d48 8b45f848 83c0010f b6003c45  .u-H.E.H......<E
 0020 751e488b 45f84883 c0020fb6 003c4c75  u.H.E.H......<Lu
 0030 0f488b45 f84883c0 030fb600 3c467407  .H.E.H......<Ft.
 0040 b8000000 00eb05b8 01000000 5dc35548  ............].UH
 0050 89e54883 ec20897d ec8b45ec 89c7e800  ..H.. .}..E.....
 0060 00000048 8945f848 837df83f 7f07b800  ...H.E.H.}.?....
 0070 000000eb 05b80100 0000c9c3 554889e5  ............UH..
 0080 534883ec 18897dec 488975e0 488b45e0  SH....}.H.u.H.E.
 0090 0fb64004 3c017543 488b45e0 0fb7402e  ..@.<.uCH.E...@.
 00a0 0fb7d048 8b45e00f b740300f b7c00faf  ...H.E...@0.....
 00b0 c289c248 8b45e08b 402001d0 89c38b45  ...H.E..@ .....E
 00c0 ec89c7e8 00000000 4839c374 07b80000  ........H9.t....
 00d0 0000eb5f b8010000 00eb5848 8b45e00f  ..._......XH.E..
 00e0 b640043c 02754748 8b45e00f b7403a0f  .@.<.uGH.E...@:.
 00f0 b7d0488b 45e00fb7 403c0fb7 c00fafc2  ..H.E...@<......
 0100 4863d048 8b45e048 8b402848 01d04889  Hc.H.E.H.@(H..H.
 0110 c38b45ec 89c7e800 00000048 39c37407  ..E........H9.t.
 0120 b8000000 00eb0cb8 01000000 eb05b800  ................
 0130 00000048 83c4185b 5dc35548 89e54883  ...H...[].UH..H.
 0140 ec204889 7df84889 75f08955 ec48894d  . H.}.H.u..U.H.M
 0150 e08b45ec 89c7e8f3 feffff83 f00184c0  ..E.............
 0160 7518488b 55e08b45 ec4889d6 89c7e809  u.H.U..E.H......
 0170 ffffff83 f00184c0 742b488b 55f0488b  ........t+H.U.H.
 0180 45f84889 d14889c2 488d3500 000000bf  E.H..H..H.5.....
 0190 02000000 b8000000 00e80000 0000b800  ................
 01a0 000000eb 43488b45 e04889c7 e84ffeff  ....CH.E.H...O..
 01b0 ff83f001 84c0742b 488b55f0 488b45f8  ......t+H.U.H.E.
 01c0 4889d148 89c2488d 35000000 00bf0200  H..H..H.5.......
 01d0 0000b800 000000e8 00000000 b8000000  ................
 01e0 00eb05b8 01000000 c9c3               ..........
Contents of section .rela.text:
 0000 5f000000 00000000 04000000 0d000000  _...............
 0010 fcffffff ffffffff c4000000 00000000  ................
 0020 04000000 0d000000 fcffffff ffffffff  ................
 0030 17010000 00000000 04000000 0d000000  ................
 0040 fcffffff ffffffff 8b010000 00000000  ................
 0050 02000000 08000000 fcffffff ffffffff  ................
 0060 9a010000 00000000 04000000 0f000000  ................
 0070 fcffffff ffffffff c9010000 00000000  ................
 0080 02000000 08000000 14000000 00000000  ................
 0090 d8010000 00000000 04000000 0f000000  ................
 00a0 fcffffff ffffffff                    ........
Contents of section .data:
Contents of section .rodata:
 0000 25733a20 25733a20 46696c65 20747275  %s: %s: File tru
 0010 6e636174 65640a00 25733a20 25733a20  ncated..%s: %s:
 0020 46696c65 20666f72 6d617420 6e6f7420  File format not
 0030 7265636f 676e697a 65640a00           recognized..
Contents of section .comment:
 0000 00474343 3a202855 62756e74 7520372e  .GCC: (Ubuntu 7.
 0010 332e302d 32377562 756e7475 317e3138  3.0-27ubuntu1~18
 0020 2e303429 20372e33 2e3000             .04) 7.3.0.
Contents of section .note.GNU-stack:
Contents of section .eh_frame:
 0000 14000000 00000000 017a5200 01781001  .........zR..x..
 0010 1b0c0708 90010000 1c000000 1c000000  ................
 0020 00000000 4e000000 00410e10 8602430d  ....N....A....C.
 0030 0602490c 07080000 1c000000 3c000000  ..I.........<...
 0040 00000000 2e000000 00410e10 8602430d  .........A....C.
 0050 06690c07 08000000 20000000 5c000000  .i...... ...\...
 0060 00000000 be000000 00410e10 8602430d  .........A....C.
 0070 06458303 02b40c07 08000000 20000000  .E.......... ...
 0080 80000000 00000000 b0000000 00410e10  .............A..
 0090 8602430d 0602ab0c 07080000 00000000  ..C.............
Contents of section .rela.eh_frame:
 0000 20000000 00000000 02000000 02000000   ...............
 0010 00000000 00000000 40000000 00000000  ........@.......
 0020 02000000 02000000 4e000000 00000000  ........N.......
 0030 60000000 00000000 02000000 02000000  `...............
 0040 7c000000 00000000 84000000 00000000  |...............
 0050 02000000 02000000 3a010000 00000000  ........:.......

```


## 測試區

* [陳鍾誠:目的檔格式 (ELF)](http://sp1.wikidot.com/elfobjfile)

* http://www.cirosantilli.com/elf-hello-world/
* http://www.muppetlabs.com/~breadbox/software/tiny/
* https://en.wikipedia.org/wiki/Executable_and_Linkable_Format
* https://github.com/BR903/ELFkickers
* https://github.com/NonerKao/go-binutils
* https://github.com/riscv/riscv-elf-psabi-doc/blob/master/riscv-elf.md

## 參考文獻


* https://github.com/SravanthiSinha/holbertonschool-linux_programming (讚!)
* https://github.com/ronanboiteau/my_objdump (x86 與 x64 的 nm 與 objdump, 讚!)
* https://github.com/pyoung21/nm-obdjump/
* https://github.com/nasrat-v/nm_objdump
* https://github.com/nsarno/nm-objdump
* https://github.com/Emeraude/nm-objdump
* https://github.com/NonerKao/go-binutils
* https://github.com/CyberGrandChallenge/binutils/blob/master/binutils/objdump.c
* https://github.com/SravanthiSinha/holbertonschool-linux_programming/tree/master/0x06-readelf/src

