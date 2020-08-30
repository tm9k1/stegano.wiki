> Here I cloned the repo at my desktop, let QtCreator build in a folder besides source and made a directory myself `stegano-win10_x64` and passed that to cqtdeployer.

### Software used: **windeployqt.exe** (comes with Qt - minGW)

Using this software collects all the runtime libraries and puts them besides the executable built by the project. Then just share the zip or make an installer on top of it. 

1. make a release build from Qt Creator.
1. copy over `stegano.exe` from release build to a separate folder, say `REL_FOLDER`.
1. add `Qt/(MAJOR_V).(MINOR_V).(PATCH_V)/(compiler)/bin` to PATH for ease of use if not done already.
1. run this command:-

    ```
    windeployqt.exe ${REL_FOLDER}/stegano.exe --qmldir "C:\Users\Piyush Aggarwal\Desktop\stegano"
    ```
    <pre>
    > - `windeployqt.exe` was installed in                         :  `Qt/(MAJOR_V).(MINOR_V).(PATCH_V)/(compiler)/bin`
    > - pass the binary's location to `windeployqt.exe`            :  `${REL_FOLDER}/stegano.exe`
    > - pass qmldir location so it can pick up all the QMLs used   :  `-qmldir "C:\Users\Piyush Aggarwal\Desktop\stegano"`    </pre>

1. that's it. You're done. Now package it however you'd like.

## ALTERNATIVE
 Alternatively just use CQtDeployer for Windows.

```
.\cqtdeployer.bat allQmlDependes -bin "C:\Users\Piyush Aggarwal\Desktop\build-stegano-Desktop_Qt_5_15_0_MinGW_64_bit-Release\stegano.exe" -qmake C:\Qt\5.15.0\mingw81_64\bin\qmake.exe -qmldir "C:\Users\Piyush Aggarwal\Desktop\stegano" -targetDir "C:\Users\Piyush Aggarwal\Desktop\stegano-win10_x64\"
```
> I did not add `cqtdeployer.bat`'s location to my PATH var and just called it from within its location.

you can find `cqtdeployer.bat` within the CQtDeployer install directory. CQtDeployer adds a variable to env, you can use that instead of adding the address to path. Adding to path allows you to simply call `cqtdeployer`.

### Trade-off

The package is ~150 MB that is ~40 MB more than the release package made by windeployqt.

### Advantage

You can build a installer out of CQtDeployer. That's pretty cool.


