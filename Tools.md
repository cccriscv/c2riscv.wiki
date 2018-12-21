# 工具鏈

* https://github.com/riscv/riscv-tools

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

iMac 安裝的例子

參考： https://github.com/riscv/homebrew-riscv

```
$ ruby -e "$(curl -fsSL https://raw.github.com/Homebrew/homebrew/go/install)"
$ brew tap riscv/riscv
$ brew install riscv-tools
$ brew install --cc=gcc-8 riscv-tools
```

## 參考文獻

* RISC-V 初探 -- https://coldnew.github.io/c8717b7e/
* 高魁良 (nonerkao) 與妖精共舞：在 RISC-V 架構上使用 GO 語言實作 binutils 工具包
    * https://ithelp.ithome.com.tw/users/20103524/ironman/1348
* riscv-tools, RISC V 工具( GNU工具鏈，ISA模擬器，測試)
    * https://hant.helplib.com/GitHub/article_101110
* 使用 Busybox 建立 RISC-V 的迷你系統
    * https://coldnew.github.io/6cc46ece/

