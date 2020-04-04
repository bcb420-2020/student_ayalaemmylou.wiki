I'm hoping to record my thoughts and pull important notes from the GSEA paper in the hopes that it'll help me understand how to find and interpret my results.

I'm not in the habit or making notes on papers, I arguably should do it more.  Summarize the results, summarize my thoughts, summarize the import parts.

This is the paper Subramanian, A., Tamayo, P., Mootha, V. K., Mukherjee, S., Ebert, B. L., Gillette, M. A., Paulovich, A., Pomeroy, S. L., Golub, T. R., Lander, E. S., & Mesirov, J. P. (2005). Gene set enrichment analysis: a knowledge-based approach for interpreting genome-wide expression profiles. Proceedings of the National Academy of Sciences of the United States of America, 102(43), 15545–15550. https://doi.org/10.1073/pnas.0506580102  linked [here](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC1239896/)

Copying directly from the paper: "There are three key elements of the GSEA method Step 1: Calculation of an Enrichment Score. " (Subramanian 2005)

So what is an enrichment score: "It reflects the degree to which a set S is overrepresented at the extremes (top or bottom) of the entire ranked list L.  The score is calculated by walking down the list L, increasing a running-sum statistic when we encountere genes not in S" (Subramanian 2005)

"Step 2: Estimation of Significance Level of ES" and "Step 3: Adjustment for Multiple Hypothesis Testing" (Subramanian 2005)

"The Leading-Edge Subset. Gene sets can be defined by using a variety of methods, but not all of the members of a gene set will typically participate in a biological process.  Often it si useful to extract the core members of high scorew gene sets that contribute to the ES.  We define the leading-edge subset to be those genes in the gene set S that appear in the ranked list L at, or before the point where the running sum reaches its maximum deviation from zero.  The leading-edge subset can be interpreted as the core of a gene set that accounts for the enrichment signal" (Subramanian 2005)

