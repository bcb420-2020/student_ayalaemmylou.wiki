# Downloading and Installing Docker
## Objective
Download and install Docker on my personal computer so that I may have the option to use it throughout the semester.
## Progress
The Docker terminal is already on my laptop.  I chose to download and install the package anyways to be sure I have the correct version for this course.  I get an error "Docker Desktop requires Windows 10 Pro or Enterprise version 15063 to run.".  I recall this error from the previous time I tried to use Docker.  The solution I came up with then was to try to use docker toolbox.  This is how I have the Docker Quickstart Terminal but not the desktop app.

To create the image I copied the dockerfile provided into a directory for BCB420 and tried to build the docker image from the terminal using

docker build PATH_TO_FILE

docker could not find the file.  I used an admin terminal to move the file to the docker toolbox folder and renamed it Dockerfile.

This still did not work.  I was not able to get docker working for the previous course and I'm not able to get it working now.  