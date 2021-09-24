# MicroSPAT
Microsatellite Parameterized Analysis Tools

## Introduction
MicroSPAT is a collection of tools for semi-automated analysis of raw capillary electrophoresis (CE) data output by the ABI 3730, and has been designed specifically for working with multi-allelic samples. MicroSPAT was developed in the Greenhouse Lab with the goal of improving reproducibility and consistency of microsatellite analysis between analysts.

MicroSPAT integrates several features to improve reliability of analysis including a plate view for quality checking of the experiment, automated ladder identification, automated bin generation using a clustering algorithm, automated identification and filtering of stutter peaks or artifact, estimation of amplification bias due to fragment length differences, and automated genotyping of samples using parameterized settings for reproducibility, with the option of manual curation. If you're using MicroSPAT, please Star the repo so that I know it is of use to people.

## Getting Started
To first get started, the user must configure a number of settings. 

1. The genetic loci to be analyzed must be added. Instructions on how to do this can be found [here](https://github.com/EPPIcenter/MicroSPAT/wiki/Loci#adding-new-loci)