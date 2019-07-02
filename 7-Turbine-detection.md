# Quick start

## about the code

This script is used to detect turbines in images


>**Status:** <br>
><table>
><tr><td>Implemented features:</td><td>Getting images</td></tr>
><tr><td></td><td>Real-time slider for filters</td></tr>
><tr><td></td><td>Detect turbine based on lines (ie blades)</td></tr>
><tr><td></td><td>Find points on the turbine</td></tr>
><tr><td></td><td>PnP solver</td></tr>
><tr><td></td><td>Hard-coded camera parameters</td></tr>
><tr><td>Not jet implemented features:</td><td>Compiling with ROS</td></tr>
><tr><td></td><td>Reading the image over the ROS topic</td></tr>
><tr><td></td><td>Automatic tuning of the filters</td></tr>
><tr><td></td><td><br></td></tr>
><tr><td>Known bugs:</td><td>Segmentation fault when the PnPsolver ( detector::locate() ) is called with an incorrect calibration in the preceding steps </td></tr>
><tr><td></td><td>A-stable rotation matrix from the PnPSolver due to the geometric properties of the turbine</td></tr>
></table>


## installation

This is a step - by - step guide that enables you to build and run the turbine detection script

**prerequisite Ensure cmake installed**

1. Clone the github repository (html link)
2. Delete the /build directory
3. run the following to set-up the cmake project:

```bash
$ mkdir /build 
$ cd /build/
$ cmake ..  
$ make
```
4. Now a binairy file named main is created, now lets make it executable

```bash 
$ sudo chmod +X main
```

5. running the binary. Syntax: main source(path to image / video) (video source)
```bash
$ ./main video 0
or
$ ./main turbine.jpg
```

# code breakdown

## Definitions

The PnPSolver ( detector::locate() ) can be triggerd using a QTButton therefore a button variable and callback is required. 

The variable:

```c++
//Button responese data handler
typedef struct custom_data
{
    int state;
    pthread_mutex_t mtx;
} 


custom_data_t;
```

### The button callback:
This function is called when the button is pressed, the button can be viewed by pressing (CTRL + ?)

```c++
//Button callback handler
void callbackButton(int state, void* userdata)
{
     std::cout << "@my_button_cb" << std::endl;   

    // convert userdata to the right type
    custom_data_t* ptr = (custom_data_t*)userdata;
    if (!ptr)
    {
        std::cout << "@my_button_cb userdata is empty" << std::endl;
        return;
    }

    // lock mutex to protect data from being modified by the
    // main() thread
    pthread_mutex_lock(&ptr->mtx);

    ptr->state = state;

    // unlock mutex
    pthread_mutex_unlock(&ptr->mtx);
}
```
### the main programm
Moving to the main loop, we'll start of by creating a detector object and initializing the program

```c++
int main(int argc, char* argv[])
{
    //Init the Detector object
    Detector d;
    
    //Mat to store the frame(s)
    Mat frame;

    //Video source object
    VideoCapture cap;
    
    //Are we using video or an image?
    bool video;
```
### Fill image container
After this part either the camera or a image file is loaded depending on the given input on startup

```c++

    //When no arguments are given
    if( argc == 1)
    {
        cout << "Error in syntax \nUsage: main source(path to image / video) (video source) \n";
        printf("%s\r\n", CV_VERSION);
        printf("%u.%u.%u\r\n", CV_MAJOR_VERSION, CV_MINOR_VERSION, CV_SUBMINOR_VERSION);
        return 0;
    }
    
    //Store the argument in "Parm"
    string Parm = argv[1]; 
```
### Initilize the video.
Currently configured to use /dev/video1, can by changed by setting the deviceID variable to /dev/video **#**
```c++ 
    //When Parm == video; init video capture
    if(Parm == (char*)"video")
    {
        //Set the video selector
        video = true;
        cout <<"Using video capture" << endl;
        //--- INITIALIZE VIDEOCAPTURE
        

        // open the default camera using default API
        // cap.open(0);
        // OR advance usage: select any API backend
        
        int deviceID = 1;             // 0 = open default camera
        int apiID = cv::CAP_ANY;      // 0 = autodetect default API

        // open selected camera using selected API
        cap.open(deviceID + apiID);

        // check if we succeeded
        if (!cap.isOpened())  
        {
            cerr << "ERROR! Unable to open camera\n";
            return -1;
        }
    }

```
### initialize an image
The image path is given on execution of the program: ./main (path)
```c++
    else
    {
        //Debug feature, readback the image name
        cout << "Using image: " << Parm << "\n";
        
        //Set image selector
        video = false;

        // Read the file
        frame = imread(argv[1], CV_LOAD_IMAGE_COLOR);   

        // Check for invalid input
        if(! frame.data )                              
        {
            cout <<  "Could not open or find the image" << std::endl ;
            return -1;
        }
    }
```

Initialize the QTButton

```c++

    //--- GRAB AND WRITE LOOP
    cout << "Start grabbing" << endl
        << "Press any key to terminate" << endl;
    
    //Initialize button
    custom_data_t buttonstate = { 0 };
    createButton("Enable PNP solver",callbackButton,&buttonstate, CV_CHECKBOX,0);
    
    
```
### Enter the main vision loop
In the first section the frames are refreshed each iteration of the program
```c++

    // ======= Main Vision Loop =======
    for(;;)
    {
        //Video of image? 
        //Video will be loaded here. unless image is selected, then this statement will be ignored
        if(video) 
        {
            // wait for a new frame from camera and store it into 'frame'
            cap.read(frame);
            // check if we succeeded
            if (frame.empty()) 
            {
                cerr << "ERROR! blank frame grabbed\n";
                break;
            }
        }
        else
        {
            //read image
            frame = imread(argv[1], CV_LOAD_IMAGE_COLOR);
        }
```        
### Running the vision algorithms
`Detector::detect(cv::Mat image)` is used to extract the points of intrest on the turbine which are used by `Detector::locate(cv::Mat image, std::vector<cv::Point2d> image_points)` in order to calculate the rotation and translation vectors (these are stored as a public variable in the `Detector` class).      
```c++        

        //Run the detector (detect houghlinees)
        
        vector<Point2d> turbinePoints;
        turbinePoints = d.detect(frame);
        
        //lock the button variable
        pthread_mutex_lock(&buttonstate.mtx);

        //update the button var
        int state = buttonstate.state;

        //Run the intigrated PnP function when the button is pressed
        if(turbinePoints.size() == 5 && state)
        {
            
            d.locate(frame, turbinePoints);
        }
        
        //release button variable
        pthread_mutex_unlock(&buttonstate.mtx);
        

        
        ////Obsolete: keypoint finder
        //Run keypoint finder
        //d.detectKeys(video,frame);


        


        //-------Wait key -----------
        if (waitKey(5) >= 0)
        {
            return 0;
        }    
    }            

    
    // the camera will be deinitialized automatically in VideoCapture destructor
    
    return 0;
}
```