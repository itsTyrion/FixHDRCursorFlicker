# FixHDRCursorFlicker

I get an annoying flicker whenever my cursor shows/hides during fullscreen HDR playback, absolutely nothing I tried fixed it.  
Since it doesn't happen with any other UI visible, even 1 pixel of another window... I made this 1x1 pixel overlay.   
Stupid? Maybe. Works? Yes. Visible? Only if you reeeeeally pay attention to your most top-left pixel.


## How to build:
I built the GitHub release with MinGW: ` x86_64-w64-mingw32-gcc -O2 -mwindows -o HDRFix.exe hdrfix.c -lshell32`  
If you want to use MSVC (Visual Studio) instead: `cl hdrfix.c /O2 /Fe:HDRFix.exe /link user32.lib gdi32.lib shell32.lib`  
That's all. 
