# Table of contents

1. [References](#references)
2. [Installing PyQt5](#installing-pyqt5)
3. [Using Qt Designer](#using-qt-designer)


# References

[QtDesigner and PyQt5: The right and wrong way to use them together](https://www.youtube.com/watch?v=XXPNpdaK9WA)



# Qt and PySimpleGUI comparison

1. Qt and PySimpleGUI are both great tools with their own strengths ([some general comparison](https://www.slant.co/versus/22768/28865/~pyqt_vs_pysimplegui)).
2. **Due to the following advantages of Qt over PySimpleGUI, Qt was chosen to build the GUI framework** 

| [Qt](https://www.qt.io/)                                     | [PySimpleGUI](https://pysimplegui.readthedocs.io/en/latest/) |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| It is a framework written in C++ and also has official set of *Python* bindings. <br /><br />Warning: When looking up definition of PyQt's classes and functions in PyCharm, what we see is only the declaration but not the complete definition with the following comment "# real signature unknown; restored from __doc__". Therefore often Qt's API documentation in C++ needs to be looked up. Also basic C++ knowledge is needed to be able to work efficiently with Qt.<br /><br />Reason: Python modules implemented in C++ do not necessarily contain any information for method signatures; moreover, the signature parsing that is available through the C API of Python is more flexible than what can be expressed in Python itself. Therefore, there is no way for PyCharm to retrieve this information. | PySimpleGUI is a Python package and is not compatible with C++ |
| Has got a forms designer [Qt Designer](https://doc.qt.io/qt-5/qtdesigner-manual.html) to automate GUI building process | No forms designer                                            |
| More widely used (searching Qt Designer in stack-overflow returns 5322 results) | Less widely used (searching PySimpleGUI in stack-overflow returns 835 results) |
| Very powerful and suitable for very large-scale applications (ex [ParaView ](https://www.paraview.org/)from Kitware Inc.).<br />Note: since it is huge framework it has a steep learning curve | Powerful and very easy to learn but is not suitable for making very large scale applications |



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