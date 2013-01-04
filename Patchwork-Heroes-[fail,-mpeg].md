Status as of: 2012-01-01

Two threads play tag, "Thread" and "main_thread".

Eventually, they stop, and main_thread goes off to do useful things like starting up sound.  However, Thread is left waiting and no one bothers to wake him up.

main_thread seems to use alarms as a substitute for sema timeouts.  Thread uses short timeouts followed by long ones.  Not clear why.

Manually waking Thread gets everything going.  Then it dies on mpeg, needs `scePsmfPlayerGetAudioOutSize()`.