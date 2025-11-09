===================================================================================================
			Mobile Human Activity Recognition, Version 1.0 (MHAR_v1.0) Dataset
					
===================================================================================================
Authors: S.M. Mohidul Islam, Kamrul Hasan Talukder
Sensor Data Mining Lab
Computer Science and Engineering Discipline
Khulna University, Bangladesh.
Date: 05/07/2025
===================================================================================================
The Dataset is available at: https://github.com/SM-Mohidul-Islam/MHAR_v1.0

1) Experimental Setup
The experiments have been carried out with a group of 2 volunteers within an age bracket of 31-42 years. Each person performed three activities (SITTING, STANDING, WALKING) wearing a smartphone (Walton Primo H10) in the non-dominant Hand. Using its embedded accelerometer, we captured 3-axial acceleration at a constant rate of 200 Hz. The experiments have been recorded to label the data manually. 
Hardware setup: 
3-axis  smartphone acclerometer were used:
– sampling frequency: 200 Hz
– smartphone on the non-dominant hand

Data collection protocol:
Each of the subjects had to follow a protocol, containing 3 different activities. The protocol is
described in: DataCollectionProtocol.pdf.
Furthermore, a list of optional activities to perform was also suggested to the subjects. The list
contained a wide range of everyday and household activities. 
A brief description of all the 3 performed activities can be found in: DescriptionOfActivities.pdf.

2) Activity set  

The activity set is listed in the following:

1: Sitting on the Chair (2 mins) 
2: Standing still (2 mins) 
3: Walking in the Room (2 mins) 

NOTE: In brackets are the duration of the exercises (min).
Note: data labeled with activityID=0 should be discarded in any kind of analysis. This data mainly
covers transient activities between performing different activities, e.g. going from one location to the
next activity's location, or waiting for the preparation of some equipment. Also, different parts of one
subject's recording (in the case when the data collection was aborted for some reason) was put together
during these transient activities .

3) Record details/Data format

For each record it is provided:
======================================
- Timestamp (in second)
- Triaxial acceleration from the accelerometer and its absolute acceleration (in m/s^2)
- Its activity label. 

The meaning of each column is detailed next:
Column 1: Timestamp (in second)
Column 2: acceleration from the Hand sensor (X axis)
Column 3: acceleration from the Hand sensor (Y axis)
Column 4: acceleration from the Hand sensor (Z axis)
Column 5: Absolute acceleration from the Hand sensor
Column 6: Activity Label 
Column 7: Participant ID

*Units: Acceleration (m/s^2)

4) Dataset files
The dataset includes the following files:
=========================================

- 'README.txt'

- 'Sitting.csv': Shows Data about the Sitting activity.

- 'Standing.csv': Shows Data about the Standing activity.

- 'Walking.csv': Shows Data about the Walking activity.


- 'subject1.csv': Shows Data of the Participant 1.

- 'subject2.csv': Shows Data of the Participant 2.


- 'MHAR.csv': Shows Data of the whole dataset.


Notes: 
======
- Each feature vector is a row on the csv file.
- The units used for the accelerations is 'g' (gravity of earth -> 9.80665 m/seg2).



5) Subject Information
-1 male, 1 female
-aged 37 ± 6 years
-BMI  ±  kgm-2
– mainly employees 
– for detailed information on each of the test subjects, see: subjectInformation.pdf
– all subjects have agreed to the usage of recorded data for scientific purposes

Subject ID: 1, Sex: Male, Age (years): 42, Height (cm):, Weight(kg):, Resting HR (bpm):, Max HR (bpm):, Dominant Hand: Right, Mobile in: left hand  
Subject ID: 2, Sex: Female, Age (years): 31, Height (cm):, Weight(kg):, Resting HR (bpm):, Max HR (bpm):, Dominant Hand: Right, Mobile in: left hand  

6) Activities performed by subjects (in seconds)
1-Sitting, Subject 1: 120.02 seconds, Subject 2: 120 seconds, Sum: 240.02 seconds, No. of Subjects: 2
2-Standing,Subject 1: 120 seconds, Subject 2: 120.02 seconds, Sum: 240.02 seconds, No. of Subjects: 2
3-Walking, Subject 1: 120.02 seconds, Subject 2: 120.02 seconds, Sum: 240.04 seonds, No. of Subjects: 2

7) Brief Description of the 3 different performed activities
 

8) Data collection for general activity monitoring


License:
========
Use of this dataset in publications must be acknowledged 

Any commercial use is prohibited.

Note: This dataset is freely available for academic research, there are no (legal or other) constraints on
using the data for scientific purposes. If you want to refer to this dataset in a publication, please acknowledge in the
reference. If you have any questions or suggestions or For more information about this dataset please contact S.M. Mohidul Islam
([mohid]@[cse.ku.ac.bd]). Also, please let us know if you have any publications that uses this
dataset.