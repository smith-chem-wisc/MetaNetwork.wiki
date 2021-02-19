There are two ways of downloading MetaNetwork: 
# Cloning the GitHub repository. 
## Requirements
This method is useful for people with some R experience. 
1. Download the latest version of [R](https://www.r-project.org/) and [RStudio](https://rstudio.com/products/rstudio/download/#download)
2. Download [MetaNetwork's GitHub repository](https://github.com/smith-chem-wisc/MetaNetwork) as a zip folder. 
3. Unzip the folder and open either the server.R or app.R file in RStudio. 
4. (Important!) Set your working directory to the downloaded, unzipped MetaNetwork repository. This can be done with either the RStudio file navigation pane, or you can use the setwd(<Your path to directory>) command. 
5. Once you have successfully set the working directory, you can run MetaNetwork using either the green Run App button in the top right of the server.R or app.R file. You can also run MetaNetwork from the console by running the following code: 
`install.packages(shiny)
library(shiny)
runApp()
`
Note that you only need to run lines 1 and 2 the first time you run open R. After the shiny package is installed and loaded on your device, you only need to run the runApp() function each time you want to use MetaNetwork. 

# Running MetaNetwork directly from GitHub
This method requires only copying and pasting the code in this tutorial. It is suitable for people who have never used R before. 
1. Download the latest version of [R](https://www.r-project.org/). 
2. Open R. 
3. MetaNetwork will make a Results folder in R's working directory when you run it. You can choose the working directory in R by going to File>Change dir... and navigating to the directory you want R to write results.
4. Run the following code the first time you open R: 
`install.packages(shiny)`
5. Run this code every time you run MetaNetwork for the first time in a session (i.e. the first time you open R after it's been closed): 
`library(shiny)`
6. Enter the command `runGitHub("MetaNetwork", "smith-chem-wisc", ref = "main", destdir = {desired path to store downloaded app + path})` to start MetaNetwork. 