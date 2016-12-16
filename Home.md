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

## Cocoa example based of LCLSimple

Here res instructions on how to compile a single process application base of LCLSimple example included in fpcef3 for Cocoa. 

1. grab fpcef3 sources.

2. have Lazarus available (fpc 3.0.0 is recommended for 64-bit support)

3. install or compile CEF Lazarus component. (install is not necessary, if you don't want to edit the component on the form) 

3. open LCLSimple project, available in "Examples" directory of fpcef3

4. go to Project Options 

5. hit "Create Application Bundle" (you should see simple.app directory available in 

6. make sure that your OS target is "darwin" 

7. make sure that your CPU target is "x86_64"

8. **IMPORTANT** modify TMainform.FormCreate method as following (see [[Modified routine|#modified-routine]] below).
This will enable single process mode, and an external sub process will not be needed

9. compile the project ("simple" executable should generate)

10. open simple.app bundle (you can do it by either using command line and "cd" into the bundle) or using Finder, you need to right-click and select "Show Package Content" in the opened popup window.

11. in the bundle open "Contents" directory.

12. create "Frameworks" directory there and enter it.

13. copy "Chromium Embedded Framework" framework (available with a cefbuild, use 3.2743)

14. go to simple.app/Contents

    cd simple.app/Contents/MacOS

15. delete symbolic link simple and copy the executable itself 

    rm simple
    cp ../../../simple ./

16. Run the application 

16-1. from command line, if you're in simple.app/Contents/MacOS folder simply run

    ./simple

16-2. or from Finder - double click on simple.app 

### Modified routine
    procedure TMainform.FormCreate(Sender: TObject);
    begin
      {$INFO subprocess is set here, comment to use main program as subprocess}
      {$ifdef darwin}
      CefSingleProcess:=true;
      {$else}
      CefBrowserSubprocessPath := '.' + PathDelim + 'subprocess'{$IFDEF WINDOWS}+'.exe'{$ENDIF};
      {$endif}
    end; 