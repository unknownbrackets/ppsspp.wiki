Status as of: 2012-01-05

ModuleDispatcher waits on a mutex indefinitely.  Waking it manually helps.

Then `sceKernelWaitThreadEnd()` clearly needs fixing (exit code, etc.) and `sceKernelLoadModule()` clearly needs to reschedule.  Not hard fixes, but will want to do tests.

After that it still doesn't load.