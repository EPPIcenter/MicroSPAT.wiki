**Quantification Bias Estimator Projects** are used to estimate the original proportion of DNA in a sample contributed by a particular allele. In runs where the peak height does not exceed the offscale threshold, it is possible to use the peak height as a proxy for the original proportion of DNA that is made up by a particular allele. However, amplification dynamics during PCR cause shorter alleles to be preferentially amplified, causing their peak signal intensity to be overrepresented. This preferential amplification can be corrected for by a **Quantification Bias Estimator Project**.  Given a set of samples containing two unique sets of DNA in known proportions, the **Quantification Bias Estimator Project** can determine the characteristic amplification bias for a locus as a function of the base size difference between alleles. 

### New Quantification Bias Estimator Project
To create a new **Quantification Bias Estimator Project**, select the **Quantification Bias Estimators** tab in the left panel. Fill in the relevant information, including a unique title, the locus set to be analyzed, a valid **Bin Estimator Project** that will be used to identify valid controls, and optionally an **Artifact Estimator Project** to remove artifact contribution from peak height for a potentially more accurate **Quantification Bias Estimator**.

### Setting Control Samples
Prior to creating a **Quantification Bias Estimator Project**, controls must be established. Refer to the [Controls](https://github.com/Greenhouse-Lab/MicroSPAT/wiki/Controls) section. To assign samples to the project, select the **Controls** tab and upload a CSV containing the unique barcode of the sample, as well as the relative proportion of controls contained in the sample. The header will be [Barcode, C1, C2, ...] where the columns following Barcode indicate a unique control contained within the sample. Each row then contains the barcode of the sample that has been assigned to wells in plates, and each cell following contains the unique label of a **Control** (as established under the controls section), and its respective proportion, delimited by a semicolon. Ex:

|Barcode|C1|C2|
|:------:|:-:|:-:|
|MIXC-DS1-DC1|V1S;0.5|U659;0.5|
|...|...|...|

### Quantification Bias Estimator Settings
After creating a new **Quantification Bias Estimator Project** and assigning **Control** samples, navigate to the **Analysis Settings** tab.  From here, each locus may be individually analyzed to determine the **Quantification Bias Factor** that can be used to correct for amplification bias.

|Parameter|Description|
|:--------|:----------|
|Min Peak Height| Minimum peak height for the peak to be included in estimation|
|Min True Peak Proportion| Minimum proportion an allele must contribute for it to be included in **Quantification Bias Factor** estimation (also excludes anything greater than 1 - min true peak proportion)|
|Offscale Threshold| Maximum peak height before a run is discarded because the peak height will not be representative of original DNA composition|
