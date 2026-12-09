This page presents a number of RSiena scripts. They use data sets that can be downloaded from the Data sets page.
Firefox or Chrome will be better than Internet Explorer or Microsoft Edge for showing the scripts presented here.

Remarks about errors or improvements may be sent to the Siena discussion list at https://groups.io/g/RSiena. In case of an error, please do check that you are using the latest version of RSiena - the error may have been corrected already. Error reports should be accompanied by complete data and scripts which reproduce the error! However, it should be noted that some functions in these scripts do not necessarily work for all (perhaps complicated) model specifications.

# Scripts

The five introductory scripts mentioned in Section 2.4 of the RSiena users' manual are contained with a sixth piece.

1. [basicRSiena.r](https://www.stats.ox.ac.uk/~snijders/siena/basicRSiena.r) An example of a basic sequence of commands for estimating a model by function *siena07* of RSiena. 
   1. This is used as a vignette for RSiena: [basic_RSiena.html](https://www.stats.ox.ac.uk/~snijders/siena/basic_RSiena.html) 
1. [Rscript01DataFormat.R](https://www.stats.ox.ac.uk/~snijders/siena/Rscript01DataFormat.R) with some basic information about R, networks, data formats etc; with an example data file [arclistdata.dat](http://www.stats.ox.ac.uk/~snijders/siena/arclistdata.dat).
1. [RSienaSNADescriptives.R](https://www.stats.ox.ac.uk/~snijders/siena/RSienaSNADescriptives.R) with some descriptives, using package sna.
1. [Rscript02SienaVariableFormat.R](https://www.stats.ox.ac.uk/~snijders/siena/Rscript02SienaVariableFormat.R) for how to specify data as variables in RSiena, and specify the model; using the s50 data set.
1. [Rscript03SienaRunModel.R](https://www.stats.ox.ac.uk/~snijders/siena/Rscript03SienaRunModel.R) for how to carry out the estimation and look at the results;
1. [Rscript04SienaBehaviour.R](https://www.stats.ox.ac.uk/~snijders/siena/Rscript04SienaBehaviour.R) for how to specify models for dynamics of networks and behaviour;

In addition there are some other scripts.

1. [[RscriptTestGOF]]
1. [RscriptSienaMultiple.R](https://www.stats.ox.ac.uk/~snijders/siena/RscriptSienaMultiple.R) for how to specify models for dynamics of multiple networks;
this uses a manufactured data set (longitudinal, 2 waves, 2 networks);
1. [RscriptSienaTimeTest.R](https://www.stats.ox.ac.uk/~snijders/siena/RscriptSienaTimeTest.R) an example of testing time heterogeneity, using the van de Bunt students data set.
1. [RscriptMultipleGroups_meta.R](https://www.stats.ox.ac.uk/~snijders/siena/RscriptMultipleGroups_meta.R) an example of meta-analysis with the metafor package and siena08, and of the multiple group option, using Chris Baerveldt's Dutch Social Behavior data set.
1. [RscriptMultipleGroups.R](https://www.stats.ox.ac.uk/~snijders/siena/RscriptMultipleGroups.R) a more limited example of the multiple group option and of meta-analysis using function siena08, using Chris Baerveldt's Dutch Social Behavior data set.
1. [RscriptSienaOrdered.R](https://www.stats.ox.ac.uk/~snijders/siena/RscriptSienaOrdered.R) an example of modeling a network with ordered ties (i.e., valued ties with a small set of ordered categories), by representing them as multiple, ordered networks, using the van de Bunt students data set.
1. [RscriptSienaBipartite.R](https://www.stats.ox.ac.uk/~snijders/siena/RscriptSienaBipartite.R) an example of co-evolution of a one-mode and a two-mode network, using a set with substance use variables of the Glasgow Teenage Friends and Lifestyle Study data.
1. Two scripts showing how to analyze a two-mode network as a one-mode network, using structural zeros. This sometimes is useful because it opens up some further possibilities to use RSiena options. The scripts use the data set of the Glasgow Teenage Friends and Lifestyle Study.
   1. [RscriptSienaTwoModeAsOneMode.R](https://www.stats.ox.ac.uk/~snijders/siena/RscriptSienaTwoModeAsOneMode.R) shows how to analyze a two-mode network as a directed one-mode network.
   1. [TwoModeAsSymmetricOneMode_Siena.R](https://www.stats.ox.ac.uk/~snijders/siena/TwoModeAsSymmetricOneMode_Siena.R) shows how to analyze a two-mode network as a symmetric (non-directed) one-mode network.
1. [RscriptSienaSymmetric.R](https://www.stats.ox.ac.uk/~snijders/siena/RscriptSienaSymmetric.R) a brief example of modeling a non-directed network, using the s50 data set.
1. Composition change in a network: R script and data for illustration, also see the slides.
1. Simulation of networks with a given model specification: [NetworkSimulation.R](https://www.stats.ox.ac.uk/~snijders/siena/NetworkSimulation.R).
1. Goodness of fit: An example script for how to use function *sienaGOF* is in [sienaGOF_vdB.R](https://www.stats.ox.ac.uk/~snijders/siena/sienaGOF_vdB.R)
1. Scripts to help making selection tables (see the corresponding section in the manual): [SelectionTables.r](https://www.stats.ox.ac.uk/~snijders/siena/SelectionTables.r).
1. Scripts to help making influence tables (see the corresponding section in the manual): [InfluenceTables.r](https://www.stats.ox.ac.uk/~snijders/siena/InfluenceTables.r).
(Note: the influence table available 6-16 February, 2018 had an error in the average similarity effect.)
1. Random coefficient multilevel estimation of the Stochastic Actor-Oriented Model:
   1. [RscriptsienaBayes.r](https://www.stats.ox.ac.uk/~snijders/siena/RscriptsienaBayes.r), an example script for the function *sienaBayes* in RSienaTest, using a [multi-group data set](https://www.stats.ox.ac.uk/~snijders/siena/TwentyOne.RData) from Andrea Knecht's data, of which a description of one class [is to be found here](https://www.stats.ox.ac.uk/~snijders/siena/tutorial2010_data.htm).
   1. [BayesPlots.r](https://www.stats.ox.ac.uk/~snijders/siena/BayesPlots.r), a collection of plotting functions for *sienaBayesFit* objects, produced by *sienaBayes*.
1. A script by Robert Krause, detailing how to implement multiple imputation of missing data as proposed in the paper
Robert W. Krause, Mark Huisman, and Tom A.B. Snijders (2018), Multiple imputation for longitudinal network data. Italian Journal of Applied Statistics, 30, 33-57.
http://sa-ijas.stat.unipd.it/sites/sa-ijas.stat.unipd.it/files/10.26398-IJAS.0030-002.pdf
   1. The script: [multipleImputation_for_RSiena.R](https://www.stats.ox.ac.uk/~snijders/siena/multipleImputation_for_RSiena.R);
   1. The explanation: [AdSUMMissingDataMD.html](https://www.stats.ox.ac.uk/~snijders/siena/AdSUMMissingDataMD.html);
   1. The R MarkDown file of the explanation: [AdSUMMissingDataMD.Rmd](https://www.stats.ox.ac.uk/~snijders/siena/AdSUMMissingDataMD.Rmd).
1. A script by Robert Krause and Anna Iashina, detailing how to implement multiple imputation of missing data for network and behavior studies.
   1. The script: [MultipleImputationNetworkAndBehaviorScript.R](https://www.stats.ox.ac.uk/~snijders/siena/MultipleImputationNetworkAndBehaviorScript.R);
   1. The explanation: [MultipleImputationNetworkAndBehavior.html](https://www.stats.ox.ac.uk/~snijders/siena/MultipleImputationNetworkAndBehavior.html);
   1. The R MarkDown file of the explanation: [MultipleImputationNetworkAndBehavior.Rmd](https://www.stats.ox.ac.uk/~snijders/siena/MultipleImputationNetworkAndBehavior.Rmd).
1. A script how to interpret the chains that are returned by siena07 when returnChains=TRUE: [WorkOnChains.r](https://www.stats.ox.ac.uk/~snijders/siena/WorkOnChains.r).
1. The scripts for executing the visualizations in the paper jimi Adams and David Schaefer (2018). Visualizing Stochastic Actor-based Model Microsteps. Socius, "Sociological Research for a Dynamic World", Sage Publications. DOI: (<https://doi.org/10.1177/2378023118816545>)
Supplementary materials of the paper:
   1. [01_Model_and_Sim.R](https://journals.sagepub.com/doi/suppl/10.1177/2378023118816545/suppl_file/01_Model_and_Sim.R) This file is code for running the Stochastic actor-oriented model, and outputting a single chain from the results in dataframe format, using the *returnChains* parameter. See also the file [WorkOnChains.r mentioned above. In the example included in the paper, the 50th chain from the estimation between Waves I and II is used, with the s50 data set internal in RSiena. You can change these settings in the code.
   1. [02_Visualization.R](https://journals.sagepub.com/doi/suppl/10.1177/2378023118816545/suppl_file/02_Visualization.R) This file takes the dataframe output from the script above, combines it with the initial network data from the s501 datafile, and converts those into a networkDynamic object that is visualized with the ndtv package. The connection between the previous script and this is the dataframe called *df*. Execution of this script requires that you have the networkDynamic and ndtv packages (with dependencies) installed.
   1. [03_Viz_Only.html](https://journals.sagepub.com/doi/suppl/10.1177/2378023118816545/suppl_file/03_Viz_Only.html) (5MB) This file is only the dynamic visualization (Figure 1 in the paper) as an embeddable html file. 
1. Scripts for checking whether the number of runs in Phase 3 is large enough for reliable estimation of standard errors:
   1. The basic script: [SE_checks.R](https://www.stats.ox.ac.uk/~snijders/siena/SE_checks.R)
   2. A script illustrating its use: [RscriptStandardErrors.R](https://www.stats.ox.ac.uk/~snijders/siena/RscriptStandardErrors.R)
1. A script [GMoMscript.R](https://www.stats.ox.ac.uk/~snijders/siena/GMoMscript.R) demonstrating how to use the Generalized Method of Moments (*GMoM*), functional since version 1.2.32. Also see Sections 6.9 and 6.10 of the manual.


# Practicals

1. Lab exercise: [sex segregation of friendship networks](https://www.stats.ox.ac.uk/~snijders/siena/practical-segregation.zip)
1. Some scripts on data conversion: [zip archive with examples](https://www.stats.ox.ac.uk/~snijders/siena/data_conversion.zip)
1. Modelling the co-evolution of networks and behaviour: [slides](https://www.stats.ox.ac.uk/~snijders/siena/NetworksBehaviourInfluence.pdf) and [script](https://www.stats.ox.ac.uk/~snijders/siena/Lab_coevolution.R).
1. [Co-evolution of friendship, alcohol consumption, and musical taste](https://www.stats.ox.ac.uk/~snijders/siena/lab-CoEvolution_SSW.zip); re-analysis of [Steglich, Snijders, and West (2006)](https://www.stats.ox.ac.uk/~snijders/siena/SteglichSnijdersWest2006.pdf).
1. Lab: [multiple group analyses](https://www.stats.ox.ac.uk/~snijders/siena/lab-multiGroup.zip)
1. Lab: [analysis of multiplex networks](https://www.stats.ox.ac.uk/~snijders/siena/lab-multiplex.zip)
1. Lab: [two-mode network analysis](https://www.stats.ox.ac.uk/~snijders/siena/lab-bipartite-Glasgow.zip)

[Here is an R script for one of the practicals](https://www.stats.ox.ac.uk/~snijders/siena/practical-segregation.R).