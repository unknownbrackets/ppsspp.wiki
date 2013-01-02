Status as of: 2012-01-01

Calls sceKernelWakeupThread(0), which probably should have a value, or else wakes all threads or something.  Manually waking main_thread 0x14 makes it run.

Logs `WARNING : exception-causing add at 08930be4`, but doesn't seem to cause any problems...

Has some problems showing fonts correctly, and flickers like mad.  Seems to run much faster than jpcsp, though, even with interpreter.  Has graphical glitches (texcache?)

Goes in game, save/load works, may be fully playable with the above fixed.