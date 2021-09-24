# MicroSPAT
Microsatellite Parameterized Analysis Tools

## Introduction
MicroSPAT is a collection of tools for semi-automated analysis of raw capillary electrophoresis (CE) data output by the ABI 3730, and has been designed specifically for working with multi-allelic samples. MicroSPAT was developed in the Greenhouse Lab with the goal of improving reproducibility and consistency of microsatellite analysis between analysts.

MicroSPAT integrates several features to improve reliability of analysis including a plate view for quality checking of the experiment, automated ladder identification, automated bin generation using a clustering algorithm, automated identification and filtering of stutter peaks or artifact, estimation of amplification bias due to fragment length differences, and automated genotyping of samples using parameterized settings for reproducibility, with the option of manual curation. If you're using MicroSPAT, please Star the repo so that I know it is of use to people.

## Getting Started
The latest release of MicroSPAT can be found [here](https://github.com/Greenhouse-Lab/MicroSPAT/releases/latest)
To first get started, the user must configure a number of settings before loading any raw data.

1. The genetic loci to be analyzed must be added. Instructions on how to do this can be found [here](https://github.com/EPPIcenter/MicroSPAT/wiki/Loci#adding-new-loci)
2. Then the loci to be analyzed must be added to a `Locus Set`. This is discussed [here](https://github.com/EPPIcenter/MicroSPAT/wiki/Locus-Sets)
3. Next, the user must generate the settings for the ladder to be used for analysis. Details about this may be found [here](https://github.com/EPPIcenter/MicroSPAT/wiki/Ladders)
4. After specifying the ladder, the user may start to upload their data. Instructions regarding this process are found [here](https://github.com/EPPIcenter/MicroSPAT/wiki/Plates)
5. Finally, with data loaded and samples generated, the user may begin their analysis. First the user must generate a Bin Estimator, details may be found [here](https://github.com/EPPIcenter/MicroSPAT/wiki/Bin-Estimator-Project).
6. With a Bin Estimator created, the user may also create an Artifact Estimator as outlined [here](https://github.com/EPPIcenter/MicroSPAT/wiki/Artifact-Estimator-Project), or simply begin their analysis as outlined [here](https://github.com/EPPIcenter/MicroSPAT/wiki/Genotyping-Project).