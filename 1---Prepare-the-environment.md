The first step is to prepare the C2 environment to smoothly run your samples through HoloFlow.

## 1.1- Install of update HoloFlow

Go to the directory where the holoflow folder is located. e.g.:

`cd /home/projects/ku-cbd/people/antalb`

Remove standing folder if exists

`rm -rf holoflow`

Clone the latest version from the github repository

`git clone -b nurher --single-branch https://github.com/anttonalberdi/holoflow.git`

## 1.2- Prepare the working directory and declare paths

### 1.2.1 - Create the working project directory

`mkdir /home/projects/ku-cbd/people/antalb/lara_rjf`

### 1.2.2 - Declare the project paths for HoloFlow and the project directory. 
We advise against installing holoflow inside the working directory.

````sh
workdir=/home/projects/ku-cbd/people/antalb/lara_rjf
holodir=/home/projects/ku-cbd/people/antalb/holoflow
````
From now on, any time you type `${workdir}` it will mean `/home/projects/ku-cbd/people/antalb/lara_rjf`
From now on, any time you type `${holodir}` it will mean `/home/projects/ku-cbd/people/antalb/holoflow`

### 1.2.3 - Create folders to organise files generated during the analysis

Go to the working directory
`cd ${workdir}`

You can store your input files in a folder inside the working directory, e.g. in a folder called `input`, or elsewhere. Bear in mind though that if you are using a different path, you will need to change all the downstream commands yourself.

`mkdir ${workdir}/input`

You can store your job files in a folder inside the working directory, e.g. in a folder called `jobs`, or elsewhere. Bear in mind though that if you are using a different path, you will need to change all the downstream commands yourself.

`mkdir ${workdir}/jobs`

You can store your reference genomes in a folder inside the working directory, e.g. in a folder called `genomes`, or elsewhere. Bear in mind though that if you are using a different path, you will need to change all the downstream commands yourself.

`mkdir ${workdir}/genomes`

You can store your raw data in a folder inside the working directory, e.g. in a folder called `rawdata`, or elsewhere. Bear in mind though that if you are using a different path, you will need to change all the downstream commands yourself.

`mkdir ${workdir}/rawdata`