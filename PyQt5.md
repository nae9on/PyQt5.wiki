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
In Qt Designer, after making a UI for preview do
`Ctrl + R`

Convert Qt's ui file to py file in terminal by doing

```bash
pyuic5 -x main.ui -o main.py
```

[Convert Qt's ui file to py file (Pycharm)](https://www.programmersought.com/article/4742684990/)

