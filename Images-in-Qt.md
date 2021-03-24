## Image in Qt

`Qt` provides four classes for handling image data:  [QImage](https://doc.qt.io/qt-5/qimage.html), [QPixmap ](https://doc.qt.io/qt-5/qpixmap.html#details), [QBitmap](https://doc.qt.io/qt-5/qbitmap.html) and [QPicture](https://doc.qt.io/qt-5/qpicture.html) 

Other links: [QPainter](https://doc.qt.io/qt-5/qpainter.html) [QLabel](https://doc.qt.io/qt-5/qlabel.html) [QAbstractButton](https://doc.qt.io/qt-5/qabstractbutton.html)  [QPaintDevice](https://doc.qt.io/qt-5/qpaintdevice.html) 

1. A `QPixmap`can easily be displayed on the screen using  `QLabel` (using its `pixmap` property) or `QAbstractButton` (using its icon property).
2. Because `QPixmap` is a `QPaintDevice` subclass,  `QPainter` can be used to draw directly onto `pixmap`.
3. Because `QImage` is a `QPaintDevice` subclass,  `QPainter` can be used to draw directly onto images.
4. Pixels can only be accessed through `QPainter` functions or by converting the `QPixmap` to a `QImage`.
5. Typically, the `QImage` class is used to load an image file, optionally manipulating the image data, before the `QImage` object is converted into a `QPixmap` to be shown on screen. 



Terminology:

1. Depth of a `QImage` is = bits per pixel (bpp)
2. `uchar* QImage::bits()`



Useful funtions:

1. `QtGui.QPixmap.fromImage` - converts from `QImage` to `QPixmap`
2. `QtGui.QPixmap.fromImage` - converts from `` 

Imported colored images:

QImage::Format_RGB32 (format value = 4, [see]( https://doc.qt.io/qt-5/qimage.html#Format-enum)), depth = 32, size = PyQt5.QtCore.QSize(800, 410), size in bytes = 1312000 

Imported grayscale images (the image is **NOT** stored as a single channel but as RGB with only gray colors):

QImage::Format_RGB32 (format value = 4, [see]( https://doc.qt.io/qt-5/qimage.html#Format-enum)), depth = 32, size = PyQt5.QtCore.QSize(800, 410), size in bytes = 1312000

