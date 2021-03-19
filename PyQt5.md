# Table of contents

1. [References](#references)
2. [Installing PyQt5](#installing-pyqt5)
3. [Using Qt Designer](#using-qt-designer)


# References

[QtDesigner and PyQt5: The right and wrong way to use them together](https://www.youtube.com/watch?v=XXPNpdaK9WA)



# Installing PyQt5

https://pypi.org/project/pyqt5-tools/

Open terminal/anaconda prompt (run as administrator if needed) and run the following command

```bash
pip install pyqt5-tools
```

Output

```bash
Installing collected packages: python-dotenv, qt5-applications, qt5-tools, pyqt5, pyqt5-plugins, pyqt5-tools
Successfully installed pyqt5-5.15.2 pyqt5-plugins-5.15.2.2.0.1 pyqt5-tools-5.15.2.3.0.2 python-dotenv-0.15.0 qt5-applications-5.15.2.2.1 qt5-tools-5.15.2.1.0.1
```

Note: for projects using virtual environment, run the above command in the virtual environment.



# Using Qt Designer

## How to convert Qt Designer's .ui file to .py file

### Using terminal

Run Python UI Compiler 5 (pyuic5 ) as follows:

```bash
pyuic5 -o main_ui.py main_ui.ui
```

Note:

1. -x :- generate extra code to test and display the class but is not a good practice (see [QtDesigner and PyQt5: The right and wrong way to use them together](https://www.youtube.com/watch?v=XXPNpdaK9WA))
2. -o :- write generated code to file instead of stdout
3. --help :- see explanation of other flags

### From within QT Designer

Qt Designer -> Form -> View Python Code (didn't work for me)

### From within PyCharm

[Reference](https://www.programmersought.com/article/4742684990/)

Create Pyuic (choose any name you want) tool in External Tools. 

Steps:

1. Name: `Pyuic`
2. Program: `C:\ProgramData\Anaconda3\python.exe`
3. Arguments: `-m PyQt5.uic.pyuic -o .\DualImageViewer\main_ui.py .\DualImageViewer\main_ui.ui`
4. Working directory: `D:\pyqt5_tutorials`

Launch Tools->External Tools->Pyuic

## Qt Designer tips

1. To preview UI in Qt Designer do `Ctrl + R`