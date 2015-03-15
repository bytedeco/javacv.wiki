# Hints for Converting OpenCV C/C++ code to JavaCV.

Created Mar 24, 2010 by shervin.emami

# Hints for Converting OpenCV C/C++ code to JavaCV

JavaCV is designed so that most OpenCV functions can be used in JavaCV in the exact same way as they would in C/C++ code. However there are many functions that need to be treated differently, such as when a pointer to a struct needs to be passed to OpenCV. So here is a basic guide to help anyone port their OpenCV code to JavaCV.


## How to use certain OpenCV functions in JavaCV

Here are examples for using the following functions in JavaCV:

<table cellpadding='0' border='1' cellspacing='0'>
<tbody valign='top'>
<tr>
<td><h3> OpenCV Code: </h3></td>
<td><h3> JavaCV Equivalent: </h3></td></tr>

<tr><td>
<pre><code>int i = cvRound(f);<br>
</code></pre>
</td><td>
<pre><code>int i = (int)Math.round(f);<br>
</code></pre>
</td></tr>

<tr><td>
<pre><code>cvNamedWindow("Out");<br>
</code></pre>
</td><td>
<pre><code>CanvasFrame canvas = new CanvasFrame("Out");<br>
</code></pre>
</td></tr>

<tr><td>
<pre><code>cvShowImage("Out", img);<br>
</code></pre>
</td><td>
<pre><code>canvas.showImage(img);<br>
</code></pre>
</td></tr>

<tr><td>
<pre><code>cvDestroyWindow("Out");<br>
</code></pre>
</td><td>
<pre><code>canvas.dispose();<br>
</code></pre>
</td></tr>

<tr><td>
<pre><code>CvCapture *cap = cvCreateFileCapture("lena.avi");<br>
</code></pre>
</td><td>
<pre><code>OpenCVFrameGrabber grabber = new OpenCVFrameGrabber("lena.avi");<br>
grabber.start();<br>
</code></pre>
</td></tr>

<tr><td>
<pre><code>CvCapture *cap = cvCreateCameraCapture(0);<br>
</code></pre>
</td><td>
<pre><code>OpenCVFrameGrabber grabber = new OpenCVFrameGrabber(0);<br>
grabber.start();<br>
</code></pre>
</td></tr>

<tr><td>
<pre><code>IplImage *img = cvQueryFrame(cap);<br>
if (!img) return;<br>
</code></pre>
</td><td>
<pre><code>IplImage img = grabber.grab();<br>
if (img == null) return;<br>
</code></pre>
</td></tr>

<tr><td>
<pre><code>cvReleaseImage(&amp;img);<br>
</code></pre>
</td><td>
<pre><code>cvReleaseImage(img);<br>
</code></pre>
</td></tr>

<tr><td>
<pre><code>int key = cvWaitKey(10);<br>
if (key) return;<br>
</code></pre>
</td><td>
<pre><code>KeyEvent key = canvas.waitKey(10);<br>
if (key != null) return;<br>
</code></pre>
</td></tr>

<tr><td>
<pre><code>CvVideoWriter *videoWriter = cvCreateVideoWriter("out.avi",<br>
  CV_FOURCC('M','J','P','G'), 15, cvSize(320,240), 1);<br>
</code></pre>
</td><td>
<pre><code>FrameRecorder recorder = new OpenCVFrameRecorder("out.avi", 320, 240);<br>
recorder.setVideoCodec(CV_FOURCC('M','J','P','G'));<br>
recorder.setFrameRate(15);<br>
recorder.setPixelFormat(1);<br>
recorder.start();<br>
</code></pre>
</td></tr>

<tr><td>
<pre><code>// Look for corners in 'img' that seem good for tracking,<br>
// storing them into 'corners' and 'count'.<br>
CvPoint2D32f corners[MAX_POINTS];<br>
int count = MAX_POINTS;<br>
<br>
cvGoodFeaturesToTrack(img, eig, temp, corners,<br>
  &amp;count, CORNER_QUALITY, CORNER_MIN_DISTANCE, MASK,<br>
  CORNER_BLOCK_SIZE, USE_HARRIS, K);<br>
</code></pre>
</td><td>
<pre><code>// Look for corners in 'img' that seem good for tracking,<br>
// storing them into 'corners' and 'count'.<br>
// This internally allocates MAX_POINTS points contiguously.<br>
// They are accessed using Pointer.position(i).<br>
CvPoint2D32f corners = new CvPoint2D32f(MAX_POINTS);<br>
int[] count = { MAX_POINTS };<br>
<br>
cvGoodFeaturesToTrack(img, eig, temp, corners,<br>
  count, CORNER_QUALITY, CORNER_MIN_DISTANCE, MASK,<br>
  CORNER_BLOCK_SIZE, USE_HARRIS, K);<br>
</code></pre>
</td></tr>

<tr><td>
<pre><code>// Use Optical Flow to compare 'prev_img' and 'prev_points'<br>
// with 'img', generating 'current_points' and 'status' arrays.<br>
char status[MAX_POINTS];<br>
CvPoint2D32f current_points[MAX_POINTS];<br>
CvPoint2D32f prev_points[MAX_POINTS];<br>
<br>
cvCalcOpticalFlowPyrLK(prev_img, img, prev_pyramid, pyramid,<br>
  prev_points, current_points, count,<br>
  cvSize(OPFLOW_WIN_SIZE, OPFLOW_WIN_SIZE),<br>
  OPFLOW_PYR_LEVEL, status, null, cvTermCriteria(CV_TERMCRIT_ITER |<br>
  CV_TERMCRIT_EPS, OPFLOW_MAX_ITERATIONS, OPFLOW_EPSILON), flags);<br>
</code></pre>
</td><td>
<pre><code>// Use Optical Flow to compare 'prev_img' and 'prev_points'<br>
// with 'img', generating 'current_points' and 'status' arrays.<br>
byte[] status = new byte[MAX_POINTS];<br>
CvPoint2D32f current_points = new CvPoint2D32f(MAX_POINTS);<br>
CvPoint2D32f prev_points = new CvPoint2D32f(MAX_POINTS);<br>
<br>
cvCalcOpticalFlowPyrLK(prev_img, img, prev_pyramid, pyramid,<br>
  prev_points, current_points, count,<br>
  cvSize(OPFLOW_WIN_SIZE, OPFLOW_WIN_SIZE),<br>
  OPFLOW_PYR_LEVEL, status, null, cvTermCriteria(CV_TERMCRIT_ITER |<br>
  CV_TERMCRIT_EPS, OPFLOW_MAX_ITERATIONS, OPFLOW_EPSILON), flags);<br>
</code></pre>
</td></tr>

<tr><td>
<pre><code>// Allocate and fill array, given x[], y[], and z[] arrays.<br>
CvPoint3D32f points[nPoints];<br>
for (int i = 0; i &lt; nPoints; i++) {<br>
    points[i] = cvPoint3D32f(x[i], y[i], z[i]);<br>
}<br>
</code></pre>
</td><td>
<pre><code>// Allocate and fill points array, given Point3d[] pts array.<br>
CvPoint3D32f points = new CvPoint3D32f(nPoints);<br>
for (int i = 0; i &lt; nPoints; i++) {<br>
    points.position(i).put(pts[i].x, pts[i].y, pts[i].z);<br>
}<br>
// The position is part of the state, but can be reset this way:<br>
targetPoints.position(0);<br>
</code></pre>
</td></tr>

<tr><td>
<pre><code>...<br>
</code></pre>
</td><td>
<pre><code>...<br>
</code></pre>
</td></tr>

<tr><td>
<pre><code>...<br>
</code></pre>
</td><td>
<pre><code>...<br>
</code></pre>
</td></tr>

<tr><td>
<pre><code>...<br>
</code></pre>
</td><td>
<pre><code>...<br>
</code></pre>
</td></tr>

<tr><td>
<pre><code>...<br>
</code></pre>
</td><td>
<pre><code>...<br>
</code></pre>
</td></tr>

<tr><td>
<pre><code>...<br>
</code></pre>
</td><td>
<pre><code>...<br>
</code></pre>
</td></tr>

<tr><td>
<pre><code>...<br>
</code></pre>
</td><td>
<pre><code>...<br>
</code></pre>
</td></tr>


</tbody>
</table>
