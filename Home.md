Welcome to the fagales_comparative_genomics wiki!

###Data

#####chestnut-v1.1  
Downloaded v1.1 scaffolds and annotation from hardwoodgenomics.org

#####oak  
Downloaded scaffolds from EMBL

Aside: to download fasta data for oak scaffolds from EMBL ENA:
````
wget "http://www.ebi.ac.uk/ena/data/view/LN776247-LN794156&display=fasta&download=txt"
````

#####peach  
Downloaded scaffolds (v2.0, 298) and annotation (v2.1, 298) from phytozome

#####walnut
Downloaded scaffolds and annotation from TreeGenes



###Running Symap 
Symap was previously installed on the staton server. It can be run by navigating the software install directory 
`/lustre/projects/staton/software/symap-4.2/` and running the executable
````
symap
````

(I could not get it to run by specifying full path from a different location; when I tried it couldn't find needed java library files).

I set up new projects under the heading "Draft Genome" for oak, chestnut and walnut. I also loaded a new peach genome with the version 298 explicitly stated in the name. I ran each draft genome against the peach with 10 CPUs and default settings.

SynMap
=====

[SynMap is provided as a tool by COGE](https://www.genomevolution.org/CoGe/SynMap.pl)

##### Load Genomes
None of our genomes are available, including peach v2.0, so we need to add them. [Instructions are provided by COGEpedia.](https://genomevolution.org/wiki/index.php/How_to_load_genomes_into_CoGe)

Chestnut v2.1 = Genome ID 28982
Peach v2.1 = Genome ID 28983

##### Run SynMap
Parameters:
* Select peach as the first organism, use CDS
* Select draft genome as second organism (walnut, oak, chestnut), use genomic
* Merge Syntenic Blocks = Quota Align
* Algorithm = Quota Align
* Maximum distance between two matches (higher numbers increase sensitivity) - Default is 20, we will use 50
* Minimum number of aligned pairs (higher numbers increase stringency) - Default is 5, we will use 3 

##### Analysis of SynMap results
###### DAGChainer output
Number of syntenic blocks identified may be counted with grep
````
grep -c '^#' DAGChainer_Output
````
Synmap produces a lot of files, and for the syntenic regions, I am focusing on the output file linked as "Merged DAGChainer output"