* Check x1,y1: https://github.com/hrydgard/ppsspp/issues/260
* Mac -> .app?
* conditional breakpoints with console ui?
* thread funcs
* avoid copying regs (at least on idle0/idle1 switching)?
* callbacks https://github.com/hrydgard/ppsspp/issues/1082
* slow tests (pmf)
* fix cancel wait / thread end waitingThreads?
* check stack space for interrupts
* vpl cleanup
* make rtc / realtime stuff deterministic
* c7a9c408270cc188be90b3afb5efc2b7cbcf00ce
* examine just stdout from games / printfs
* open(umd0:) failing?
* Try to improve vai cache perf more.
* Try to reduce flicker of bad textures better.
* Maybe use invalidations for vai as well?
* Test each of the vcmp cases.
* Optimize Comp_Vmmov with SIMD using [this method] (http://www.masmforum.com/board/index.php?topic=16095.msg135046#msg135046).
* version check (https://github.com/hrydgard/ppsspp/issues/1017#issuecomment-15366950)
* more dispatch checks [initial] (https://github.com/hrydgard/ppsspp/issues/339#issuecomment-15327998) [potential game fix] (https://github.com/hrydgard/ppsspp/issues/1164#issuecomment-15939836)
* [strange Chinese font texture invalidation?] (https://github.com/hrydgard/ppsspp/commit/0cd65102afe4a000f99388261f16c325ecfebeac#commitcomment-3105096)
* Test [more of sceDisplay, etc.] (https://github.com/hrydgard/ppsspp/issues/1575#issuecomment-17145264)