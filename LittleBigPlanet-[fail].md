Gets stuck at 088c0294, where (without calling any syscall), it expects its own functions to return 0.  Manually forcing it to take the right branch makes the game start and go in game (broken graphics abound.)

Some suspects called before that:
 * sceDisplayWaitVblankStart
 * sceKernelSuspendDispatchThread
 * sceKernelResumeDispatchThread

More likely caused by audio.

```
<@artart78> *(0x08BF41D4) = 100, 101, or something like that, whatever

<@artart78> 47:54:268 /home/artart78/prog/psp/ppsspp/Core/MIPS/MIPSInt.cpp:432 E[CPU]: [user_main] Writing 85000018 from 08ac76cc
<@artart78> 47:54:453 /home/artart78/prog/psp/ppsspp/Core/MIPS/MIPSInt.cpp:432 E[CPU]: [snd_tick_timer_thread] Writing 05000018 from 08ac803c
<@artart78> see
<@artart78> the snd_tick_timer_thread removes the first bit which means "sound has been played" basically
<[Unknown]> so it's probably a rescheduling issue
<@artart78> because it loops on this value staying the same, with the first bit set
<@artart78> yes, snd_tick_timer_thread is not correctly updated
<@artart78> the lower bits of this value seem to be some counter

<@artart78> 0x85000000 + x is set by user_main, then 0x05000000 + x is set by snd_tick_timer_thread, then 0x85000000 + x + 1 is set by user_main and it stops because this value stays the same
```