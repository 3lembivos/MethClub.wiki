
***
# May 15, 2024

[Region-level epimutation rates in Arabidopsis thaliana (2021)](https://www.nature.com/articles/s41437-021-00441-w)
![image](https://github.com/3lembivos/MethClub/assets/65849670/7565a447-f993-4273-bd79-1c5c28beff39)

(Following text fragments are copied 1:1 from the publication above)

_Using MA lines of the model plant Arabidopsis thaliana, van der Graaf et al.  (2015) estimated the rate at which single cytosines in CG context gain methylation (gain rate α) at 2.56 · 10−4 per generation per haploid methylome and the loss of methylation (loss rate β) at 6.30 · 10−4 per generation per haploid methylome. These rates are about 5 orders of magnitude higher than the genetic mutation rate of 6.95 · 10−9 calculated for A. thaliana by Weng et al. (2019)._

_Here, we provide the first estimates of regions-level epimutation rates in the model plant A.  thaliana. Our results  show that **the rate and spectrum of region-level epimutations are similar to that observed for single CG epimutations**._

_Not just windows:  A Regions are constructed by iteratively concatenating cytosines (and later clusters of cytosines) if they are less than 185 bp apart and their combined regions size does not exceed 185 bps (blue line on the left). Clusters further apart than 185 bp are kept separate (blue line on the right). The process starts with the cytosines that are closest together and iterates through increasing distances._


_We called methylation status in regions using a function from the package METHimpute, an algorithm based on a hidden Markov model (HMM) (Taudt et al. 2018) that takes the number of methylated and unmethylated reads as input to call methylation status. Utilizing the function call Methylation, each region was assigned to one of the three methylation status calls: unmethylated (U), methylated (M), or intermediate (I). Methylation status calls were measured by the maximum posterior probability of the HMM. (...) Finally, we explored the methylation levels and status calls per region. As expected, **methylation levels (methylated reads/total reads) of most U regions were 0,  while the levels of M regions peaked around 0.9 and methylation levels of I regions varied between 0.1 and 0.7**._


Takehome messages:
* Epimutation rates for single cytosines estimated at (gain) 2.56*10E-4 (loss) 6.3*10E-4 [Graaf et al 2015]
* Mutation rates in DNA 6.95*10E-9 [Weng et al 2019]
* But: Mutation rates strongly depend on context (TE vs gene etc.)
* “New”/”Smart” way to build regions: Combine neighbouring Cytosines up to groups of size 185bp instead of just 100bp windows. (185bp is motivated by loss of methylation correlation over distance between close cytosines) -> maybe relevant to some of you ;)
* Epimutations are much more frequent than DNA mutations -> they add new diversity independent of DNA
* Epimutations accumulate neutrally
* Epimutation rates are estimated using AlphaBeta, assuming Epigenome is at steady state
* Methylation calls are done with METHImpute software [Taut et al, 2018] -> methylated regions > 70% methylated Cs, unmethylated regions < 10% methylated Cs, rest intermediate.



***
# May 2, 2024

The "trans" part in "trans-acting small interfering RNAs" (tasiRNAs) is used to indicate that these RNAs act on different genes from those from which they are transcribed. In molecular biology, "trans-acting" refers to factors or molecules that regulate or act on genes other than their own loci. This is in contrast to "cis-acting" elements, which affect the function and regulation of the genes to which they are physically linked.


***

# April 17, 2024

[RNA-based regulation of transposon expression (2015)](https://www.researchgate.net/publication/282764299_RNA-based_regulation_of_transposon_expression?enrichId=rgreq-12e5d223e82ef45db3febe16cbe85a15XX&enrichSource=Y292ZXJQYWdlOzI4Mjc2NDI5OTtBUzozMTk5ODYxMjY1MjQ0MjFAMTQ1MzMwMjA0NTg1Mg%3D%3D&el=1_x_3)

[RNA-directed DNA methylation: an epigenetic pathway of increasing complexity (2014)](https://www.nature.com/articles/nrg3683)

[RNA-directed DNA Methylation (2020)](https://journals.plos.org/plosgenetics/article?id=10.1371/journal.pgen.1009034)

[Exploring the crop epigenome: a comparison of DNA methylation profiling techniques (2023)](https://www.frontiersin.org/journals/plant-science/articles/10.3389/fpls.2023.1181039/full) 

[MBD2 couples DNA methylation to transposable element silencing during male gametogenesis (2024)](https://www.nature.com/articles/s41477-023-01599-3)