
Android apk file exported by Godot could not be install.

TL;DR

- Godot 3.4.2 using Android SDK that has build-tools version 28.0.3 with incorrect JDK setting could not export Android's apk file.
    - No error messages displayed when to use Android SDK's build-tools 28.0.3.
    - Godot running with '--verbose' in console will output extra messages.
- apksigner.bat in Android SDK's build-tool 28.0.3 does not exit with error code.
    - apksigner.bat in 30.0.0 fixes this behavior.
- apksigner.bat in Android SDK's build-tool 28.0.2 works with JDK 1.8 not 11.
- Godot seeks and uses the apksigner command that is found in first time in build-tools' sub directories. Godot doesn't seem care which version of build-tools to use.

----

I experienced that the apk file exported by Godot can't be installed to the Android smartphone. Godot shows no error messages displayed when to export.

I found that the apk file wasn't signed by Godot as manually signed apk file could be installed.

Godot can output messages by starting it with '--verbose' option.
Output messages of export said that apksigner failed to sign the apk file.

```
$ /path/to/Godot_v3.4.2-stable_win64.exe/Godot_v3.4.2-stable_win64.exe --verbose

Signing debug binary using:
C:/Users/XXXXXX/AppData/Local/Android/Sdk/build-tools/28.0.3/apksigner.bat sign --verbose --ks C:/Users/XXXXXX/.android/debug.keystore --ks-pass pass:android --ks-key-alias androiddebugkey D:/projects/FlyImages.apk

ERROR: No suitable Java found. In order to properly use the Android Developer
Tools, you need a suitable version of Java JDK installed on your system.
We recommend that you install the JDK version of JavaSE, available here:
  http://www.oracle.com/technetwork/java/javase/downloads

If you already have Java installed, you can define the JAVA_HOME environment
variable in Control Panel / System / Avanced System Settings to point to the
JDK folder.

You can find the complete Android SDK requirements here:
  http://developer.android.com/sdk/requirements.html


Verifying signed build using:
C:/Users/XXXXXX/AppData/Local/Android/Sdk/build-tools/28.0.3/apksigner.bat verify --verbose D:/projects/FlyImages.apk

ERROR: No suitable Java found. In order to properly use the Android Developer
Tools, you need a suitable version of Java JDK installed on your system.
We recommend that you install the JDK version of JavaSE, available here:
  http://www.oracle.com/technetwork/java/javase/downloads

If you already have Java installed, you can define the JAVA_HOME environment
variable in Control Panel / System / Avanced System Settings to point to the
JDK folder.

You can find the complete Android SDK requirements here:
  http://developer.android.com/sdk/requirements.html


Successfully completed signing build.
```

Godot uses apksingner in Android SDK build-tools 28.0.3 which is the oldest version in my environment. There is version 30.0.3 of build-tools that [the document mentioned](https://docs.godotengine.org/en/stable/tutorials/export/exporting_for_android.html) but it is not used.

apksinger of 28.0.3 doesn't exit with error code.
This behavior was fixed as of build-tools 30.0.0.
As a test, after replacing apksigner.bat of 28.0.3 with one of 30.0.0,
Godot showed error dialogs like following.

![error dialog1](https://user-images.githubusercontent.com/58840595/152630724-5f39ef9b-d48f-4d91-a220-ec06a88c0a4f.png)

![error dialog2](https://user-images.githubusercontent.com/58840595/152630728-0436c3c6-0e07-43a9-bdb0-5d304bb60e31.png)


Apksigner of 28.0.3 uses JDK 1.8 and doesn't work if JDK is 11.
This version of apksigner uses find_java64.exe to find JDK.
find_java64.exe could not detect JDK 11.

My JAVA_HOME was Android Studio default JDK ```C:\Program Files\Android\Android Studio\jre ```, whose version was 1.8 for Android Studio 4.2 but it changed to 11 for Android Studio Arctic Fox. That might be cause of the problem.

I also wondered why Godot doesn't use apksigner of 30.0.3.
Godot seeks and uses apksigner that is found first in build-tools' sub directories. 
Godot doesn't seem care which version of build-tools to use.

https://github.com/godotengine/godot/blob/1891c8e172786c05d3e3217e275765c47695dfbb/platform/android/export/export_plugin.cpp#L2010-L2048
```c++
// There are additional versions directories we need to go through.
da->list_dir_begin();
String sub_dir = da->get_next();
while (!sub_dir.empty()) {
    if (!sub_dir.begins_with(".") && da->current_is_dir()) {
        // Check if the tool is here.
        String tool_path = build_tools_dir.plus_file(sub_dir).plus_file(apksigner_command_name);
        if (FileAccess::exists(tool_path)) {
            apksigner_path = tool_path;
            break;
        }
    }
    sub_dir = da->get_next();
}
da->list_dir_end();
```