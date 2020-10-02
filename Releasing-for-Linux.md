### Software used: [CQtDeployer](https://github.com/QuasarApp/CQtDeployer)

1. install Qt creator from online/ offline installer
1. load the project
1. make a release build from Qt Creator
1. run this command:-

    ```
    ~/CQtDeployer/1.4/cqtdeployer.sh allQmlDependes -bin stegano -qmake ~/Qt/5.15.0/gcc_64/bin/qmake -qmldir ~/steganography/Steganography/ -targetDir ~/release/
    ```
    
    <pre>
    > - CQtDeployer was installed in                               : `~/CQtDeployer/1.4/cqtdeployer.sh`
    > - To get QtQuick libs in the release, add                    :  `allQmlDependes`
    > - pass the binary(relative address) to CQtDeployer           :  `-bin stegano` 
    > - pass qmake binary's address to CQtDeployer                 :  `-qmake ~/Qt/5.15.0/gcc_64/bin/qmake`
    > - pass qmldir location so it can pick up all the QMLs used   :  `-qmldir ~/steganography/Steganography/`
    > - pass targetDir where all the release files should assemble : `-targetDir ~/release/`</pre>
1. that's it. You're done.
