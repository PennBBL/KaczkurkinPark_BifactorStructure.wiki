Author: Antonia Kaczkurkin    |    Date: 05/30/2018     |     Replicator: Anup Sharma 

All scripts can be found on github and on the BBL server here: /data/jux/BBL/projects/pncT1AcrossDisorder/scripts/KaczkurkinPark_BifactorStructure

## Data preparation 
Use the script [`DataPrep_T1Bifactors.R`](https://github.com/PennBBL/KaczkurkinPark_BifactorStructure/blob/master/DataPrep_T1Bifactors.R) to preprocess the data. The script will:
* Load all data files.
* Transform age from months to years and define age squared.
* Recode male as 0 and female as 1 and make sex a factor.
* Define a dichotomous race variable (white=1, non-white=0) and make it a factor.
* Merge the data files.
* Exclude based on healthExcludev2 and t1Exclude (and calculate how many are missing at each step).
* Exclude those missing clinical data.
* Calculate how many were on psychiatric psychotropic medications at the time of scanning.
* Define the psychopathology screening diagnoses (1=diagnosis, 0=typically developing).
* Create summary diagnostic variables for the anxious-misery disorders, psychotic disorders, behavioral disorders, fear disorders, and all disorders).
* Save the subject level data in a .rds file.
* Exclude those on psychiatric psychotropic meds and save as a separate data file for sensitivity analyses.  

## Demographics
Use the script [`Demographics_T1Bifactors.R`](https://github.com/PennBBL/KaczkurkinPark_BifactorStructure/blob/master/Demographics_T1Bifactors.R) to obtain the demographics including:
* Mean, standard deviation, and range of age.
* Number of males and females.
* Number of Caucasians and non-Caucasians.
* Number of participants in each category of maternal level of education (<12 years education, >12 years education, missing).
* Lifetime prevalence of psychiatric disorders.
* Percentages on psychiatric medications.  

## GAM analyses 
Use the scripts [`GamAnalyses_T1Bifactors_ctNMF.R`](https://github.com/PennBBL/KaczkurkinPark_BifactorStructure/blob/master/GamAnalyses_T1Bifactors_ctNMF.R) or [`GamAnalyses_T1Bifactors_volNMF.R`](https://github.com/PennBBL/KaczkurkinPark_BifactorStructure/blob/master/GamAnalyses_T1Bifactors_volNMF.R)to run the GAM analyses for cortical thickness and volume, respectively. The scripts analyze which NMF networks are significantly associated with each psychopathology dimension of the bifactor model. It will:
* Load the subject data (n=1394). 
* Run separate GAM models for each of the 18 NMF components.  
`NMF component ~ spline(age) + sex + average manual rating + mood + psychosis + externalizing + fear + overall psychopathology`
* Pull the p-values for each psychopathology variable (mood, psychosis, externalizing, fear, overall psychopathology).
* Generate FDR-corrected p-values.  
* Pull other relevant values for tables.  

## Sensitivity analyses
There are several scripts for sensitivity analyses:  
* Add maternal level of education as an additional covariate and remove those taking psychiatric meds:  
[`GamAnalyses_T1Bifactors_ctNMF_medu1_noPsychMeds.R`](https://github.com/PennBBL/KaczkurkinPark_BifactorStructure/blob/master/GamAnalyses_T1Bifactors_ctNMF_medu1_noPsychMeds.R)  
[`GamAnalyses_T1Bifactors_volNMF_medu1_noPsychMeds.R`](https://github.com/PennBBL/KaczkurkinPark_BifactorStructure/blob/master/GamAnalyses_T1Bifactors_volNMF_medu1_noPsychMeds.R)  
* Conduct the same analyses as above but add average cortical thickness (for CT) or total gray matter volume (for volume):  
[`GamAnalyses_T1Bifactors_ctNMF_medu1_averageCT_noPsychMeds.R`](https://github.com/PennBBL/KaczkurkinPark_BifactorStructure/blob/master/GamAnalyses_T1Bifactors_ctNMF_medu1_averageCT_noPsychMeds.R)  
[`GamAnalyses_T1Bifactors_volNMF_medu1_totalGMV_noPsychMeds.R`](https://github.com/PennBBL/KaczkurkinPark_BifactorStructure/blob/master/GamAnalyses_T1Bifactors_volNMF_medu1_totalGMV_noPsychMeds.R)  
* Use JLF cortical thickness or volume instead of NMF-derived networks:  
[`GamAnalyses_T1Bifactors_JLFct.R`](https://github.com/PennBBL/KaczkurkinPark_BifactorStructure/blob/master/GamAnalyses_T1Bifactors_JLFct.R)  
[`GamAnalyses_T1Bifactors_JLFvol.R`](https://github.com/PennBBL/KaczkurkinPark_BifactorStructure/blob/master/GamAnalyses_T1Bifactors_JLFvol.R)  
* Conduct traditional case-control analyses in each diagnostic screening category:  
[`GamAnalyses_T1Bifactors_ctNMF_eachDiag.R`](https://github.com/PennBBL/KaczkurkinPark_BifactorStructure/blob/master/GamAnalyses_T1Bifactors_ctNMF_eachDiag.R)  
[`GamAnalyses_T1Bifactors_volNMF_eachDiag.R`](https://github.com/PennBBL/KaczkurkinPark_BifactorStructure/blob/master/GamAnalyses_T1Bifactors_volNMF_eachDiag.R)  

## Interactions  
Test for the following interactions:  
* Age by sex  
[`GamAnalyses_T1Bifactors_ctNMF_age_sex.R`](https://github.com/PennBBL/KaczkurkinPark_BifactorStructure/blob/master/GamAnalyses_T1Bifactors_ctNMF_age_sex.R)  
[`GamAnalyses_T1Bifactors_volNMF_age_sex.R`](https://github.com/PennBBL/KaczkurkinPark_BifactorStructure/blob/master/GamAnalyses_T1Bifactors_volNMF_age_sex.R)  
* Fear by age (cortical thickness)  
[`GamAnalyses_T1Bifactors_ctNMF_fear_age.R`](https://github.com/PennBBL/KaczkurkinPark_BifactorStructure/blob/master/GamAnalyses_T1Bifactors_ctNMF_fear_age.R)  
* Anxious-Misery by age (volume)  
[`GamAnalyses_T1Bifactors_volNMF_mood_age.R`](https://github.com/PennBBL/KaczkurkinPark_BifactorStructure/blob/master/GamAnalyses_T1Bifactors_volNMF_mood_age.R)  
* Overall Psychopathology by age (volume)  
[`GamAnalyses_T1Bifactors_volNMF_overall_age.R`](https://github.com/PennBBL/KaczkurkinPark_BifactorStructure/blob/master/GamAnalyses_T1Bifactors_volNMF_overall_age.R)  
* Fear by sex (cortical thickness)  
[`GamAnalyses_T1Bifactors_ctNMF_fear_sex.R`](https://github.com/PennBBL/KaczkurkinPark_BifactorStructure/blob/master/GamAnalyses_T1Bifactors_ctNMF_fear_sex.R)  
* Anxious-Misery by sex (volume)  
[`GamAnalyses_T1Bifactors_volNMF_mood_sex.R`](https://github.com/PennBBL/KaczkurkinPark_BifactorStructure/blob/master/GamAnalyses_T1Bifactors_volNMF_mood_sex.R)  
* Overall Psychopathology by sex (volume)  
[`GamAnalyses_T1Bifactors_volNMF_overall_sex.R`](https://github.com/PennBBL/KaczkurkinPark_BifactorStructure/blob/master/GamAnalyses_T1Bifactors_volNMF_overall_sex.R)  
* Fear by age by sex (cortical thickness)  
[`GamAnalyses_T1Bifactors_ctNMF_fear_sex_age.R`](https://github.com/PennBBL/KaczkurkinPark_BifactorStructure/blob/master/GamAnalyses_T1Bifactors_ctNMF_fear_sex_age.R)  
* Anxious-Misery by age by sex (volume)  
[`GamAnalyses_T1Bifactors_volNMF_mood_sex_age.R`](https://github.com/PennBBL/KaczkurkinPark_BifactorStructure/blob/master/GamAnalyses_T1Bifactors_volNMF_mood_sex_age.R)  
* Overall Psychopathology by age by sex (volume)  
[`GamAnalyses_T1Bifactors_volNMF_overall_sex_age.R`](https://github.com/PennBBL/KaczkurkinPark_BifactorStructure/blob/master/GamAnalyses_T1Bifactors_volNMF_overall_sex_age.R)  

## Partial Correlations  
To get partial correlations for an estimate of effect size, use the scripts:  
[`PartialCorrs_ctNMF.R`](https://github.com/PennBBL/KaczkurkinPark_BifactorStructure/blob/master/PartialCorrs_ctNMF.R) or  
[`PartialCorrs_volNMF.R`](https://github.com/PennBBL/KaczkurkinPark_BifactorStructure/blob/master/PartialCorrs_volNMF.R) 

## NMF components as predictors of Fear
Use the scripts [`CtNmfPredictsFear_T1Bifactors.R`](https://github.com/PennBBL/KaczkurkinPark_BifactorStructure/blob/master/CtNmfPredictsFear_T1Bifactors.R) or [`volNmfPredictsMood_T1Bifactors.R`](https://github.com/PennBBL/KaczkurkinPark_BifactorStructure/blob/master/volNmfPredictsMood_T1Bifactors.R) or [`volNmfPredictsOverall_T1Bifactors.R`](https://github.com/PennBBL/KaczkurkinPark_BifactorStructure/blob/master/volNmfPredictsOverall_T1Bifactors.R) to test whether NMF components provide predictive power above and beyond demographics info only.  

This scripts will:
* Load the subject level data.
* Run a predictive model in the form: `Psychopathology factor = age + sex + cognition + 18 NMF components`
* Run a null model in the form: `Psychopathology factor = age + sex + cognition` 
* Plot predicted psychopathology factor scores vs actual psychopathology factor scores.
* Save the figure as a .jpg file in `/data/jux/BBL/projects/pncT1AcrossDisorder/TablesFigures`  

## Figures and Scatterplots
To make the bifactor or correlated traits by diagnosis figures, use the scripts:  
[`Figure_BifactorsByDiagnoses.R`](https://github.com/PennBBL/KaczkurkinPark_BifactorStructure/blob/master/Figure_BifactorsByDiagnoses.R) and [`Figure_CorrTraitsByDiagnoses.R`](https://github.com/PennBBL/KaczkurkinPark_BifactorStructure/blob/master/Figure_CorrTraitsByDiagnoses.R)  

The scripts will:  
* Load the subject level data.
* Create a table of means and standard deviations for each psychopathology factor (e.g., mood, psychosis, externalizing, fear, overall psychopathology) and for each diagnostic screening category.
* Plot the values as a bar plot in ggplot.
* Save the figure as a .png file in `/data/jux/BBL/projects/pncT1AcrossDisorder/TablesFigures`

To make scatterplots of cortical thickness or volume by psychopathology factors, use the scripts:   [`Scatterplots_T1Bifactors_ct.R`](https://github.com/PennBBL/KaczkurkinPark_BifactorStructure/blob/master/Scatterplots_T1Bifactors_ct.R) and [`Scatterplots_T1Bifactors_volume.R`](https://github.com/PennBBL/KaczkurkinPark_BifactorStructure/blob/master/Scatterplots_T1Bifactors_volume.R)  

The scripts will:  
* Load the subject level data and the necessary libraries. 
* Run the gam model.
* Use visreg to pass the model information to ggplot for graphing. 
* `NmfModels[[16]]` specifies which NMF network I plotted (in this case, NMF network 16).  
* Save the figure as a .png file in `/data/jux/BBL/projects/pncT1AcrossDisorder/TablesFigures`  

To visualize the significant JLF regions, see [Visualize JLF ROIs with BrainNet Viewer](https://github.com/PennBBL/KaczkurkinPark_BifactorStructure/wiki/Visualize-JLF-ROIs-with-BrainNet-Viewer)  
