> :scream: Tablet glitches are hard to deal with on Windows.  And they're often not even our fault.  

We get a lot of tablet issues on Windows which are a result of us using a separate library called [GDK][gdk] to handle tablet input. The "win32" backend to GDK is not very thoroughly tested for all possible tablets, because Windows is a minority operating system for the parent [GTK][gtk] project. Tablet support can be particularly hard to get working because the GTK developers don't have access to all tablet models out there.

When it works, it works. When it doesn't, you may see:

* _Loss of precision:_ i.e. offsets between the cursor and the paint position. May be caused by multiple monitors.
* _Crashes:_ These are upstream issues which need to be reported to [GTK]'s bug tracker. See [[Debugging crashes on Windows]] for a quick intro to capturing the info the developers will need.
* _Missing pressure or tilt._ This may be caused by an incomplete tablet setup, or by a missing `wintab32.dll`.

We'll try to get you testing so that you can report the problem appropriately. But don't be discouraged 




[gtk]: 