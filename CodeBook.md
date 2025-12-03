# CodeBook for Human Activity Recognition Using Smartphones ??? Tidy Dataset

This CodeBook describes the variables, data, and transformations used to produce the tidy dataset (`tidy_data.txt`) for the Getting and Cleaning Data course project.

---

## 1. Source of the Data

The dataset was originally collected from experiments carried out with a group of 30 volunteers performing daily activities while wearing a Samsung Galaxy S II smartphone.

Original dataset:
http://archive.ics.uci.edu/ml/datasets/Human+Activity+Recognition+Using+Smartphones

The raw data contains:
- `train/` and `test/` datasets  
- 561-feature vector of accelerometer and gyroscope signals  
- Activity IDs (1???6)  
- Subject identifiers (1???30)

---

## 2. Data Files Used

From the **UCI HAR Dataset** directory:

- `features.txt`: Names of the 561 measurement variables  
- `activity_labels.txt`: Mapping of activity IDs to descriptive names  
- `train/X_train.txt`, `test/X_test.txt`: Measurement values  
- `train/y_train.txt`, `test/y_test.txt`: Activity IDs  
- `train/subject_train.txt`, `test/subject_test.txt`: Subject identifiers  

---

## 3. Transformations Performed (run_analysis.R)

The following steps were executed to create the tidy dataset:

### Step 1: Merge Training and Test Sets  
All training and test data were combined using `rbind()`:

- Measurements ??? merged into `X_all`
- Activity IDs ??? merged into `y_all`
- Subject IDs ??? merged into `subject_all`

These were combined column-wise into a single dataset (`data_all`).

---

### Step 2: Extract Only Mean and Standard Deviation Variables  
From 561 original features, only variables containing:

- `mean()`  
- `std()`  

were selected using:


---

## 4. Variables in tidy_data.txt

### Identifiers

| Variable | Description |
|----------|-------------|
| `subject` | ID of the participant (1???30) |
| `activity` | Name of the performed activity |

### Measurement Variables

All other columns represent the **average** value of the original mean/std signals for each subject & activity.

Examples include:

- `time_BodyAccelerometer_mean_X`
- `time_BodyAccelerometer_std_Y`
- `freq_BodyGyroscope_mean_Z`
- `time_GravityAccelerometer_std_X`
- `freq_BodyAccelerometerJerk_std_Z`

These were all computed as the **mean over each (subject, activity)** group.

---

## 5. Output

The final tidy dataset satisfies the principles of tidy data:

- Each variable has its own column  
- Each observation (subject + activity combination) has its own row  
- Each table contains one type of data  
- Variable names are descriptive & human-readable  

Output file:
