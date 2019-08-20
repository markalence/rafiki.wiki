# Welcome to the Rafiki Wiki!

## Project members:
* Noah Savadier
* Daniel Hewlett
* Daniel Yazbek
* Mark Alence 

## Project brief:

A common objective across university faculties is improving engagement between students and their course material. 

The aim of Rafiki is to improve active engagement between students and their course material by providing students with the ability to get the most out of the resources and insights provided by lectures, tutorials and practical sessions through Q/A posting and student discussion forums. The application further closes the gap between students and the assistance they need by allowing for direct communication between students and course facilitators such as tutors and lecturers.  

The Rafiki team believes in everyone achieving the best they can.

## Continuous Integration:
Throughout the development of the Rafiki system, GitHub will be/is the main code repository for the project. Through the implementation of TravisCI and Coveralls, every push and change is built, run, analysed and tested to ensure only clean, functional code with sufficient coverage lies within the repository.

## Structure of application:
The Rafiki system is to be implemented using a distributed Android mobile application created with the Android Studio suite.

## Project Implementation:
### Server/Database
The Rafiki application will heavily utilize the Firebase support package developed by Google for data analytics, database storage and crash support specifically catered for mobile applications. Rafiki will further make use of Google Cloud which allows for scheduling services essential to the application.

## High level documentation:
### Architectural Style: 3-tier

The 3-tier architectural style is well suited for the Rafiki system. Due to the nature of the application, the necessities required include some form of middle-management services (to handle user registration, event handling, database communication, etc) and a real-time database for storing application and user data. A 3-tier style therefore is suitable. 

Furthermore, the 3-tier style overall tends itself to faster performance, a less complex development environment and greater scalability.
 