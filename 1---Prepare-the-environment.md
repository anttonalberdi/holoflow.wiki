The first step is to prepare the C2 environment to smoothly run your data through HoloFlow.

In C2, you need to work in your project-user directory, rather than in your home directory. The path to your user directory is:
**/home/projects/[group-name]/people/[user-name]**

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

Go to the working directory.

`cd ${workdir}`

We suggest creating the following directories:
- `input` for storing input and config files.
- `jobs` to store job launching shell files.
- `genomes` for storing reference genomes.
- `rawdata` to store raw data files. 

However, the information stored in these folder can be also stored elsewhere. Bear in mind though that if you are using a different path, you will need to change all the downstream commands yourself.

````
mkdir ${workdir}/input
mkdir ${workdir}/jobs
mkdir ${workdir}/genomes
mkdir ${workdir}/rawdata
````

Now you are ready to start HoloFlowing!