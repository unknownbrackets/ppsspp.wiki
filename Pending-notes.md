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

Performance:

```
 2.84% InterpretList (fastpath finished -> opsLeft > 0?  non-virt pre?  ptr walk?  pass in cmd to children?)
 2.13% ExecuteOp (compute on base change?, WORLDMATRIXDATA/PROJMATRIXDATA/BONEMATRIXDATA at all?)
 1.44% Int_Vmmul
 1.20% SasInstance::Mix
 0.75% PreExecuteOp
 0.62% Int_Vtfm
 0.60% PSPSetTexture (clutaddr a bit)
 0.58% __AudioUpdate
 0.57% DecimateTrackedVertexArrays
 0.54% Int_Special3 (ins)
 0.49% Int_FPUComp
 0.32% Int_VV2Op
 0.32% getExpCurveAt
 0.30% __KernelSave/LoadContext (VFPU optimization)
 0.26% Int_RType2
 0.21% Int_VVectorInit
 0.19% Int_RType3 (min, max, movn)
 0.19% WriteToHardware (uncached writes?  still happening?)
 0.16% Int_VMatrixInit
 0.15% Int_ShiftType (sllv, srav, srlv)
 0.10% *LwMutex (copying struct)
 0.10% Write_U32 (uncached writes?  still happening?)

Other:
 4.12% Int_VecDo3 (VFPU0)
 2.68% Int_Vminmax
 2.14% Int_VV2Op (vmov, vneg, vrsq, vsat0)
 0.68% Int_VVectorInit
```

TODO:
   how often is a dlist reused?
   how often does the pc not increase by 4?