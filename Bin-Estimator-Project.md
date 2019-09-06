**Bin Estimator Projects** are used to create bin sets, the ranges of expected peak sizes that correspond to different alleles. After peaks are identified, a [mean shift clustering algorithm](https://en.wikipedia.org/wiki/Mean_shift#Clustering) is applied on the peak base size dimension to identify modes in the data, which are interpreted as alleles present.

### New Bin Estimator Project
To create a new **Bin Estimator Project**, select the **Bin Estimators** tab in the left panel. Fill in the relevant information, including a unique title and the locus set to be analyzed.

### Bin Estimator Settings
After creating a new **Bin Estimator Project**, select the project and navigate to the **Loci** tab. From here, each locus may be individually analyzed to create a new bin set. Currently, all data for a given locus available at the time of project creation is used. In the future, the user will have the option of choosing which samples to include in a **Bin Estimator Project**.

|Parameter|Description|
|:--------|:----------|
|**Min. Peak Frequency**| The minimum number of peaks present before a bin is created|
|**Default Bin Buffer**| The default bin buffer size each bin is created with|

After analysis, a view will be presented that shows where every non-filtered peak falls, the x-axis is the peak base size, the y-axis is the peak relative height (1 indicates that the peak is the primary, tallest, peak). The user at this point may manipulate the bins manually by selecting a bin and shifting the buffer size or moving the center. After changes are made, press "Save All Changes" to persist the changes to the database. Additional bins may also be added by right clicking the panel and selecting "Add Bin".

![Bin Estimator Demo](https://cdn.rawgit.com/Greenhouse-Lab/MicroSPAT/gh-assets/imgs/bin_estimator_view.png)
