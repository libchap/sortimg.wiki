# Purpose / target of project

Photographing a lot, tons of photos are resulting taking much space on HDDs / backup media. The photos are in high resolution (although their real quality is often low) and poorly compressed by camera's processor.

Purpose of this project is to decrease resolution of the photos and re-render them by CPU.

Each photo must be individually assessed and considered the target resolution, minimizing its size while keeping the quality high enough according to what is on the photo.

The program must be as easy and fast to operate as possible. Consequently, operating by keyboard is preferred, minimizing the number of hits needed overall to process high number of photos.

The program must be also fast, user shall not wait for it to do stuff, no distracting toolbars displayed.

# What the program does and how

_TODO_

# User manual

For downloading the program, read the Github help. For building it, read the README file. Following is how to use the program.

## Basic usage

Launching the program the user is welcomed by a help screen, briefly listing available commands. By pressing any key (other than Shift+S, see later), the current directory (from which the program is run) is scanned for JPEG files, and the first photo is displayed (if there is any in the current directory). With Shift+S, the user can specify any other working directory <small>(this can be done anytime, but if any unconfirmed changes are made in a previous working directory, they are not saved)</small>.

In the directory, the user can navigate with arrows and watch the statusbar (the bottom edge of the program window) for brief info. The photos are automatically rotated according to EXIF rotation tag. The user can appoint some changes (as described below) to the photos viewed, but the source directory remains unchanged until he confirms all the changes with Shift+R.

* Keys A..F (without Shift): resample image to new (usually lower) size. A=800px, B=1024px, C=1200px, D=1600px, E=1800px, F=1900px. The size is applied to the maximum dimension, the ratio is preserved (e.g. 3000x4000px portrait will be shrinked to 768x1024px with "B" key).
* Keys O, P: rotate left or right, respectively.
* Keys "," (dash), "." (dot): adjust brightness.
* Delete key: delete file <small>(also waits for Shift+R !)</small>
* Keys K, L, M, W: please don't touch.

The program can be closed any time with Escape or "Q" keys. Please consider applying the changes with Shift+R before closing the program. A short freeze after Shift+R is usual, caused by waiting for the resize jobs to finish.

## Cropping image

While viewing a photo, the user can crop it a very limited way. The target dimensions are determined by the viewport rectangle ratio (4:3 by default). The user shall zoom with mouse wheel: forwards for zoom-in, backwards for zoom-out. The zoom position is determined by the mouse pointer position (e.g. like AutoCAD). With the "X" key, the user specifies to crop the image to the currently visible rectangle.

Cropping can be combined (and it's recommended) with resizing, but if the user crops too little area (e.g. 320x240px from a large image), it will be stretched as a result. In other words, the target dimensions are applied to the cropped rectangle, not the original image.

## Speed and CPU usage

The program takes many CPU cores (if present) to be fast. For quick directory traversal, the photos are pre-loaded and pre-resized in the background (causing little lags after entering a directory). The selected changes (mostly resampling) are queued in the background, saving the intermediate results in temporary directory. For viewing the photos to the user, the Qt "slow" resampling algorithm is used. For the actual photo resampling, a non-optimized (unfortunately!) Lanczos algorithm is used.

_TODO_

