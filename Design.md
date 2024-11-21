# Design 
## Design Patterns

## Iterator
A Behavioural Pattern that provides a way to access the elements of an aggregate object without exposing its underlying representation.
Within our project, the Iterator pattern is used within our file-handling operation to unzip multiple zipped files and folders.


### UML Diagram

![iterator](https://github.com/user-attachments/assets/897edff0-d0e4-4c6f-8875-97a5cf04d7c8)


 
## Factory
A Creational Pattern that simplifies object creation by providing a unified interface through abstract factory classes. Throughout our project concrete factories encapsulate the logic for creating specific AssignmentTest objects, allowing clients to create these objects without dealing with the complexities of instantiation.


### UML Diagram
![image](https://github.com/user-attachments/assets/163386fb-7228-4397-a552-cf57c24e0177)


## Facade
A Structural Design Pattern that provides a simple interface to a complex subsystem which contains lots of moving parts. Provide the exact functionality to the client class (App) that is needed to execute the needed operations. In this case, the Facade Class `ApplicationExecutor` handles the entire execution of the extraction, test building, test execution and finally pdf report generation, hiding all needed Object Instantiations and method calls from the App class.
### UML Diagram
![image](https://github.com/user-attachments/assets/8ab60007-bb22-465e-9955-36c21f632913)

## Conformance to SOLID Design Principles
