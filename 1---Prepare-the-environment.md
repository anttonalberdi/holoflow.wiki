The first step is to prepare the C2 environment to smoothly run your samples through HoloFlow.

## Install of update HoloFlow

Go to the directory where the holoflow folder is located. e.g.:

`cd /home/projects/ku-cbd/people/antalb`

Remove standing folder if exists

`rm -rf holoflow`

Clone the latest version from the github repository

`git clone -b nurher --single-branch https://github.com/anttonalberdi/holoflow.git`

## Prepare the working directory and declare paths
The next step is to create a working directory

Create the working project directory

`mkdir /home/projects/ku-cbd/people/antalb/lara_rjf`

Declare the project paths for HoloFlow and the project directory. We advise against installing holoflow inside the working directory.

````sh
workdir=/home/projects/ku-cbd/people/antalb/lara_rjf
holodir=/home/projects/ku-cbd/people/antalb/holoflow
````
From now on, any time you type `${workdir}` it will mean `/home/projects/ku-cbd/people/antalb/lara_rjf`
From now on, any time you type `${holodir}` it will mean `/home/projects/ku-cbd/people/antalb/holoflow`
