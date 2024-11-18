# Design 
## Design Patterns
## Facade
A Structural Pattern that involves creating a unified interface that abstracts the complexities of the underlying subsystem, allowing clients to interact with the subsystem more easily. Our Facade classes is designed for evaluating student assignments. It streamlines the evaluation process by encapsulating multiple steps, including:
  - Checking if the required files are present
  - Running program-level tests
  - Performing class-level tests for each student's assignment

### UML Diagram

## Iterator
A Behavioural Pattern that provides a way to access the elements of an aggregate object without exposing its underlying representation.
Within our project, the Iterator pattern is used within our file-handling operation to unzip multiple zipped files and folders.


### UML Diagram
![image](https://github.com/user-attachments/assets/1dd39c43-0200-4d10-adcb-1786df16853e)



 
## Factory
A Creational Pattern that simplifies object creation by providing a unified interface through abstract factory classes.Throughout our project concrete factories encapsulate the logic for creating specific AssignmentTest objects, allowing clients to create these objects without dealing with the complexities of instantiation.


### UML Diagram
![image](https://github.com/user-attachments/assets/163386fb-7228-4397-a552-cf57c24e0177)



## Conformance to SOLID Design Principles
## Class Diagram 