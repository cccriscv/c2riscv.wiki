# 工具鏈

* https://github.com/riscv/riscv-tools

經我測試，riscv-tools 最好的開發環境是 Mac，然後才是 Linux，而用 windows 則完全不行，別浪費時間了！

推薦使用 Mac 開發。

iMac 安裝的例子

參考： https://github.com/riscv/homebrew-riscv

```
$ /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
$ brew tap riscv/riscv
$ brew install riscv-tools
$ brew install --cc=gcc-8 riscv-tools
```

ubuntu 的安裝例子

```
$ sudo apt-get install autoconf automake autotools-dev curl libmpc-dev libmpfr-dev libgmp-dev libusb-1.0-0-dev gawk build-essential bison flex texinfo gperf libtool patchutils bc zlib1g-dev device-tree-compiler pkg-config libexpat-dev
...
$ git clone https://github.com/riscv/riscv-tools.git
$ cd riscv-tools
$ git submodule update --init --recursive
$ pwd
/root/riscv/riscv-tools
$ export RISCV=/root/riscv/toolchain
$ ./build.sh
```

windows 安裝的例子: 

> 這個行不通! (git submodule update --init --recursive 永遠執行不完，安裝了 15 萬個檔 1.07GB 還結束不了) 
> 猜測是因為 windows 沒有 hardlink, 因此將資料重複放在許多資料夾下，於是才會有這麼多檔案。

<!--

* 請參考 [RISC-V GNU Compiler Toolchain - How to compile on Windows](https://www.emdalo.com/posts/risc-v-gnu-compiler-toolchain-howto-compile-on-windows/)

先安裝 http://www.msys2.org/ 之後，然後打開 MSYS2/MSYS 執行下列指令！

```
$ pacman -S mingw-w64-i686-toolchain  然後選預設安裝
$ pacman -S autoconf bison diffutils make tar texinfo  然後選 yes
$ pacman -S git  然後選 yes
$ pacman -S gcc  然後選 yes
$ which gcc
/usr/bin/gcc
$ gcc -v
使用內建 specs。
COLLECT_GCC=gcc
COLLECT_LTO_WRAPPER=/usr/lib/gcc/x86_64-pc-msys/7.3.0/lto-wrapper.exe
目的：x86_64-pc-msys
配置為：/msys_scripts/gcc/src/gcc-7.3.0/configure --build=x86_64-pc-msys --prefix=/usr --libexecdir=/usr/lib --enable-bootstrap --enable-shared --enable-shared-libgcc --enable-static --enable-version-specific-runtime-libs --with-arch=x86-64 --with-tune=generic --disable-multilib --enable-__cxa_atexit --with-dwarf2 --enable-languages=c,c++,fortran,lto --enable-graphite --enable-threads=posix --enable-libatomic --enable-libcilkrts --enable-libgomp --enable-libitm --enable-libquadmath --enable-libquadmath-support --disable-libssp --disable-win32-registry --disable-symvers --with-gnu-ld --with-gnu-as --disable-isl-version-check --enable-checking=release --without-libiconv-prefix --without-libintl-prefix --with-system-zlib --enable-linker-build-id --with-default-libstdcxx-abi=gcc4-compatible
執行緒模型：posix
gcc version 7.3.0 (GCC)
```

改開啟 MSYS/MinGW 32 bit

```
user@DESKTOP-96FRN6B MINGW32 ~
$ git clone https://github.com/riscv/riscv-tools.git
Cloning into 'riscv-tools'...
remote: Enumerating objects: 4, done.
remote: Counting objects: 100% (4/4), done.
remote: Compressing objects: 100% (4/4), done.
remote: Total 1152 (delta 1), reused 1 (delta 0), pack-reused 1148
Receiving objects: 100% (1152/1152), 351.02 KiB | 105.00 KiB/s, done.
Resolving deltas: 100% (566/566), done.

user@DESKTOP-96FRN6B MINGW32 ~
$ pwd
/home/user

user@DESKTOP-96FRN6B MINGW32 ~
$ which gcc
/mingw32/bin/gcc

user@DESKTOP-96FRN6B MINGW32 ~
$

``` 
-->

## gcc 

安裝完之後就可以使用了！ 讓我們先從一個 C 語言的 hello 程式開始!

```
$ cd code
$ cd 01-hello/
$ ls
hello.c
$ riscv64-unknown-elf-gcc -O2 -o hello hello.c
$ spike pk hello
bbl loader
Hello RISC-V
```

但是每次都要打 riscv64-unknown-elf-gcc 實在太長，於是我用 ln 指令設了 riscv64gcc 這個比較短的名稱以方便使用！

```
$ ln -s /usr/local/bin/riscv64-unknown-elf-gcc /usr/local/bin/riscv64gcc
$ riscv64gcc
riscv64gcc: fatal error: no input files
compilation terminated.
```

這樣之後就會比較輕鬆了！

## 錯誤

當我用雲端 linode 的 $5 美元主機安裝 riscv 時，用 gcc 編譯沒問題，但用 spike 執行時就有問題，錯誤如下：

```
root@localhost:~/test/riscv/code/01-hello# spike pk hello.o
terminate called after throwing an instance of 'std::runtime_error'
  what():  couldn't allocate 2147483648 bytes of target memory
Aborted (core dumped)
```

結果是我記憶體不夠，於是只好加參數 -m 限制記憶體，以下是一個範例！

```
root@localhost:~/test/riscv/code/01-hello# spike -m128 pk hello.o
Hello RISC-V
```

## 組譯與連結

使用 GNU 工具鏈的作法，我們可以這樣作：

```
$ riscv64-unknown-linux-gnu-as add.s -o add
$ riscv64-unknown-linux-gnu-gcc -c main.c -o main.o
$ riscv64-unknown-linux-gnu-ld --sysroot=/home/riscv/sysroot -dynamic-linker /lib/ld-linux-riscv64-lp64d.so.1 add.o main.o  -o main /home/riscv/sysroot/usr/lib/crt1.o -lc
```

## 指定指令集

* https://sea-region.github.com/riscv/riscv-gnu-toolchain/issues/388
* https://github.com/riscv/riscv-gnu-toolchain/issues/98
* https://gcc.gnu.org/onlinedocs/gcc/RISC-V-Options.html (gcc 官方）

```
riscv32-unknown-elf-gcc -Wall -O0 -march=rv32i hello.c -o hello
riscv32-unknown-elf-objdump -d hello > hello.dump
```

## 參考文獻

* RISC-V 初探 -- https://coldnew.github.io/c8717b7e/
* 高魁良 (nonerkao) 與妖精共舞：在 RISC-V 架構上使用 GO 語言實作 binutils 工具包
    * https://ithelp.ithome.com.tw/users/20103524/ironman/1348
* riscv-tools, RISC V 工具( GNU工具鏈，ISA模擬器，測試)
    * https://hant.helplib.com/GitHub/article_101110
* 使用 Busybox 建立 RISC-V 的迷你系統
    * https://coldnew.github.io/6cc46ece/

