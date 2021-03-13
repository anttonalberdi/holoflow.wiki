Once reference genomes have been prepared with [preparegenomes](https://github.com/anttonalberdi/holoflow/wiki/2-Prepare-genomes-workflow), you need to begin the data processing with an initial preprocessing step that will:
1. Remove adapter remains
2. Filter out low-quality reads
3. Remove exact duplicate sequences
4. Map the reads to the reference genome(s)
5. Split reads between genomic and metagenomic fraction. 

### 3.1- Prepare PPR input file (input/PPR.txt)


### 3.2- Prepare PPR config file (input/PPR.yaml)


### 3.3- Prepare PPR job file (jobs/PPR.sh)


### 3.4- Launch PPR job