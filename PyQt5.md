# Table of contents

1. [Installing PyQt5](#installing-pyqt5)
2. [Using Qt Designer](#using-qt-designer)
 
# Installing PyQt5
https://pypi.org/project/pyqt5-tools/

Open Anaconda Prompt (run as administrator if needed) and run
```bash
pip install pyqt5-tools
```

Output
```bash
Installing collected packages: python-dotenv, qt5-applications, qt5-tools, pyqt5, pyqt5-plugins, pyqt5-tools
Successfully installed pyqt5-5.15.2 pyqt5-plugins-5.15.2.2.0.1 pyqt5-tools-5.15.2.3.0.2 python-dotenv-0.15.0 qt5-applications-5.15.2.2.1 qt5-tools-5.15.2.1.0.1
```

# Using Qt Designer
### How to see the UI preview In Qt Designer?
`Ctrl + R`

### How to convert Qt Designer's .ui file to .py file in terminal

```bash
pyuic5 -x main.ui -o main.py
```

### How to convert Qt Designer's .ui file to .py file from within PyCharm
Create Pyuic (choose any name you want) tool in External Tools. 

Steps:
1. Name: `Pyuic`
2. Program: `C:\ProgramData\Anaconda3\python.exe`
3. Arguments: `-m PyQt5.uic.pyuic -x sample.ui -o sample.py`
4. Working directory: `D:\pyqt5_tutorials`

Launch Tools->External Tools->Pyuic

[Reference](https://www.programmersought.com/article/4742684990/)

