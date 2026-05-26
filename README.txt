Dataset for paper: A coarse-to-fine optimization approach for rice panicle junction detection

Description:

This dataset is used for the task of rice panicle junction detection. It is structured as follows:

1) raw/: contains 560 rice panicle images, each of which is accompanied with a .ricepr file of the same name. 
(These .ricepr files contain structural information such as vertex and edge coordinates. They were previously produced by the software P-TRAP [1] and manually reviewed and corrected by experts.)
2) processed/: contains 560 .ricepr files that correspond to the 560 rice panicle images.
(These .ricepr files contain corrected junction positions because the junction coordinates in the original files are less accurate. We use these corrected versions in the paper.)

[1] https://link.springer.com/article/10.1186/1471-2229-13-122