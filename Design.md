# Design 
## Design Patterns

## Iterator
A Behavioural Pattern that provides a way to access the elements of an aggregate object without exposing its underlying representation.
Within our project, the Iterator pattern is used within our file-handling operation to unzip multiple zipped files and folders.

## UML Diagram

![image](https://github.com/user-attachments/assets/f7809f1c-8ce6-4985-a834-77a9f55f999e)


 
## Factory
A Creational Pattern that simplifies object creation by providing a unified interface through abstract factory classes. Throughout our project concrete factories encapsulate the logic for creating specific AssignmentTest objects, allowing clients to create these objects without dealing with the complexities of instantiation.


### UML Diagram
![image](https://github.com/user-attachments/assets/f722d167-1533-42b3-a36a-a43c0cde620b)


## Facade
A Structural Design Pattern that provides a simple interface to a complex subsystem which contains lots of moving parts. Provide the exact functionality to the client class (App) that is needed to execute the needed operations. In this case, the Facade Class `ApplicationExecutor` handles the entire execution of the extraction, test building, test execution and finally pdf report generation, hiding all needed Object Instantiations and method calls from the App class.
### UML Diagram
![image](https://github.com/user-attachments/assets/8ab60007-bb22-465e-9955-36c21f632913)

## Conformance to SOLID Design Principles
The **SOLID **principles are a set of five design principles in object-oriented programming that help developers create more maintainable, understandable, and flexible software. 

**SOLID **stands for:
* Single Responsibility Principle (SRP)- 
* Open/Closed Principle (OCP)
* Liskov Substitution Principle (LSP)
* Interface Segregation Principle (ISP)
* Dependency Inversion Principle (DIP)

Where it can be found in our code are as follows:
1. SRP- In our code, the public class ApplicationExecutor of the com.grp10 package adheres to this principle as it only has one responsibility- managing the execution flow of extracting student assignments and evaluating them.
##Iterator
* Separates the traversal logic of the collection(zipped files) from the collection's implementation



![](C:\Users\felix\Downloads\ApplicationExecutor_page-0001.jpg)


2. Open/Closed Principle

* The behaviour of an iterator can be easily extended without modifying the existing collection class


3. Liskov Substitution Principle

*The iterator pattern implements a common interface Directory Aggregate, Directory Iterator

4. Interface Segregation Principle

* Our Iterators have a minimalistic interface that focuses on the specific purpose of the traversal(unzipping the file)


5. Dependency Inversion Principle
*File Handler and File Operations Helpers depend on the iterator abstraction rather than the specific details of the files/directories or iterator implementations.




