The example is based of LCLSimple and Subprocess (which comes as a default CEF sub-process application)

### Prerequisites 
1. grab fpcef3 sources.

2. have Lazarus available (fpc 3.0.0 is recommended for 64-bit support)

3. install or compile CEF Lazarus component. (install is not necessary, if you don't want to edit the component on the form) 

### Subprocess
1. open subprocess

2. make sure to setup compilation target to OS "darwin", CPU "x86_64", and LCLWidgetSet macro to Cocoa even though this subprocess is not an LCL widget based app. (Otherwise compiler will choke on CarbonProc unit)

3. Create the application bundle for subprocess. You should see subprocess.app directory created.
in "Finder" you should be able to right-click on the subprocess.app and select "Show Package Contents" 

4. compile project and copy "subprocess" executable into the bundle under "Contants/MacOS" 

5. open and edit "Info.plist". You should be able to edit it using Xcode

6. Add a new parameter "Application is agent (UIElement)" for subprocess.app "Info.plist"

### LCLSimple
3. open LCLSimple project, available in "Examples" directory of fpcef3

4. make sure to setup compilation target to OS "darwin", CPU "x86_64"

5. hit "Create Application Bundle" (you should see simple.app directory available) 

6. **IMPORTANT** modify TMainform.FormCreate method as following (see [Modified routine](#modified-routine) below).
This will enable single process mode, and an external sub process will not be needed
    


9. compile the project ("simple" executable should generate)

10. open simple.app bundle (you can do it by either using command line and "cd" into the bundle) or using Finder, you need to right-click and select "Show Package Content" in the opened popup window.

11. in the bundle open "Contents" directory.

12. create "Frameworks" directory there and enter it.

13. copy "Chromium Embedded Framework" framework (available with a cefbuild, use 3.2743)

14. copy "subprocess.app" to the directory.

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
      CefBrowserSubprocessPath :=
        ExtractFileDir(ExtractFileDir(ExpandFileName(Paramstr(0))))
        +PathDelim+'Frameworks/subprocess.app/Contents/MacOS/subprocess';
        ;
      {$else}
      CefBrowserSubprocessPath := '.' + PathDelim + 'subprocess'{$IFDEF WINDOWS}+'.exe'{$ENDIF};
      {$endif}
    end; 

## Notes

* CEF library expects that the subprocess application bundle and executable would be named "<APPNAME> Helper". In this particular case that means that it would be named "Simple Helper". If you don't provide the bundle it will attempt to create it for you :(  But if you following the naming convention (i.e. would rename subprocess executable and the bundle into "Simple Helper", then you don't have to provide CefBrowserSubProcess path at all, as CEF framework will look-up in default paths.