# Introduction
The following are some of the JavaCV classes used to show and record a video from a video camera linked to the computer. There are some basic generic classes used as general line, those are extended to create different classes based on the specific needs.
The following are based on the study of the source code and some experiment with Java.
# Frame
[APIDocs](http://bytedeco.org/javacv/apidocs/org/bytedeco/javacv/Frame.html)

Frame is the frame of a video, and it encompasses both the image data and the data of the audio. It is used by the classes CanvasFrame (shows the user), FrameGrabber (get the frame from a video or a webcam), FrameRecorder (stores it on the hard disk), and their subclasses. By using FrameConverter you can convert a frame into other types of images as Bitmap (Android), Mat (OpenCV) or BufferedImage (Java) and vice versa.

The class is basically a set of data associated with the frame:
* public int imagewidth, imageHeight, imageDepth, imageChannels, imageStride; width, height, number of bits associated with each channel (there are various constants DEPTH_ *), number of channels and stride, or the number of bytes that separate the beginning of a line of the image and the beginning of the next line, It is typically equal to the width plus the number of bytes used as padding, which influence the way in which the image is saved in memory
* public buffer [] image; Buffer that contains the pixels of one of the channels of the image, but in the constructor is an array is created with length 1, despite what I think it has a buffer for each channel of the image. Based on the value of the Buffer imageDepth created is prepared for a data type specifically (ByteBuffer, ShortBuffer, IntBuffer, DoubleBuffer, ...)
* public int SampleRate, audioChannels; are information related to the variable buffer [] samples, are probably the sampling frequency of and the number of audio channels of audio associated with frame
* public buffer [] samples; Buffer containing audio samples, it is an array, and each element is an audio channel
* public Object opaque; an Object to Java, the object contains the underlying data "The underlying data objects, for example, AVFrame, IplImage, or Matt." I think it is used when the frame is created from an image of another type ( like Mat OpenCV)
* public long timestamp; the time stamp associated with the frame at the time of its creation, the time at which it was created (in milliseconds since January 1, 1970)

Implements the interface [Indexable](http://bytedeco.org/javacpp/apidocs/org/bytedeco/javacpp/indexer/Indexable.html?is-external=true) of JavaCPP, you need to access the data object through a Indexer and its subclasses, providing access multidimensional (stuff related to large amounts of data) easy and efficient array of primitive data (int, byte, float, ...) and NIO Buffer (Not Blocking Input / Outbut they are Java's Buffer).
In addition to this class contains only three methods, one belongs to the interface Indexable, the others are clone() for the entire class or just for the buffer.