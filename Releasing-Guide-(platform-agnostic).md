### Software used: [CQtDeployer](https://github.com/QuasarApp/CQtDeployer)

1. install Qt creator from online/ offline installer
1. load the project
1. make a release build from Qt Creator
1. install CQtDeployer
1. run this command:-

    ```
    cqtdeployer -bin ~/build-stegano-Desktop-Release/stegano -qmlDir ~/stegano -targetDir ~/release -recursiveDepth 3
    ```
    
    <pre>
    > - pass the binary(relative address) to CQtDeployer           :  `-bin ~/build-stegano-Desktop-Release` 
    > - pass qmldir location so it can pick up all the QMLs used   :  `-qmlDir ~/stegano`
    > - pass targetDir where all the release files should assemble :  `-targetDir ~/release/`
    > - recursively add dependencies for 3 levels of build deps    :  `-recursiveDepth 3` </pre>

1. that's it. You're done.
