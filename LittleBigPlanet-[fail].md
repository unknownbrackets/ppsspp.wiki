Gets stuck at 088c0294, where (without calling any syscall), it expects its own functions to return 0.  Manually forcing it to take the right branch makes the game start and go in game (broken graphics abound.)

Most likely suspects called before that:
 * sceDisplayWaitVblankStart
 * sceKernelSuspendDispatchThread
 * sceKernelResumeDispatchThread