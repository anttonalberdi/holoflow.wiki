The first step is to prepare the reference genomes for pre-processing of the data using the HoloFlow preparegenomes (PRG) workflow. This workflow merges and indexes the reference genomes to be used in HoloFlow. In this examples we will combine the human and chicken genomes for splitting the raw reads between human, chicken and the metagenomic fraction.

## 2.1- Download reference genomes

You can find reference genomes in https://www.ncbi.nlm.nih.gov/genome

Before downloading any genome go to the genomes directory

`cd ${workdir}/genomes`

Use wget to retrieve genome sequences and store them in the genomes directory.

````
# Chicken genome
wget https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/000/002/315/GCF_000002315.6_GRCg6a/GCF_000002315.6_GRCg6a_genomic.fna.gz
# Human genome
wget https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/000/001/405/GCF_000001405.39_GRCh38.p13/GCF_000001405.39_GRCh38.p13_genomic.fna.gz
````

## 2.2- Prepare PRG input file (input/PRG.txt)

The PRG input file defines the names of the reference genomes, their location and their destination file in three different columns separated by spaces. One single PRG job can create multiple sets of reference genomes. Not that columns must be space-separated.

- **Column 1**: name of the genome (this can be customised but should be different for each genome). This is the information that will be then used by the genomic workflow to split the reads mapped to different genomes.
- **Column 2**: absolute path to the genome file.
- **Column 3**: final destination file name of combined genomes. It is possible to create two sets of reference genomes at the same time by using different names in column 3.

The document can be created and edited with the text editor nano.

`nano ${workdir}/input/PRG.txt`

Prepare the contents in a simple text editor (Atom, Brackets, Textedit...) and paste it in the console. e.g.:
````
GRCg6a /home/projects/ku-cbd/people/antalb/lara_rjf/genomes/GCF_000002315.6_GRCg6a_genomic.fna.gz GgalHsap
GRCh38 /home/projects/ku-cbd/people/antalb/lara_rjf/genomes/GCF_000001405.39_GRCh38.p13_genomic.fna.gz GgalHsap
````
Type "Ctrl+X", then "Y" and finally "enter" to save the file.

Check the input file has been properly saved and review its contents.

`cat ${workdir}/input/PRG.txt`

## 2.3- Prepare PRG job file (jobs/PRG.txt)

The document can be created and edited again with the text editor nano.

`nano ${workdir}/jobs/PRG.sh`

Prepare the contents in a simple text editor (Atom, Brackets, Textedit...) and paste it in the console.

`python ${holodir}/preparegenomes.py -f ${workdir}/input/PRG.txt -d ${workdir} -t 40`

#Check the job file has been properly saved and review its contents

`cat ${workdir}/jobs/PRG.sh`