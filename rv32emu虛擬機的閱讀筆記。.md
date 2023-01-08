_**參考了很多網站去理解虛擬機的運行方式加上個人一些淺薄的心得**_

* rv32emu是用來實現32位RISC-V處理器模型的指令集架構仿真器

* 建立基礎環境

   先下載toolchain( RISC-V C和C++的交叉編譯器)後就可以開始使用rv32emu.git專案

   為了讓第三方軟件包能被完整的使用，所以需要建立一個 SDL2 library

* 運作流程

   基本的i/o介面、記憶體、虛擬機的初始化

   核心函式:_**rv_step**_









* 參考資源:

   https://ithelp.ithome.com.tw/articles/10264836?sc=rss.iron

   https://github.com/sysprog21/rv32emu

   https://hackmd.io/@Risheng/rv32emu

