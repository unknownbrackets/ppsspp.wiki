* Mac -> .app?
* avoid copying regs (at least on idle0/idle1 switching)?
* callbacks https://github.com/hrydgard/ppsspp/issues/1082
* slow tests (pmf)
* fix cancel wait / thread end waitingThreads?
* check stack space for interrupts - maybe in 0x08804000 range?
* ~~open(umd0:) failing?~~
* Try to improve vai cache perf more.
* ~~Try to reduce flicker of bad textures better.~~
* Maybe use invalidations for vai as well?
* Test each of the vcmp cases.
* Optimize Comp_Vmmov with SIMD using [this method] (http://www.masmforum.com/board/index.php?topic=16095.msg135046#msg135046).
* ~~more dispatch checks [initial] (https://github.com/hrydgard/ppsspp/issues/339#issuecomment-15327998) [potential game fix] (https://github.com/hrydgard/ppsspp/issues/1164#issuecomment-15939836)~~
* ~~Test [more of sceDisplay, etc.] (https://github.com/hrydgard/ppsspp/issues/1575#issuecomment-17145264)~~
* https://github.com/hrydgard/ppsspp/issues/704#issuecomment-26294016
* http://report.ppsspp.org/logs/kind/321
* udis86 http://udis86.sourceforge.net/ / https://github.com/vmt/udis86