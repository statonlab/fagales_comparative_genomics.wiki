Welcome to the fagales_comparative_genomics wiki!

###Data

#####chestnut-v1.1  
Downloaded v1.1 scaffolds and annotation from hardwoodgenomics.org

#####oak  
Downloaded scaffolds from EMBL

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