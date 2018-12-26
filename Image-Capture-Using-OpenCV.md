The example shows the procedure to capture an image using OpenCV.

      #include <opencv2\opencv.hpp>  
      using namespace cv;
      int main()
        {
	     // Read image from camera 0
	     VideoCapture capture(0);

	     // Cyclically disply image
	     while (1)
	     {
		      Mat frame;  // Define Mat variable to store one frame of the image
		      capture >> frame;  // Capture one frame from the camera
		      imshow("Dispaly captured image", frame);  // Dispaly the captured iamge
		      waitKey(30);  // Delay for 30ms
	      }
	      return 0;
        }

The Ligitech camera used is shown as Fig.1.

![LogiTech webcam](https://github.com/TKU-ME-Lab/Robot_Vision_Basic/blob/master/Figues/logitech-hd-webcam-c310.png)

![Order Lunch](https://github.com/TKU-ME-Lab/Robot_Vision_Basic/blob/Chapter-0/Figues/2018-12-23_14.26.49.jpg)
      