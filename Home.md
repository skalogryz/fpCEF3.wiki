# Specifics

## (Cocoa) Bundles vs Lazarus Bundles
Whenever Lazarus creates an OSX bundle, it puts a symbolic link to an executable into the bundle.
  
    prog
    prog.app
      Contents
        MacOS
          prog --> ../../../prog

CEF library is using NSBundle class to detect the bundle. The bundle detection FAILs and the library starts complaining about missing files and resources. Thus instead of the symbolic link an actual executable MUST be used!

Whenever debugging version of the framework fails to detect the bundle, it would spit out a message

     [1214/225716:FATAL:bundle_locations.mm(62)] Check failed: new_bundle. Failed to load the bundle at Contents/Frameworks/Chromium Embedded Framework.framework
