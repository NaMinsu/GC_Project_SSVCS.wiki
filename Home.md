## Motivation 
CCTV is used as evidence at various crime scenes.<br>However, there are also loopholes in such CCTV systems.<br>
Since the higher the pixel of the video, the more storage space is required, only images within a specified period are currently stored, and other images are deleted or low-pixel cctv is used. This problem causes a problem that even if an image is required later, it cannot be found, or even if there is an image, it is impossible to distinguish it due to a problem of image quality.<br>
In addition, the current CCTV is directly explored by investigators. There is a problem that the quality of the search is poor due to the excessive number of cameras per person. 

So we came up with a cctv system that can be auto-detected and can find a point of agreement between the pixel of the video and the efficiency of the storage space.
<br>
## Overview

It is a project using Open cv, yolo, and image resolution.
The main purpose of this project is to effectively store and read cctv images.

The user inputs a CCTV image. <br>
Through image comparison and object detecting, only the necessary parts are solidified.<br>
It is also possible to detect necessary objects through object tracking.
<br>

## System flow
<br>
<img width="800" alt="스크린샷 2022-04-03 오전 9 33 55" src="https://user-images.githubusercontent.com/38221941/161406179-1d0369ee-3b9e-4f2c-89e2-6cf003f4cd51.png">
<br>

## Opensource Libraries
* Open CV
* YOLO v3
* EDSR 
* SRGAN
<br>


## Demo Videos 
https://www.youtube.com/watch?v=GY4ud5umE74
<br>

## Members 
|Name|<a href="https://github.com/NaMinsu">나민수<a>|<a href="https://github.com/juneseokBang">방준석</a>|<a href="https://github.com/subinga18">김수빈</a>|<a href="https://github.com/">이찬하</a>|
|:--|:--:|:--:|:--:|:--:|
|**Role**|Object Tracking<br>System Integration<br>Presentation|Object Detection<br>Super Resolution<br>System Integration|Data Collecting<br>Image Comparison<br>Evaluation & Analysis|Super Resolution<br>Evaluation & Analysis|
