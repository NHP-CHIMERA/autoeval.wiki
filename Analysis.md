# Analysis
## Major Requirements
1. The system must be simple and easy to use
1. The system must be able to evaluate at least one assignment at a time
1. The system must be able to unzip zipped files
1. The system must return a pdf containing feedback and a grade to the user
1. The system should not take more than 0.05 seconds per assignment evaluation

## Use Cases
### Case 1
Case: Submission of directory 


Actors: Tutor/Grader, Auto Evaluation System.

Assumptions: The directory is accessible to the system, the system has no I/O exceptions.


Description: A tutor provides the directory in which the files to be evaluated exist. The Auto Evaluation System verifies if the directory exists.  If the directory does not exist the System will notify the user, and ask them to provide another directory. If the directory exists and contains at least one zipped assignment, the system will unzip the necessary folder and run the test cases against them. Finally, a pdf will be displayed to the tutor.

### Case 2
Case: Incorrect Directory 

Actors: Tutor/Grader, Auto Evaluation System.

Assumptions: The directory is accessible to the system, the system has no I/O exceptions, the tutor provides an incorrect folder to the system.

Description: A tutor provides the directory for an incorrect assignment folder. If the contents are zipped, they will be unzipped by the auto evaluation system however, an error will be displayed since the files do not align with the grading scheme. The tutor will then be asked to provide another directory.

## Target Students
* Students enrolled in Dr.Phaedra Mohammed's Object Oriented Programming class of 2023