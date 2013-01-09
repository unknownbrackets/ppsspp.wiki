* Check x1,y1: https://github.com/hrydgard/ppsspp/issues/260
* Check fbo reuse matching
* Walk pointers in texcache code?
* Warnings:
```
Core/HLE/sceKernelModule.cpp:906:13: warning: 
      comparison of unsigned expression < 0 is always false

Core/HLE/sceKernelThread.cpp:1865:48: warning: 
      more '%' conversions than data arguments [-Wformat]
        DEBUG_LOG(HLE, "sceKernelWaitThreadEnd(%i, %08x)", threadID);

Core/HLE/sceMpeg.cpp:514:30: warning: comparison
      of unsigned expression < 0 is always false [-Wtautological-compare]
        } else if (ctx->mpegVersion < 0) {

Core/HLE/sceMpeg.cpp:539:30: warning: comparison
      of unsigned expression < 0 is always false [-Wtautological-compare]
        } else if (temp.mpegVersion < 0) {

Core/HLE/sceMpeg.cpp:747:51: warning: more '%'
      conversions than data arguments [-Wformat]
  ...WARN_LOG(HLE, "sceMpegUnRegistStream(%08x, %i, %i): bad mpeg handle", mpeg, streamUid...

Core/HLE/sceMpeg.cpp:915:17: warning: comparison
      of unsigned expression < 0 is always false [-Wtautological-compare]
        if (numPackets < 0) {

Core/HLE/sceMpeg.cpp:993:30: warning: comparison
      of unsigned expression < 0 is always false [-Wtautological-compare]
                if (ctx->mpegLastTimestamp < 0 || sceAu.pts >= ...

Core/HLE/sceMpeg.cpp:1231:49: warning: more '%'
      conversions than data arguments [-Wformat]
        DEBUG_LOG(HLE, "SceMp3ResetPlayPosition(%08x, %i)", mp3);
```
 * Mac -> .app?