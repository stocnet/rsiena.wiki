This page presents a number of RSiena scripts. They use data sets that can be downloaded from the Data sets page.
Firefox or Chrome will be better than Internet Explorer for showing the scripts presented here.

Remarks about errors or improvements may be sent to the Siena - StOCNET discussion list at http://groups.yahoo.com/groups/stocnet/. In case of an error, please do check that you are using the latest version of RSiena (recognizable from the date, available from the RSiena project at R-Forge) - the error may have been corrected already. Error reports should be accompanied by complete data and scripts which reproduce the error! However, it should be noted that the functions in these scripts do not necessarily work for all (perhaps complicated) model specifications.

# Scripts

**Note that most of these script will be migrated into the R package as vignettes**

The five introductory scripts mentioned in Section 2.4 of the RSiena users' manual are contained with a sixth piece.

1. basicRSiena.r An example of a basic sequence of commands for estimating a model by function siena07() of RSiena.
1. Rscript01DataFormat.R with some basic information about R, networks, data formats etc; with an example data file arclistdata.dat.
1. RSienaSNADescriptives.R with some descriptives, using package sna.
1. Rscript02SienaVariableFormat.R for how to specify data as variables in RSiena, and specify the model; using the s50 data set.
1. Rscript03SienaRunModel.R for how to carry out the estimation and look at the results;
1. Rscript04SienaBehaviour.R for how to specify models for dynamics of networks and behaviour;

In addition there are some other scripts.

1. RscriptSienaMultiple.R for how to specify models for dynamics of multiple networks;
this uses a manufactured data set (longitudinal, 2 waves, 2 networks);
1. RscriptSienaTimeTest.R an example of testing time heterogeneity, using the van de Bunt students data set.
1.  RscriptMultipleGroups_meta.R an example of meta-analysis with the metafor package and siena08, and of the multiple group option, using Chris Baerveldt's Dutch Social Behavior data set.
1. RscriptMultipleGroups.R a more limited example of the multiple group option and of meta-analysis using function siena08, using Chris Baerveldt's Dutch Social Behavior data set.
1. RscriptSienaOrdered.R an example of modeling a network with ordered ties (i.e., valued ties with a small set of ordered categories), by representing them as multiple, ordered networks, using the van de Bunt students data set.
1.  RscriptSienaBipartite.R an example of co-evolution of a one-mode and a two-mode network, using a set with substance use variables of the Glasgow Teenage Friends and Lifestyle Study data.
1. Two scripts showing how to analyze a two-mode network as a one-mode network, using structural zeros. This sometimes is useful because it opens up some further possibilities to use RSiena options. The scripts use the data set of the Glasgow Teenage Friends and Lifestyle Study.
   1. RscriptSienaTwoModeAsOneMode.R shows how to analyze a two-mode network as a directed one-mode network.
   1. TwoModeAsSymmetricOneMode_Siena.R shows how to analyze a two-mode network as a symmetric (non-directed) one-mode network.
1. RscriptSienaSymmetric.R a brief example of modeling a non-directed network, using the s50 data set.
1. Composition change in a network: R script and data for illustration, also see the slides.
1. Simulation of networks with a given model specification: NetworkSimulation.R.
1. Goodness of fit: An example script for how to use sienaGOF() is in sienaGOF_new.R.
1. Scripts to help making selection tables (see the corresponding section in the manual): SelectionTables.r.
1. Scripts to help making influence tables (see the corresponding section in the manual): InfluenceTables.r.
(Note: the influence table available 6-16 February, 2018 had an error in the average similarity effect.)
1. Random coefficient multilevel estimation of the Stochastic Actor-Oriented Model:
   1. RscriptsienaBayes.r, an example script for the function sienaBayes in RSienaTest, using a multi-group data set from Andrea Knecht's data, of which a description of one class is to be found here.
   1. BayesPlots.r, a collection of plotting functions for sienaBayesFit objects, produced by sienaBayes.
1. A script by Robert Krause, detailing how to implement multiple imputation of missing data as proposed in the paper
Robert W. Krause, Mark Huisman, and Tom A.B. Snijders (2018), Multiple imputation for longitudinal network data. Italian Journal of Applied Statistics, 30, 33-57.
http://sa-ijas.stat.unipd.it/sites/sa-ijas.stat.unipd.it/files/10.26398-IJAS.0030-002.pdf
   1. The script: multipleImputation_for_RSiena.R;
   1. The explanation: AdSUMMissingDataMD.html;
   1. The R MarkDown file of the explanation: AdSUMMissingDataMD.Rmd.
1. A script by Robert Krause and Anna Iashina, detailing how to implement multiple imputation of missing data for network and behavior studies.
   1. The script: MultipleImputationNetworkAndBehaviorScript.R;
   1. The explanation: MultipleImputationNetworkAndBehavior.html;
   1. The R MarkDown file of the explanation: MultipleImputationNetworkAndBehavior.Rmd.
1. A script how to interpret the chains that are returned by siena07 when returnChains=TRUE: WorkOnChains.r.
1. The scripts for executing the visualizations in the paper jimi Adams and David Schaefer (2018). Visualizing Stochastic Actor-based Model Microsteps. Socius, "Sociological Research for a Dynamic World", Sage Publications. DOI: https://doi.org/10.1177/2378023118816545
Supplementary materials of the paper:
   1. 01_Model_and_Sim.R This file is code for running the Stochastic actor-oriented model, and outputting a single chain from the results in dataframe format, using the returnChains parameter. See also the file WorkOnChains.r mentioned above. In the example included in the paper, the 50th chain from the estimation between Waves I and II is used, with the s50 data set internal in RSiena. You can change these settings in the code.
   1. 02_Visualization.R This file takes the dataframe output from the script above, combines it with the initial network data from the s501 datafile, and converts those into a networkDynamic object that is visualized with the ndtv package. The connection between the previous script and this is the dataframe called df. Execution of this script requires that you have the networkDynamic and ndtv packages (with dependencies) installed.
   1. 03_Viz_Only.html (5MB) This file is only the dynamic visualization (Figure 1 in the paper) as an embeddable html file.

# Practicals

1. Lab exercise: sex segregation of friendship networks
1. Some scripts on data conversion: zip archive with examples
1. Modelling the co-evolution of networks and behaviour: slides and script.
1. Co-evolution of friendship, alcohol consumption, and musical taste; re-analysis of Steglich, Snijders, and West (2006).
1. Lab: multiple group analyses
1. Lab: analysis of multiplex networks
1. Lab: two-mode network analysis

Here are r scripts for some of the practicals.