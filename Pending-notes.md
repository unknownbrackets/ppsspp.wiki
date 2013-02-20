* Check x1,y1: https://github.com/hrydgard/ppsspp/issues/260
* Mac -> .app?
* conditional breakpoints with console ui?
* thread funcs
* avoid copying regs (at least on idle0/idle1 switching)?
* callbacks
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
* Deleting textures breaking things, or else somehow broke? https://github.com/hrydgard/ppsspp/compare/634b911...d56f305
* Look for the missing flush commands?
* colorref: https://github.com/hrydgard/ppsspp/pull/678#issuecomment-13465095
* Test each of the vcmp cases.
* How often is a dlist reused?  without change?
* How often does the pc not increase by 4?
* Optimize Comp_Vmmov with SIMD using [this method] (http://www.masmforum.com/board/index.php?topic=16095.msg135046#msg135046).
* Figure out which flush is missing: https://github.com/hrydgard/ppsspp/commit/f0c632131e60f9909ae9997be745eac8b337c0bf#commitcomment-2605167