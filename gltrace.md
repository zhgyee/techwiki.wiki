#android usage
## commands
```
adb shell setprop debug.egl.trace systrace
adb shell setprop debug.egl.debug_proc com.idsee.ar
adb shell stop
adb shell start
run app
```

##TRACING OPTIONS
The type of tracing is controlled by the debug.egl.trace property, which can
take three values:
	* systrace
	* error
	* number 1

1. When debug.egl.trace is systrace, then the GLES calls are redirected to the Systrace subsystem

2. If debug.egl.trace is error, the tracer will log (logcat log) the errors in the GLES functions plus a callstack.

3. Setting debug.egl.trace to 1 will redirect the tracing to Android log (logcat again).

Here though, if you also set *debug.egl.debug_proc* to a valid process name, then
only that application will be traced, and the collected data will be sent to your developing machine.
