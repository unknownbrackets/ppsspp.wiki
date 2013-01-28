Function at 08822e68 returns 0, which it's not happy with.  That's ultimately caused by 08822fb8 returning 0.  Not sure what it's trying to do.

Happens right after an idle context switch, so maybe wrong thread switching / too early?  Does call some async IO funcs.