It is possible to create fat binaries on OSX (iOS). A binary that would include multiple architectures in it (i.e. both: i386 and x86_64). 
Well, there's no real benefit to do that. Since last 32-bit only Macs were on sale 10 years ago. See [this stackoverflow] (http://apple.stackexchange.com/questions/99640/how-old-are-macs-that-cannot-run-64-bit-applications)  page for more info and references. 10-years ago... well, that's a lot!

CEF dropped support 32-bit version for OSX some time ago, even though, they still provide 32-bit versions for other OSes. It's hard to say why, because supporting 2 platforms for OSX is much easier. (due to the possibility of 1) fat binaries 2) frameworks ).

Nevertheless one can use [lipo](http://www.manpages.info/macosx/lipo.1.html) tool  to make a fat binary (i.e. for the framework) and/or application.

CEF 64-bit version is far more advanced than the last 32-bit version released. So be careful, when adopting the code. 
Using 32-bit version might seem more comfortable (since it's more debugged, and some other libraries being available as 32-bit versions only)