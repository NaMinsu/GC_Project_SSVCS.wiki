## Image Comparison
* Goal : To figure out the change in video scene 

* Function Description: 
> 1. Split input video to frames
> 2. Read criteria image
> 3. Calculate MSE and SSIM
> 4. Check threshold and collect high difference frame
> 5. Send these frames data to Object Detection Module 


## Object Detection 
* Goal : To find object's location for selective super resolution 

* Function Description: 
> 1. Read frame image
> 2. Detect objects using yolo
> 3. Visualize object boundary
> 4. Calculate object location coordinates

## Super Resolution 
* Goal : To improve video resolution on location of objects that is found 

* Function Description: 
> 1. Cut image to background and object
> 2. Improve resolution of object image
> 3. Combine background and improved image
> 4. Generate improved video 


## Object Tracking 
* Goal : To track the movement of selected object for video analysis 

* Function Description: 
> 1. Select video in storage
> 2. Select time to search an object
> 3. Select object to track
> 4. Visualize optical flow track line
