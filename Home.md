This project was done in my first year of university. My friend and I wrote a C version of Super Mario in TC 2.0.  The reason of doing this project is simple. There was a course named Comprehensive Practice on Programming in my university and I took it. The main task, and also the only task, of this course was to build an application based on C and TC 2.0. No other SDK is allowed. So after learning basics of C in our first half year of university, my friend, Liang Guo, and I decided to do something worth struggling. The idea was very simple: we need to do something big. A game is big enough, and Super Mario is more likely to be done than other games. Expectedly, we encountered many problems from the beginning to the end. I'll list them here and also show you our solutions.

* How to make Mario walk on the ground without moving into obstacles?

This problem is the most hard one for two freshmen who had never done any real projects. At first, we thought that since the background of the game could be pure blue. So we could make Mario detect colors of the pixels around to detect whether there is any obstacle. Nevertheless, we failed soon. The action of Mario was so weird that we couldn't find a sole clue why it's moving into the ground. The method we used made it hard for us to find out the reason and we gave it up later. After we searched a lot, read a lot, and thought a lot, we came up with a way that was applicable. We stored the map information in an flat file with 0 indicating background, different lower case characters indicating obstacles, monsters, etc, and different upper case characters indicating other background images like clouds, grasses, etc. Every character represents a 16 pixel * 16 pixel block. Since the map has a fixed height and a very big width, so that Mario could move horizontally, we store both the current horizontal and vertical position of Mario, display corresponding images, and scan the obstacles according to the flat file. 

* How to change the the display mode of command line into video mode?

It seems very straightforward for some one who was satisfied by the 320*200 resolution provided by mode 13h. However, there still remains a question since we need 320*240 resolution so that the height could be dividable by 16. You could say that we could also use 16*20 block size here, but we found that the Mario and other elements are best displayed with square block size. We found something on the Internet that describes the video mode of Mode-X. However, we tried quite a few times and failed. 

* How to play sound?

Interrupt! Software interrupt instructions function similarly to subroutine calls and are used for a variety of purposes, such as to request services from low level system software such as device drivers. For example, computers often use software interrupt instructions to communicate with the disk controller to request data be read or written to the disk. we used software interrupt instructions to send instructions to sound driver. The whole sound file was read into memory at first, and then the interrupt function reads the sound sequence and plays it at a certain rate. We actually found a piece of code on a book which could play a very small piece of sound. However, it's very hard to adapt it to play bigger sound files. We tried a lot of times and managed to do it. (Later, the TA posted our code on the forum of our university for other students' reference without our permission and also without any declaration that the piece of code are from my team. We felt disappointed about it.) Another tricky part was how to read sound file because we knew nothing about the structure of any sound file format. We looked into wav file and used some sound editing tool to generate wav file in certain formats from mp3 file. 

* How to display bmp image?

We wanted our program to display a sequence of images at the beginning of the game. However, the images are displayed with incorrect colors. We couldn't figure out why. So we consulted our teacher and found that the bmp file has color pallete in its header. The color palletes of the image files we had mismatched. So we edited the image files with photoshop and made them have the same color pallete. 

* Large memory usage and 640KB limit.

Some document say that the memory limit of TC is 64 KB. However, we found that the actual memory limit in our practice is 640KB. But 640KB is still too small even to place a single sound file into it. That's why we used EMS here. We used DOSBox to emulate DOS environment so that EMS is available. We also encountered a bug, and struggled to fix it. 

* Why it doesn't run?

One of the possible reasons may be that you compiled your codes with wrong compiler mode in TC. Change it to large or huge, instead of small. 