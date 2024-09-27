# Software Requirements Specification
for  
<Campus IT support chatbot>  
Version <X.X>  

Prepared by  
**Group Name:** <place your group name here>  
- <name>   <student #>   <e-mail>  
- <name>   <student #>   <e-mail>  
- <name>   <student #>   <e-mail>  
- <name>   <student #>   <e-mail>  
- <name>   <student #>   <e-mail>  

**Instructor:** - [Nabeel Alzahrani](https://www.csusb.edu/profile/alzahran)
**Course:** <place your course name here>  
**Lab Section:** <place your lab section here>  
**Teaching Assistant:** <place your TA’s name here>  
**Date:** <place the date of submission here>  

## Contents
- [Revisions](#revisions)
- [1 Introduction](#1-introduction)
- [2 Overall Description](#2-overall-description)
- [3 Specific Requirements](#3-specific-requirements)
- [4 Other Non-functional Requirements](#4-other-non-functional-requirements)
- [5 Other Requirements](#5-other-requirements)
- [Appendix A – Data Dictionary](#appendix-a--data-dictionary)
- [Appendix B - Group Log](#appendix-b---group-log)

## Revisions
| Version | Primary Author(s) | Description of Version | Date Completed |
|---------|--------------------|------------------------|-----------------|
| Draft Type and Number | Full Name | Information about the revision. This table does not need to be filled in whenever a document is touched, only when the version is being upgraded. | 00/00/00 |

# 1 Introduction
<TO DO: Please provide a brief introduction to your project and a brief overview of what the reader will find in this section.>

### 1.1 Document Purpose
<Identify the product whose software requirements are specified in this document, including the revision or release number. Describe the scope of the product that is covered by this SRS, particularly if this SRS describes only part of the system or a single subsystem.  
TO DO: Write 1-2 paragraphs describing the purpose of this document as explained above.>

### 1.2 Product Scope
<Provide a short description of the software being specified and its purpose, including relevant benefits, objectives, and goals.  
TO DO: 1-2 paragraphs describing the scope of the product. Make sure to describe the benefits associated with the product.>

### 1.3 Intended Audience and Document Overview
<Describe the different types of reader that the document is intended for, such as developers, project managers, marketing staff, users, testers, and documentation writers (In your case it would probably be the “client” and the professor). Describe what the rest of this SRS contains and how it is organized. Suggest a sequence for reading the document, beginning with the overview sections and proceeding through the sections that are most pertinent to each reader type.>

### 1.4 Definitions, Acronyms and Abbreviations
<Define all the terms necessary to properly interpret the SRS, including acronyms and abbreviations. You may wish to build a separate glossary that spans multiple projects or the entire organization, and just include terms specific to a single project in each SRS.  
TO DO: Please provide a list of all abbreviations and acronyms used in this document sorted in alphabetical order.>

### 1.5 Document Conventions
<In general this document follows the IEEE formatting requirements. Use Arial font size 11, or 12 throughout the document for text. Use italics for comments. Document text should be single spaced and maintain the 1” margins found in this template. For Section and Subsection titles please follow the template.  
TO DO: Describe any standards or typographical conventions that were followed when writing this SRS, such as fonts or highlighting that have special significance. Sometimes, it is useful to divide this section to several sections, e.g., Formatting Conventions, Naming Conventions, etc.>

### 1.6 References and Acknowledgments
<List any other documents or Web addresses to which this SRS refers. These may include user interface style guides, contracts, standards, system requirements specifications, use case documents, or a vision and scope document.>

# 2 Overall Description
### 2.1 Product Overview
<Describe the context and origin of the product being specified in this SRS. For example, state whether this product is a follow-on member of a product family, a replacement for certain existing systems, or a new, self-contained product. If the SRS defines a component of a larger system, relate the requirements of the larger system to the functionality of this software and identify interfaces between the two. In this part, make sure to include a simple diagram that shows the major components of the overall system, subsystem interconnections, and external interface. In this section, it is crucial that you will be creative and provide as much information as possible.  
TO DO: Provide at least one paragraph describing product perspective. Provide a general diagram that will illustrate how your product interacts with the environment and in what context it is being used. This is not a formal diagram, but rather something that is used to illustrate the product at a high level.>

### 2.2 Product Functionality
<Summarize the major functions the product must perform or must let the user perform. Details will be provided in Section 3, so only a high-level summary is needed here. These can be at the level given in the project description.>  
**TO DO:** 
1. Provide a bulleted list of all the major functions of the system.

### 2.3 Design and Implementation Constraints
<Describe any items or issues that will limit the options available to the developers. These might include: hardware limitations (timing requirements, memory requirements); interfaces to other applications; specific technologies, tools, and databases to be used; parallel operations; language requirements; communications protocols; security considerations; design conventions or programming standards (for example, if the customer’s organization will be responsible for maintaining the delivered software). You can be creative here to some degree. At a minimum, you need to identify that you must use the COMET method for software design and the UML modeling language. Make sure you provide references for both.>

### 2.4 Assumptions and Dependencies
<List any assumed factors (as opposed to known facts) that could affect the requirements stated in the SRS. These could include third-party or commercial components that you plan to use, issues around the development or operating environment, or constraints. The project could be affected if these assumptions are incorrect, are not shared, or change. Also identify any dependencies the project has on external factors, such as software components that you intend to reuse from another project.  
TO DO: Provide a short list of some major assumptions that might significantly affect your design.>

# 3 Specific Requirements
### 3.1 External Interface Requirements
#### 3.1.1 User Interfaces
<Describe the logical characteristics of each interface between the software product and the users. For your project, you only need to be concerned with the main thermostat (not the mobile app) and can use the graphic from the project description as the basis for your user interface.  
TO DO: Provide the graphic for the thermostat user interface and provide a basic description as to how users will interact (e.g. touch screen, menus, etc.).>

#### 3.1.2 Hardware Interfaces
<Describe the logical and physical characteristics of each interface between the software product and the hardware components of the system. This may include the supported device types, the nature of the data and control interactions between the software and the hardware. You are not required to specify what protocols you will be using to communicate with the hardware, but it will usually be included in this part as well.  
TO DO: Please provide a short description of the different hardware interfaces. This can simply be a list of the devices you must interact with at this point. For sensors, you can assume that each has a basic “read” interface to get the current values. Each sensor in this system uses English units.>

#### 3.1.3 Software Interfaces
<Describe the connections between this product and other specific software products. This will identify the product with which your system must interact and specify the requirements for interoperability.  
TO DO: You may not have any external software with which to interface, but if you do, please provide a brief description of the interface. You can describe how the applications will interact or share data.>

### 3.2 Functional Requirements
<Describe the functional requirements of the software system. Functional requirements describe the interactions between the system and its users or other systems and state what the system should do. Generally, each requirement will represent a piece of functionality that can be traced back to specific user needs. Use the following format for writing functional requirements:  
- **ID**: <Unique Identifier for Requirement>  
- **Description**: <Brief description of the requirement.>  
- **Priority**: <Low, Medium, High.>  
TO DO: Provide at least 5 functional requirements for your system using the format above.>

### 3.3 Use Case Model
<Describe the use case model that identifies and defines the expected interactions between users (or external systems) and the product to accomplish a goal. Use cases represent all possible scenarios that could occur during the operation of the product and identify what the users will do and what the product will do in response.  
TO DO: Provide a list of the use cases that you will implement in your system and provide a brief description of each one.>

# 4 Other Non-functional Requirements
### 4.1 Performance Requirements
<Specify the non-functional requirements that address the performance of the system. This may include response time, throughput, and capacity. Non-functional requirements are often more difficult to quantify than functional requirements, but they are important.  
TO DO: Provide a list of performance requirements, including any data regarding expected response times.>

### 4.2 Safety and Security Requirements
<Identify requirements for the safety and security of the product. This may include disaster recovery, failover, security against malicious attacks, and system recovery.  
TO DO: Provide a list of any specific safety and security requirements for your system.>

### 4.3 Software Quality Attributes
<Describe the expected quality attributes of the software product. This may include usability, reliability, maintainability, portability, and scalability.  
TO DO: Provide a list of quality attributes and provide a description of the importance of each.>

# 5 Other Requirements
<This section contains any requirements that do not fit into the previous sections but are essential to the system's operation or maintenance. You may want to include any business rules, regulations, or constraints that apply to the project.  
TO DO: Provide a list of any additional requirements not covered above.>

# Appendix A – Data Dictionary
<Include a data dictionary that provides definitions of all data elements, including data types, lengths, and possible values.>

# Appendix B - Group Log
<Include a brief group log that records meetings, activities, and milestones related to the project.>
