_**參考了很多網站去理解虛擬機的運行方式加上個人一些淺薄的心得**_

* rv32emu是用來實現32位RISC-V處理器模型的指令集架構仿真器

* 建立基礎環境

   1.先下載toolchain( RISC-V C和C++的交叉編譯器)後就可以開始使用rv32emu.git專案

   2.為了讓第三方軟件包能被完整的使用，所以需要建立一個 SDL2 library

* 運作流程

   一.基本的i/o介面、記憶體、虛擬機的初始化

   二.核心函式:_**rv_step**_

      1.取得指令:透過巨集函式(dispatch)讀取PC儲存地址中取得指令然後進入到對應的label

      2.解碼指令:藉由指令編碼裡的(func3)來解讀目前指令是什麼

      3.執行指令:把解讀出來的命令使用巨集函式(EXEC)做出相對應的執行過程，將PC增加到與指令相對應寬度的大小

      4.一直重複以上三個步驟直到處理器被中斷

* riscv-arch-test

   RISC-V的架構測試，提供一些基礎的測試，用來確認risc-v模型的行為在執行應用程序時是否符合RISC-V的標準。







* 參考資源:

   https://ithelp.ithome.com.tw/articles/10264836?sc=rss.iron

   https://github.com/sysprog21/rv32emu

   https://hackmd.io/@Risheng/rv32emu

