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



 