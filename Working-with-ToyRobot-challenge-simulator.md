# Input file format
The input file should be in the ASCII text file and commands should be listed in separate lines which will be executed in order. Multiple files are accepted.
The space lines and invalid commands (compare with rule) will be ignored.
Only one and the first command in each line will be executed, and other sequence commands in line will be ignored.

# How to run the application

There is an executable file (ToyRobotSimulator.exe) in the Release folder. Execute the application from the command line. Multiple files will be accepted. If the file placed in the same folder as exe file, mentioning the path is not necessary. 
ToyRobotSimulator.exe <input Filename1> <input Filename2> … <input Filename N>
For building the project, please use the visual studio 2019 and .Net framework 4.5. 

# The application solution structure

## Document folder

This folder contains related documents for the project.

## Sample Test Files folder

The “SampleTestFiles” folder includes some sample test files which are used in the unit test.

## ToyRobot Challenge project

The ToyRobot Challenge class library represents the object-oriented actual Toy Robot challenge objects that are following the OO rules and principles. 

## ToyRobot Simulator Console project

The ToyRobot Simulator console application is responsible for receiving input files and calling the execution function to generate the output data in order sequences. 
	
## Unit tests

The Unit test contains step by step tests of most parts of the project. I tried to validate each unit of the software to make sure it performs as designed and test that the individual parts are working correctly. 
