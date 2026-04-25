# Overview
The purpose of this page is to serve as a video review of Laye Tenumah's contribution to the AESD Final Project.

# Video Outline
[Video!](https://o365coloradoedu-my.sharepoint.com/:v:/g/personal/ewte4646_colorado_edu/IQD2Z00dNEFgSKO0tnwbY3ffAdlwSwWlbCKGCX1DmIJvYCQ?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=JcUKRv)

The video demonstrates:

* The machine vision project running on the Yocto base image which has been installed on a Raspberry Pi. 
* A view of the logs produced by the machine vision project. 
* A view of the images produced by the machine vision synchronome. 

## Challenges
The most difficult challenges I encountered when implementing this project were:

* In following the directions for creating a Yocto base image for the Raspberry Pi provided by the instructor, I encountered an issue of pulling the repositories needed for the build from different branches. This proved to be problematic and caused errors when building the image. To correct this, I needed to pull them all from the same branch ("kirkstone"). 
* Additionally, there were unit tests and python errors I encountered in the build process that led to errors which I overcame by updating the bitbake recipes for the respective submodules as detailed [here](https://github.com/lt47/machine-vision-synchronome/wiki/Troubleshooting-Yocto-Base-Image-for-RPi4)

After these initial challenges were overcome, the image build process was straightforward and I was able to get the machine vision project running on the machine in short order. 

## Lessons Learned
The most important topics I learned from this project were:

* How to build a Yocto base image for the Raspberry Pi. 
* How to troubleshoot issues with building a Yocto base image for a target machine. 