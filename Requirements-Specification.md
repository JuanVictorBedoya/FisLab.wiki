## REQUIREMENTS SPECIFICATION FOR FISLAB MULTIMEDIA SYSTEM
## V 1.0

## Introduction
In this document is the specification of the complete requirements of the FISLAB device, starting from the definition of a requirement as a characteristic that the system must have or a restriction that must satisfy for which the sea accepted by the client. The specification of the requirements and restrictions is written in terms that the client can understand in order that the communication between the development team and the customer clear and constant sea.

## Purpose
The main objective of this document is to clearly and concisely reflect the needs of the client in terms of the software to be realized. The documentation of these will be useful for the validation and inspection of the construction of the software in each of its stages, ie, this document will be used as a tool for the traceability of requirements. The document is aimed at the client and the development team. Additionally it can also be used by users who use the software and need to define new requirements

## Scope
Fislab is a support system to strengthen the laboratory learning process of Fisca Básica 1 of USFXCH.
The application introduces students to the guided simulations of laboratory experiments of Basic Physics 1 (uniform rectilinear movement, uniformly varied rectilinear motion and free fall), with the possibility of selecting several options and entering the parameters obtaining A simulation of the physical phenomenon with immediate results that can be analyzed and analyzed for your better understanding.

Definitions, Acronyms and Abbreviations
FISLAB Virtual multimedia system of physics laboratory
USFXCH University of San Francisco Xavier de Chuquisaca

## Identification of Stakeholders
In the case of FISLAB the stakeholders are:
Users are defined by the students and teachers of Basic Physics I of USFXCH, who are in charge of evaluating and making use of the system.
Development Team They are defined by the participants in the development of grade work, advisor and guide.

## Requirements of the client
* • The system must be exposed in Spanish language
* • The system must validate that users correctly perform the orders that are exposed to them.
* • The system must, through graphic objects, represent elements used in the laboratory classes.
* • The system must allow the selection of different experiments.
* • The system must allow a new user to be registered
* • The system must be able to obtain a report of the results obtained.
* • The system must allow users to perform self-assessment
* • The system must be portable between operating systems
* • Interface presentation must be correct, display necessary information
* • Interface presentation should avoid overloading information.
* • The operation of the system must be fluid

## Architecture Requirements
The architecture by which it is chosen is: Flux Architecture.
It focuses on creating explicit and understandable data flows, making it easier to keep track of changes in the application state and thus the easiest to find and correct errors.
All interactions within a view call an "action creator" which in turn calls the singleton "dispatcher" which is responsible for issuing an "action" type event to which the "stores" can be subscribed. These "stores" respond to the action and update themselves.
image
![](https://user-images.githubusercontent.com/28373036/29746325-28665748-8aa4-11e7-80db-ccfbc6ff0b37.png)

The flow does not change much when additional stores and views are added. The dispatcher simply sends every action to all the stores in the application and does not know the details of how these stores are updated, each store contains its own business logic. Each store is responsible for the area or domain of the application and will only be updated in response to actions.

## Technologies and programming language
For the project the different technologies and programming language mentioned below were selected.

## Css
Is a graphic design language to define and create the presentation of a structured document written in a markup language. It is widely used to establish the visual design of web pages, and user interfaces written in HTML or XHTML.
## Java Script
Is an interpreted programming language, ECMAScript standard dialect. It is defined as object-oriented, prototype-based, imperative, weakly typed, and dynamic.
## React js
It is an open source JavaScript library, allowing developers to create large web applications that use data that can change over time, without reloading the page. Its goal is to provide speed, simplicity and scalability. React only processes user interfaces in applications.
## Node js
Node.js is a JavaScript execution environment built with the Chrome V8 JavaScript engine. Node.js uses a non-blocking, event-oriented I / O operation model, which makes it light and efficient.
## HTML
What HyperText Markup Language (HyperText Markup Language) means is the most basic building element of a web page and is used to create and visually represent a web page. It determines the content of the web page, but not its functionality.

## Performance requirement

![](https://user-images.githubusercontent.com/28373036/29746338-a18d046e-8aa4-11e7-89a5-13612ef59614.png)

## User Interfaces
For the system it is very important that its interaction with the user guarantees the usability of the product, by fulfilling the characteristics that the user expects. For this, the following components will be used to facilitate compliance with these specifications:

![](https://user-images.githubusercontent.com/28373036/29746343-d555c5a6-8aa4-11e7-81de-ece30c7c7728.png)

## Hardware Requirement
To fully comply with each of the functionalities that the software will perform, it is necessary that it interact with different hardware components, then the necessary interfaces are specified:
* •Processor
Minimum Intel Core 2 Duo 1.6 GHz, which are perfectly compatible with an operating system such as Windows XP, or 7,8,10
* •RAM
A 2GB RAM
* •HDD
500GB
* •Interface for internet connection
Network card or wireless network card

## Software Requirement
For the correct operation of the system requires the use of browsers compatible with opengl, the recommended browsers are the following:
* • Chrome (version 58.0.3029.110 or higher),
* • Mozilla Firefox (version 43.0.1 or higher),
* • Internet Explorer (not Recommended).

## Design Requirement
## Component representation
![](https://user-images.githubusercontent.com/28373036/29746352-35ce4de0-8aa5-11e7-8ded-01c13a48ec70.png)
![](https://user-images.githubusercontent.com/28373036/29746354-655fa5ae-8aa5-11e7-84bc-62c044e53593.png)
![](https://user-images.githubusercontent.com/28373036/29746357-7f5778ec-8aa5-11e7-9c36-5d84368ee060.png)

## Representation of an interface through a Wireframe
![](https://user-images.githubusercontent.com/28373036/29746362-9a70d77c-8aa5-11e7-8309-8b9b6bb22a00.png)

## Functional Requirements
### Registry
1. The system will allow to register new users
### Simulation
2. The system will allow the selection of the different configuration options within the system
3. The system will provide an assistant, who will guide the user through the system
4. The system will allow the input of data, to establish the parameters of the simulation
5. The system will provide introductory information to the physical phenomenon
6. The system will provide information related to the equipment being used in the simulation
7. The system will allow the simulation of the physical phenomenon, through 3D animations, 2D
### Reports
8. The system will save the data obtained from the simulation
9. The system will allow to print the data obtained from the simulation
### Evaluation
10. The system will allow self-evaluation to the user


## Non-Functional Requirements
*Environment: The presentation of information should be done using different tools such as text and images, which capture the student's attention.

*Implementation: The display format must be consistent for all functions that are implemented. An application design should be easy to manage and maintain.

*Performance: The performance of the software depends on the response time you have. The duration of the response time affects the interaction of the user with the application, if it is too long it could lose the attention of the subject studied.

*Availability: The application must be available to any user when they wish or consider it necessary.

*Reliability: The software must guarantee to the user true information, as well as, a correct execution and operation, with low probability of failure.