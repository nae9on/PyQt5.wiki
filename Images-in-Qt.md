## Image in Qt

`Qt` provides four classes for handling image data:  [QImage](https://doc.qt.io/qt-5/qimage.html), [QPixmap ](https://doc.qt.io/qt-5/qpixmap.html#details), [QBitmap](https://doc.qt.io/qt-5/qbitmap.html) and [QPicture](https://doc.qt.io/qt-5/qpicture.html) 

Other links: [QPainter](https://doc.qt.io/qt-5/qpainter.html) [QLabel](https://doc.qt.io/qt-5/qlabel.html) [QAbstractButton](https://doc.qt.io/qt-5/qabstractbutton.html)  [QPaintDevice](https://doc.qt.io/qt-5/qpaintdevice.html) 

1. A `QPixmap`can easily be displayed on the screen using  `QLabel` (using its `pixmap` property) or `QAbstractButton` (using its icon property).
2. Because `QPixmap` is a `QPaintDevice` subclass,  `QPainter` can be used to draw directly onto `pixmap`.
3. Because `QImage` is a `QPaintDevice` subclass,  `QPainter` can be used to draw directly onto images.
4. Pixels can only be accessed through `QPainter` functions or by converting the `QPixmap` to a `QImage`.
5. Typically, the `QImage` class is used to load an image file, optionally manipulating the image data, before the `QImage` object is converted into a `QPixmap` to be shown on screen. 



Terminology:

1. Depth of a `QImage` is = bits per pixel (`bpp`)
2. `uchar* QImage::bits()` i.e. `dtype('uint8') `



Useful functions:

1. `QtGui.QPixmap.fromImage` - converts from `QImage` to `QPixmap`
2. `QtGui.QPixmap.fromImage` - converts from `` 



Examples of images read as `QImage`:

| `QImage` property                                        | `cv::IMREAD_GRAYSCALE`                                       | `cv::IMREAD_COLOR`                                           |
| -------------------------------------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| `OpenCV` properties                                      | `rows = 410, cols = 800, channels = 1 depth = 0 (CV_8U - 8-bit unsigned integers)` | `rows = 410, cols = 800, channels = 3 depth = 0 (CV_8U - 8-bit unsigned integers)` |
| `width`                                                  | 800                                                          | 800                                                          |
| `height`                                                 | 410                                                          | 410                                                          |
| `depth`                                                  | 8                                                            | 32 ([QRgb](https://doc.qt.io/qt-5/qcolor.html#QRgb-typedef) 3 RGB channels and 1 alpha channel) |
| `size in bytes`                                          | 328000                                                       | 1312000                                                      |
| [format](https://doc.qt.io/qt-5/qimage.html#Format-enum) | 24                                                           | 4                                                            |
| `bytesPerLine`                                           | 800                                                          | 3200                                                         |
| `colorCount`                                             | 0                                                            | 0                                                            |