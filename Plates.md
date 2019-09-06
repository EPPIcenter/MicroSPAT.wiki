## Processing Plate Data
All CE data must be uploaded into MicroSPAT in the "Plate Format", essentially all the FSA files that were created from a single CE run zipped together into a single zip file (96 FSA files in a 96 format run, 384 FSA files in a 384 format run)

### Uploading
To upload the plate, select "choose files" and select the zip.  Next select the ladder used on this plate.  At this point in time, MicroSPAT only supports one ladder on a plate. Press upload and MicroSPAT will process the plate, add it to the database, and calculate the ladder for each well. Multiple Plate zips may be uploaded at once and processed in parallel if they are all selected in the "choose file" prompt. Once complete the plate(s) will appear in the list below and an active plate will be shown to the right.

### Assigning Plate Map
After a plate has been uploaded, a **Plate Map** may be used to assign each channel to a particular sample for a given locus.  A **Plate Map** is a CSV file containing the assignment of each well to a particular sample and marker.  The header will be [Well, locus1, locus2, ...] where [locus1, locus2, ...] are the unique labels of the loci that were run on this plate.  Each row then contains the well and the samples contained for each marker.  Ex:

| Well | L1 | L2 | L3 |
|:-:|:-:|:-:|:-:|
| A01| P1-Sample1 | P1-Sample1 | P1-Sample1 |
| ... | ... | ... | ... |

A demo file showing how a plate where different markers are used in different wells can be found at `demo_files/96_well_plate_map.csv`. In order to upload a **Plate Map**, select a plate, and in the right pane press "Choose File" to select the Plate Map CSV. If you are adding new samples, select "Create Samples If They Don't Exist" to add new samples to the database. **Note**: Any new samples containing 'NTC' will be negative controls and will be used for contamination flagging of the plate and in other downstream analysis. Once uploaded, MicroSPAT will analyze each assigned channel and do a rudimentary quality check.

### Quality Checking
After a plate is selected from the list of uploaded plates, the pane to the right will populate with the plate status, indicating any wells where the ladder failed colored as red (failure defined as the sizing quality falls below the ladder **SQ Flagging Limit**).  These may be manually checked and have their ladder peaks called by hand.  If there is a systemic issue with ladder peak calling that is better resolved globally, the ladder settings may be changed under the **Ladder** tab to the left, and the "Recalculate Ladder" button may be pressed to recalculate the ladder across the entire plate.

#### Manual Ladder Calling
After selecting a failed well, a plot will appear showing the ladder channel, the automatically determined peaks, and the calculated sizing quality for that well.  The peaks may be selected and deselected by hand, and the ladder recalculated by clicking "Recalculate Ladder" to the right of the ladder pane.

#### Locus Performance
After a plate map has been used to assign loci to each well, the wells will be colorized by a rudimentary measure of success. If no signal is detected in a channel for an expected locus base size range, the channel will be colored red.  If there is signal, the channel will change to green for optimal signal range, and approach blue as the signal becomes too strong and approaches being offscale.  This view provides a quick measure of plate performance and is useful for identifying plate effects and other potential problems at the experimental level.

![Quality Check Demo](https://cdn.rawgit.com/Greenhouse-Lab/MicroSPAT/gh-assets/imgs/plate_qa.png)

This for example shows that all ladders have been called adequately, but there appear to be some problems in the blue and green channels, indicating there were likely some issues in setting up the experiment such as not mixing well enough or inconsistent transfer of material. The red channel has no peaks identified because the ladder in this case was run in the red channel.