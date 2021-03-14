
https://docs.godotengine.org/ja/stable/getting_started/workflow/export/exporting_for_android.html

```
    install java
    https://adoptopenjdk.net/index.html
        $ which java
        /c/Program Files/AdoptOpenJDK/jdk-11.0.10.9-hotspot/bin/java

        $ java -version
        openjdk version "11.0.10" 2021-01-19
        OpenJDK Runtime Environment AdoptOpenJDK (build 11.0.10+9)
        OpenJDK 64-Bit Server VM AdoptOpenJDK (build 11.0.10+9, mixed mode)

    キーの作成
        keytool -keyalg RSA -genkeypair -alias androiddebugkey -keypass android -keystore debug_godot.keystore -storepass android -dname "CN=Android Debug,O=Android,C=US" -validity 9999 -deststoretype pkcs12

    メニュー > エディタ > エディタ設定

        adb
            C:/Users/ユーザ名/AppData/Local/Android/Sdk/platform-tools/adb.exe
        jarsigner
            /c/Program Files/AdoptOpenJDK/jdk-11.0.10.9-hotspot/bin/jarsigner.exe
        Debug Keystore
            キーの作成で作成したファイル debug_godot.keystore
        Debug Keystore User
            androiddebugkey
            キーの作成で指定したもの
        Debug keystore Pass
            android
            キーの作成で指定したもの
```