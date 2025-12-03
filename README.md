# Getting and Cleaning Data ??? Course Project

This repository contains the submission files for the **Getting and Cleaning Data** course project.  
The purpose of this project is to demonstrate the ability to collect, clean, and prepare a dataset for analysis using R.

---

## ???? Project Overview

The raw dataset used in this project is the  
**Human Activity Recognition Using Smartphones Dataset (UCI HAR Dataset)**.

The dataset contains accelerometer and gyroscope measurements recorded from **30 subjects** performing **6 different activities**.

The goal is to clean and transform the raw data into a **tidy dataset** where each row represents a single subject???activity pair, and each column contains the average of a selected measurement.

---

## ???? Files in This Project

### **1. run_analysis.R**
The main script that performs all data processing steps:

1. Merges training and test datasets  
2. Extracts only variables containing `mean()` or `std()`  
3. Replaces activity IDs with descriptive names  
4. Cleans variable names to make them readable  
5. Creates a second, independent tidy dataset with the **average of each measurement for each subject and each activity**  
6. Saves the result as `tidy_data.txt`

---

### **2. tidy_data.txt**
The final tidy dataset containing:

- **180 rows** (30 subjects ?? 6 activities)  
- Clean, descriptive variable names  
- Means of selected features grouped by subject and activity  

---

### **3. CodeBook.md**
Explains:

- The raw data files used  
- All cleaning and transformation steps  
- The structure of the final tidy dataset  
- Detailed variable descriptions  

---

## ?????? How to Run the Script

1. Place `run_analysis.R` **in the folder ABOVE** the `UCI HAR Dataset` directory.  
2. Open R or RStudio and set the working directory to this folder.  
3. Run the following command:

```r
source("run_analysis.R")
