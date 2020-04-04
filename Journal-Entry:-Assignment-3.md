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

Following the Protcol I don't quite understand some of the things.  I've gathered that params$whatever is a way to say fill in with whatever should be here.  I would appreciate exampled as I don't quite understand.  What is supposed to be in run_gsea? I don't have the faintest idea.  what are the protocol files? this is the protocol did it have files?  It appears this is assuming that I've got some things that I don't have.  I also don't have a clue what the expression_file or classes_file are supposed to be. 

The plan for now is to move on and see what happens.

Downloading the latest pathway definition file went well. 

Trying to run it copying the command from the protocol did not work. The code I have is as follows:
`command <- paste("", gsea_jar, "GSEAPreRanked -gmx", dest_gmt_file, "-rnk", file.path(working_dir, rnk_file), "-collapse false -nperm 1000 -scoring_scheme weighted -rpt_label ", analysis_name, "-plot_top_x 20 -rnd_seed 54321 -set_max 200 -set_min 15 -zip_report false -out" ,working_dir, "> C:/Users/Emily/Desktop/Desktop/Y5S2/BCB420/Assignment3BCB420/data/gsea_output.txt", sep = " ")
system2(command)`
This ran suspiciously quickly (instantaneously) and produced no output.  So I copied the command to run in cmd manually.  Make sure the command works then I can make sure running the command through R works.  checking the output file gave me this command to run:
`start java -showversion --module-path=C:\Users\Emily\GSEA_4~1.2\\modules -Xmx4g -Djava.awt.headless=true @C:\Users\Emily\GSEA_4~1.2\\gsea.args --patch-module=jide.common=C:\Users\Emily\GSEA_4~1.2\\lib\jide-components-3.7.4.jar;C:\Users\Emily\GSEA_4~1.2\\lib\jide-dock-3.7.4.jar;C:\Users\Emily\GSEA_4~1.2\\lib\jide-grids-3.7.4.jar --module=org.gsea_msigdb.gsea/xapps.gsea.CLI  GSEAPreRanked -gmx C:/Users/Emily/Desktop/Desktop/Y5S2/BCB420/Assignment3BCB420/data/Supplementary_Table3_Human_GOBP_AllPathways_no_GO_iea_April_01_2020_symbol.gmt -rnk C:/Users/Emily/Desktop/Desktop/Y5S2/BCB420/Assignment3BCB420/data/ranked_gene_list.rnk -collapse false -nperm 1000 -scoring_scheme weighted -rpt_label  Assignment 3 -plot_top_x 20 -rnd_seed 54321 -set_max 200 -set_min 15 -zip_report false -out C:/Users/Emily/Desktop/Desktop/Y5S2/BCB420/Assignment3BCB420/data`
removing the start gets me the information I need.  It doesn't like my rank file.  
I'm getting 
`expected 2 fields but got: 1 line>symbol rank<`

I'm going to checkout the format of the example rank file from the homework and compare.  it seems mine is not tab deliminated as the one provided is. 

Changing the write to file line to:
`write.table(x=ranked_list, file=file.path("data", "ranked_gene_list.rnk"), sep = "\t", row.names = FALSE, col.names = TRUE, quote = FALSE)`
fixed the problem.  I'm removing the lines for tidyverse.

I was able to get it running through command line
it seems to be going fine.  I'm going to kill it and get it running through R after deleting the files produced.
Still doesn't run through R.  It's also worth noting that adding java to the path was not permenant.  I know how to do that in linux. Not in windows off the top of my head.  If java isn't being found that might be why it's not running.  

I ran 
`SETX /M PATH "%PATH%;C:\Program Files\Java\jdk-11.0.6\bin"` in a cmd with admin privileges.

I had switched it to system2 as the comment in the discussion had said without looking up the documentation for system2.  Switching it back to system it runs.  I will leave it to run for a bit.  I may switch it to system2 if I have time.

Looking at it I'm not sure it's running.  The folder which appears normally when I run the command straight in the command line had not appeared.  But the output file has.  That output file appears when I run and it gave the error.  However, the command is still running in R.  I'm not sure if I should leave it or if I should wait and see if it finishes.  I'm not getting any feedback regarding it. My computer made the "I need your permission to do something" sound but I can't find anywhere were it requires my permission to continue.  Looking at the Task Manager nothing seems to be doing enough work so it seems to not be running. 

So, I know the command is correct.  But system(command) is not successfully running the command.  Why not? Let's try system2.

Once I get system2 done correctly.  I get the same "I want permissions noise".  Next best guess is run RStudio with admin privileges. 
With admin privileges, I don't get the noise.
`system2(gsea_jar, args = c("GSEAPreRanked", "-gmx", dest_gmt_file, "-rnk", file.path(working_dir, rnk_file), "-collapse", "false", "-nperm", "1000", "-scoring_scheme", "weighted", "-rpt_label", analysis_name, "-plot_top_x", "20", "-rnd_seet", "54321", "-set_max", "200", "-set_min", "15", "-zip_report", "false", "-out", working_dir), stdout = "C:/Users/Emily/Desktop/Desktop/Y5S2/BCB420/Assignment3BCB420/data/gsea_output.txt", stderr = "")`
does not work.  I don't know why not, it doesn't give me an error or warning. However `system(command)` does work.

I tried to get cytoscape running through R code. I could get a connection without an issue, but the command wouldn't run.  It wouldn't give me an error.  It just wouldn't do anything.  I decided to just do it by hand in cytoscape.

I was able to produce enrichment plots by hand.  The lectures posted online (I won't include a link as I suspect I soon won't have access to them anymore) specifically lecture11_discussion was helpful.  

Conclusion: My greatest weakness here is my inability to interpret results.

[notebook](https://github.com/bcb420-2020/student_ayalaemmylou/blob/master/A3_EmilyAyala.html)


