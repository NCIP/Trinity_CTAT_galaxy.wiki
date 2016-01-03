## Welcome to the Trinity_CTAT_galaxy wiki!

Here we have put together the stepwise protocol for trinity CTAT gene fusion analysis in Galaxy instance. The steps are as follows:

#### To install the tool in local galaxy:
Go to your local galaxy instance (or https://toolshed.g2.bx.psu.edu/) and log in as the admin. Under the 'Tool sheds' option on the right side, click on the 'Search and browse tool sheds' and search for ‘trinityctatfusion’. 

![Figure 1_Search_toolshed](https://raw.githubusercontent.com/wiki/NCIP/Trinity_CTAT_galaxy/images/Search_tool_1.jpg)

Install the tool by clicking 'Install to Galaxy'

![Figure 2_Search_toolshed2](https://raw.githubusercontent.com/wiki/NCIP/Trinity_CTAT_galaxy/images/Search_tool2.jpg)

Put 'trinity_ctat_fusion' in 'Add new tool panel selection'

![Figure 3_Search_toolshed3](https://raw.githubusercontent.com/wiki/NCIP/Trinity_CTAT_galaxy/images/Search_tool3.jpg)

This should install the 'trinityctatfusion' in your local galaxy instance. You can see it in your galaxy instance with all the tools inside of this package.

![Figure 3_HomeScreen](https://raw.githubusercontent.com/wiki/NCIP/Trinity_CTAT_galaxy/images/Home_screen.png)

#### Trinity CTAT Fusion analysis:

##### Upload the data:
To analyze the data, first you have to upload the data. This can be done by going under the Get data option> add the data using Upload file. 

![Figure 4_UploadData](https://raw.githubusercontent.com/wiki/NCIP/Trinity_CTAT_galaxy/images/Upload.png)

#### Step 1:
##### Star fusion:
Select the left and right paired datasets to run the star fusion, as shown below.

![Figure 5_starfusion](https://raw.githubusercontent.com/wiki/NCIP/Trinity_CTAT_galaxy/images/Star_fusion1.png)

Once finished, it should generate four outputs: 'chimeric.out.junction', 'fusion candidates', 'Aligned bam', and 'log' files.

##### Discasm:
Discasm and GMAP is used to leverage the de novo transcriptome assembly for fusion detection. First, we will run Discasm, here, select 'star fusion: Aligned bam' file for the 'Aligned bam' option. Use 'Star-fusion: chimeric.out.junction' file for the 'Chimeric.out.junction' option. Use left and right paired datasets in the options further, as shown below:

![Figure 6_Discasm](https://raw.githubusercontent.com/wiki/NCIP/Trinity_CTAT_galaxy/images/Discasm.png)

Upon successful run, it should generate 'Oasis_transcripts' file.

##### GMAP:
To run GMAP, we need 'Oasis_transcripts' file from the Discasm and left and right paired datasets. It should generate 'GMAP-fusion_candidates',

![Figure 7_GMAP](https://raw.githubusercontent.com/wiki/NCIP/Trinity_CTAT_galaxy/images/GMAP.png)

##### Fusion Inspector:
In this step, all above predicted fusions are subject to in silico validation. The fusion inspector re-evaluates the evidence for fusions predicted by any of the above methods, re-scores the predictions, and uses Trinity to de novo reconstruct likely fusion transcript sequences.

![Figure 8_Fusion inspector](https://raw.githubusercontent.com/wiki/NCIP/Trinity_CTAT_galaxy/images/FusionIns.png)

Upon successful, you should see several outputs, for example: 'fidx', 'cytoband', 'finspector_fasta', 'finspector_bed', 'FusionJuncSpan', 'junction_bed', 'junction_bam', 'spanning_bam', 'spanning_bed', 'trinity_bed', and 'fusion_json'. 

##### Fusion Annotator:
For this step, we need the star fusion candidate file (output from the Star fusion). The output should contain annotation file.

![Figure 9_Fusion Annotator](https://raw.githubusercontent.com/wiki/NCIP/Trinity_CTAT_galaxy/images/FusionAnn.png)

