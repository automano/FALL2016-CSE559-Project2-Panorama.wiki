# Project 2: Panorama Mosaic Stitching

## By Zhening Li 445612 at 2016-10-05

### 1. Preparation Work

The very first job is to compute focal length. I use Jean-Yves' Calibration Toolbox and follow those steps in its guidance.

I take 16 photos for the checkboard pattern from 16 different angles.

![image001](https://github.com/automano/FALL2016-CSE559-Project2-Panorama/blob/master/Artifact/images/image001.jpg)

Then extract the grid corner. I set (Wintx, Winty) to (5,5), and size dx is 30mm, also, dy is 30mm. One of 16 results is shown below.

![image002](https://github.com/automano/FALL2016-CSE559-Project2-Panorama/blob/master/Artifact/images/image002.jpg)
![image003](https://github.com/automano/FALL2016-CSE559-Project2-Panorama/blob/master/Artifact/images/image003.jpg)

Then call functions Calibration and Recomp.corners, I can get the more precise focal length. I use this f as focal length and do distortion correction with coefficients k1 and k2. 

![image004](https://github.com/automano/FALL2016-CSE559-Project2-Panorama/blob/master/Artifact/images/image004.jpg)
![image005](https://github.com/automano/FALL2016-CSE559-Project2-Panorama/blob/master/Artifact/images/image005.jpg)
![image006](https://github.com/automano/FALL2016-CSE559-Project2-Panorama/blob/master/Artifact/images/image006.jpg)

The result data after calibration are

`Focal Length: fc = [ 951.53505 1084.73918 ] uncertainty [ 14.62528 17.53058 ]`

`Principal point: cc = [ 376.22201 176.93848 ] ? [ 23.84237 34.71087 ]`

`Skew: alpha_c = [ 0.00000 ] ? [ 0.00000 ] => angle of pixel axes = 90.00000 uncertainty 0.00000 degrees`

`Distortion: kc = [ -0.26251 0.50053 -0.01008 0.00897 0.00000 ] uncertainty [ 0.14172 1.32070 0.00634 0.00706 0.00000 ]`

`Pixel error: err = [ 0.94628 0.67602 ]`

`Image size: 640*480`

### 2. Implementation Detail

(1) I use SIFT features because this algorithm is much more robust than other algorithms. But the features matcher I use is ratio feature matching I implemented in Project1.

(2) I implement WarpSpherical.cpp by using the principle from our lecture. Convert the given spherical image coordinate into the corresponding planar image coordinate using the coordinate transformation equation from the lecture notes 06-1-stitching Page25 (Spherical Warping). Apply radial distortion using the equation from the lecture notes 05-cameras-3 Page50 (Modeling Radial Distortion).

![stitching](https://github.com/automano/FALL2016-CSE559-Project2-Panorama/blob/master/Artifact/images/06-1-stitching.jpg)
![camera05-3](https://github.com/automano/FALL2016-CSE559-Project2-Panorama/blob/master/Artifact/images/05-cameras-3.jpg)

Extra Credit: This is the comparison between images with distortion and without distortion. The first photo is taken inside East Asian library. The second photo is Brookings Hall. We can tell WarpSpherical.cpp works pretty well.

![Alibwithoutdistortion](https://github.com/automano/FALL2016-CSE559-Project2-Panorama/blob/master/Artifact/images/EAlibwithoutdistortion.png)

Before radial distortion correction

![EAlibwithdistortion](https://github.com/automano/FALL2016-CSE559-Project2-Panorama/blob/master/Artifact/images/EAlibwithdistortion.png)

After radial distortion correction

![Brookingswithoutdistortion](https://github.com/automano/FALL2016-CSE559-Project2-Panorama/blob/master/Artifact/images/Brookingswithoutdistortion.png)

Before radial distortion correction

![Brookingswithdistortion](https://github.com/automano/FALL2016-CSE559-Project2-Panorama/blob/master/Artifact/images/Brookingswithdistortion.png)

After radial distortion correction

(3) Then I implement FeatureAlign.cpp to compute the alignment of two images. AlignPair takes two feature sets, f1 and f2, the list of feature matches obtained from the SIFT features, a motion model, and estimates and inter-image transform matrix M. For this project, the motion model is only translation which just has two degrees of freedom. AlignPair uses RANSAC (RAndom SAmpling Consensus) to pull out a minimal set of feature matches, estimates the corresponding motion and then invokes countInliers to count how many of the feature matches agree with the current motion estimate. After repeated trials, the motion estimate with the largest number of inliers is used to compute a least squares estimate for the motion, which is then returned in the motion estimate M. CountInliers computes the number of matches that have a distance below RANSACthresh is computed. It also returns a list of inlier match ids. LeastSquaresFit computes a least squares estimate for the translation using all of the matches previously estimated as inliers. It returns the resulting translation estimate in the last column of M. 

Below is the comparison of my pairlist of Yosemite images set with the project2's example pairlist. The translations in X direction and Y direction are very similar. So, FeatureAlign.cpp can successfully compute the alignment of two images.

![mypairlist](https://github.com/automano/FALL2016-CSE559-Project2-Panorama/blob/master/Artifact/images/mypairlist.jpg)

My pairlist

![pairlist4](https://github.com/automano/FALL2016-CSE559-Project2-Panorama/blob/master/Artifact/images/pairlist4.jpg)

Eaxmple pairlist

(4) To Stitch and crop the resulting aligned images. Firstly, I compute the final stitched image size and absolute displacements in the panorama. Then, I resample each image to its final location and blend it with its neighbors. My algorithm will only blend in the seam of each image pair and keep other parts remain. It means I only use Alpha Blending. My panoramas are a little bit blur and still have ghost. Maybe, in the future, I will try some advanced blending schemes, like pyramid blending or Laplace blending. 
The results will demonstrate in the last part of this report, including example test-sets and my own images.

### 3. Panorama

(1) Yosemite

![yosemiteExample](https://github.com/automano/FALL2016-CSE559-Project2-Panorama/blob/master/Artifact/images/yosemiteExample.jpg)

Yosemite panorama in test-sets

![yosemitePanorama](https://github.com/automano/FALL2016-CSE559-Project2-Panorama/blob/master/Artifact/images/yosemitePanorama.jpg)

Yosemite panorama using my algorithm

(2) Compus

![campusExample](https://github.com/automano/FALL2016-CSE559-Project2-Panorama/blob/master/Artifact/images/campusExample.jpg)

Campus panorama in test-sets

![campusPanorama](https://github.com/automano/FALL2016-CSE559-Project2-Panorama/blob/master/Artifact/images/campusPanorama.jpg)

Campus panorama using my algorithm

(3) East Asian Library (indoor view)

![EAlibPanorama](https://github.com/automano/FALL2016-CSE559-Project2-Panorama/blob/master/Artifact/images/EAlibPanorama.jpg)

(4) Brookings Hall (outdoor view)

![BrookingsPanorama](https://github.com/automano/FALL2016-CSE559-Project2-Panorama/blob/master/Artifact/images/BrookingsPanorama.jpg)


