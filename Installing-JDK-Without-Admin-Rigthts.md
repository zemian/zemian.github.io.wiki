[x] JDK 11 comes with simple zip file package, so there is no special setup needed!

[x] Setup JDK8 jdk-8u202-windows-x64

You can install this JDK with manual extract from the install `.exe`. After you extract the `tools.zip`, you must run the `unpack` commands before you can use the JDK.

```
1. Extract the .exe with 7-zip tool.
2. Extract the tools.zip in ".rsrc\1033\JAVA_CAB10\111"
3. Open cmd.exe console, cd into the extracted tools folder, and then run unpack:
     for /r %x in (*.pack) do .\bin\unpack200 -r "%x" "%~dx%~px%~nx.jar"
4. Rename tools folder to jdk-8u202, and then you can move it to any where in your file system. This will be your JAVA_HOME location.

If you need the JDK source, extract the src.zip in ".rsrc\1033\JAVA_CAB9\110" into your JAVA_HOME directory.
```

See https://stackoverflow.com/questions/10891405/installing-jdk-without-administrator-privileges

[x] Setup JDK7 jdk-7u80-windows-x64

The unzip of `.exe` will only contains `tools.zip`! You will still need to run the `unpack` step#3 as in JDK8 above to complete the setup.

NOTE: The above does not come with `src.zip`! You need to download this separately from another source. But if you install the `.exe` with Admin Rights, it does come with `src.zip`!

[x] Setup JDK6 jdk-6u45

Same instructions as JDK8