Doing Assignment 3:

I would like to start by reviewing what was done for assignment 2 so I can be clear on what I'm starting with.  According to the assignment 3 hand out I should have a ranked set from assignment #2.

So the first step is to find the pre-ranked gene set. Looking at assignment 2 I have a table with the gene name and a ranked column.

So the first step is to do a Non-Thresholded Gene Set Enrichment Analysis.  I need to figure out how to do that through R and what format my data must be in.  [this link](https://baderlab.github.io/Cytoscape_workflows/EnrichmentMapPipeline/Protocol2_createEM.html#112_software_requirements:) was posted by Prof. Isserlin in the discussion.  She said it's best to use it with the docker image.  I was not able to get docker working on my Windows machine so doing that is not an option for me.  I'm considering building a PC after school ends if I graduate.  One that won't crash when i run things. I might like to have a linux system so that this won't be a problem should I want to try this or something simillar in the future.  So I need to run things from R without a docker image.  

I'll have to check the GSEA documentation for the input format. [This link](http://software.broadinstitute.org/cancer/software/gsea/wiki/index.php/Data_formats#RNK:_Ranked_list_file_format_.28.2A.rnk.29) shows the file format I'm looking for a *.rnk file I have all the data I just need to write it into the file.

I'm going to copy code from Assignment 2 over to assignment 3 in order to get all the data.  I then need to put that data into a file with the Gene symbols and rank. 

I'm trying to create a new dataframe to hold just the gene symbol and the rank by doing `ranked_list$rank <- otherdataframethathasrank$rank`. It's telling me "Error: object 'ranked_list' not found" .  The way I found around that was to do `ranked_list <- data.frame(symbol=otherdataframethathasrank$symbol, rank=otherdataframethathasrank$rank)`

Using [tidyverse](https://www.tidyverse.org/) the data was written to data/ranked_gene_list.rnk 

Now I have a ranked gene list, next step conduce a non-thresholded gene set enrichment analysis.

I downloaded GSEA 4.0.2 and put it in Users/Emily/GSEA-4.0.2

I'm not trying to download java version 11 as I seem not to have it in the path and want to make sure I've got the correct version.  Had to make an oracle account.  I used my personal gmail address.

It was still not added to the PATH (I had hoped it would get added by installation) so it was added manually.  
`set PATH=%PATH%;C:\Program Files\Java\jdk-11.0.6\bin`
so that
`java -version` run in command line returns 
`java version "11.0.6" 2020-1-14 LTS`



