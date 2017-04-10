### Setting Up Two Cameras:
The default port for a camera server is 0 when it is created like this:
 
       cam = CameraServer::GetInstance()->StartAutomaticCapture();
You can overload that value by doing the following: 

       cam = CameraServer::GetInstance()->StartAutomaticCapture(1);
This allows you to have up to two cameras. In SmartDashboard, add two CameraServer Stream Viewer widgets. 

### Toggling Between Two Cameras:
To choose which stream is displayed, create a VideoSink; this will display a chosen stream on CameraServer 0 (keep this in mind when setting up SmartDashboard and determining which camera to assign to which port).

In RobotInit: 

       cv::VideoSink server = CameraServer::GetInstance->GetServer();

In TeleopPeriodic: 

       if (isCam0) {
           server.SetSource(cam0);
       } else {
           server.SetSource(cam1);
       }

However, cscore is very aggressive about disconnecting from cameras not in use. So when you switch from one camera to another, there is a delay as it reconnects to the camera. To avoid this, you can hold the connection open with two CvSinks.

In RobotInit:

       cv::CvSink cam0Sink;
       cv::CvSink cam1Sink;
       
       cam0Sink.SetSource(cam0);
       cam0Sink.SetEnabled(true);

       cam1Sink.SetSource(cam1);
       cam1Sink.SetEnabled(true);

The drawback for doing it this way is that both streams are open at all times. This means that there may be a small but constant lag. To minimize this, set the resolution of the feeds as low as you can. (`cam.SetResolution(x, y);`) In 2017, for FIRST Steamworks, we used a 160 by 120 resolution with two cameras with no lag issues. In this repository, we used a command mapped to a button to toggle which camera to display.