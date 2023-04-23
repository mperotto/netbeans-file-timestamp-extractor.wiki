## Introduction
This document outlines some of the improvements I would like to make for the project. These improvements are related to how the code retrieves file information and how it calculates working hours.

## Retrieving File Information
Currently, the code is retrieving file information in a specific layout. However, this layout may not always be the most efficient or effective way to retrieve information. I have found an alternative method that works, but I believe there may be a better solution out there. I would like to explore and implement a more optimized method for retrieving file information.

## Calculating Working Hours
The current method for calculating working hours involves summing up the durations of each file. While this works, I believe there is room for improvement. I propose that we retrieve the content of the changes made in each file by unzipping them with zio and using a diff tool to calculate the amount of code changed in each release. This would provide a more accurate representation of the amount of work done and the time spent on each release.

## Conclusion
These improvements would not only enhance the functionality of the project, but also provide more accurate and efficient methods for retrieving file information and calculating working hours. I look forward to working with the team to implement these improvements and further improve the project.