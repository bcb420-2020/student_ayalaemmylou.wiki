March 8th:

I downloaded the mesenchymal vs immuno rank file from [here](https://github.com/bcb420-2020/Student_Wiki/wiki#Homework_assignment__Due_March_102020).  This is done by clicking Raw, right-click Save As.

Looking up how to do a GSEA analysis I am brought to [this guide](https://www.gsea-msigdb.org/gsea/doc/GSEAUserGuideFrame.html)

I had to enter my email to register in order to be able to download it.

Downloaded GSEA v4.0.3 for Windows from [here](https://www.gsea-msigdb.org/gsea/downloads.jsp) and installed.  Upon investigating further it appears that this is a program to generate a pre-ranked gene list.  Which is what I'm starting with.  

Starting back at the top I followed [this user guide](https://www.genepattern.org/user-guide) and the GenePattern public server. Searching for the GSEAPreranked module.   It was run with number of permutations set at 1000.

After leaving it to run I came back to this error "A 'chip.platform.file' must be provided for collapse/remap".  I reran it selecting "No collapse"

March 9th

The results are [here](https://github.com/bcb420-2020/student_ayalaemmylou/blob/master/212021/ANGIOGENESIS%25GOBP%25GO_0001525.html) and looked at the [user guide](https://www.gsea-msigdb.org/gsea/doc/GSEAUserGuideTEXT.htm#_Interpreting_GSEA_Results) to try to interpret the results.

Going back to the assignment and lecture notes I realized I could run a different setting on the GSEA program I downloaded.  Following the examples from lecture I was able to run it.  It was still running the next day March 10th when I was in lecture.  It ran for a week before I had to shut it down in order to do another assignment.  In lecture it was mentioned that it should take 10 minutes.

Upon moving home during the COVID-19 pandemic I was able to acquire another computer in order to run things while I worked on my own.  It finished in 667 seconds.  I tried to run the exact same parameters on my own, it ran for a few hours before I shut it down.  I may try uninstalling and reinstalling it after school is over as well as re-downloading the files.  My computer isn't new, but it's not that old. 

The results are too big to upload to my github.

I used the information found [here](https://www.gsea-msigdb.org/gsea/doc/GSEAUserGuideFrame.html?_GSEAPreranked_Page) to help interpret and understand them 

The questions:

1. Explain the reasons for using each of the above parameters.
maximum geneset size of 200 - this is selected so as not to have any sets above 200
minimum geneset size of 15 - this is selected so as not to have any sets below 15
gene set permutation - this is not an option given when using the GSEA program.  It must be geneset.

2. What is the top gene set returned for the Mesenchymal sub type? what is the top gene set returned for the immunoreactive subtype? for each of the genesets answer the below questions:

There's so many files in the report.  I can't seem to find a way to open them using GSEA.  I don't have the faintest idea how to interpret or even find these results.  I can't find anything on line that let's me know which file to look at. After looking at the files I've found these two called gsea_report_for_na_neg_1585713447832 and gsea_report_for_na_pos_1585713447832.  


The top result in the negative file is: HALLMARK_INTERFERON_ALPHA_RESPONSE%MSIGDB_C2%HALLMARK_INTERFERON_ALPHA_RESPONSE
The pvalue is 0, NES is -2.95, ES is -0.96
leading edge tags at 70%
Top gene is PROCR

The top result of the positive file is:  HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION%MSIGDB_C2%HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION
The pvalue is 0, NES is 2.63, ES is 0.86
leading edge tags at 57%
Top gene is FBN1







