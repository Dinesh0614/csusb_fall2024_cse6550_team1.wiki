# Software Requirements Specification for Campus IT Support Chatbot


## Table of Contents

1. [Introduction](#1-introduction)
2. [Overall Description](#2-overall-description)
3. [Functional Requirements](#3-functional-requirements)
4. [Non-Functional Requirements](#4-non-functional-requirements)
5. [System Models/Diagrams](#5-system-modelsdiagrams)
6. [Validation and Verification](#6-validation-and-verification)
7. [Appendix](#7-appendix)

---

# 1. Introduction
## 1.1 Purpose
The purpose of this document is to define the software requirements for the development of an IT support chatbot for the Campus IT Department. The chatbot will assist users by providing automated responses to IT-related inquiries, improving support efficiency, and reducing manual intervention.

## 1.2 Scope

The IT support chatbot will allow users to ask questions related to IT issues, such as password recovery, software installation, and troubleshooting. The chatbot will assist users with IT-related queries on campus, ensuring efficient and accurate responses. It will be integrated with existing IT systems and will be accessible via the CSE department web server.

## 1.3 Definitions, Acronyms, and Abbreviations

- **SRS**: Software Requirements Specification
- **AI**: Artificial Intelligence
- **FR**: Functional Requirement
- **DoS**: Denial of Service


---

# 2. Overall Description
## 2.1 Product Perspective
The IT support chatbot will function as a web-based service accessible through the Campus IT department’s website. It will interact with an internal knowledge base, extracting relevant information based on user queries. The system will be deployed in a Docker container and hosted on the campus server.

## 2.2 Product Functions
Key functions include:

Answering IT-related questions by retrieving data from the corpus.
Displaying citations with the response for transparency.
Offering users the ability to rate responses as "correct" or "incorrect."
Generating reports on chatbot performance, including question statistics and accuracy.

## 2.3 User Characteristics
2.3 User Characteristics
The system will serve:

End-users: Campus students, faculty, and staff seeking IT support.
Admin users: IT support staff responsible for monitoring chatbot performance, security, and updating the corpus.

## 2.4 Constraints
The chatbot must respond to queries in less than 3 seconds.
The chatbot will operate under limited server resources, which will trigger a rate-limiting policy after 10 queries per minute.

## 2.5 Assumptions and Dependencies
The chatbot will rely on a stable and updated IT corpus.
The system will depend on Docker for containerization, and external APIs (e.g., for generating answers using AI).

---

# 3. Functional Requirements

| ID  | Requirement                                   | Priority |
|-----|-----------------------------------------------|----------|
| FR-1| Chatbot shall respond to queries in less than 3 seconds. | High     |
| FR-2| Chatbot shall provide citations for answers.  | Medium   |
| FR-3| Chatbot shall track user engagement metrics.  | Low      |
| FR-4| Chatbot shall allow users to rate answers (right/wrong). | Medium   |
| FR-5| Chatbot shall generate a 10-statistic report. | High     |

---

# 4. Non-Functional Requirements
- **Performance**: The system must handle 100 concurrent users.
- **Security**: Implement DoS protection.
- **Usability**: Should be simple, intuitive, and similar to modern chatbot interfaces
- **Maintainability**: The codebase should be modular to allow for easy updates and maintenance.
---

# 5. System Models/Diagrams
## 5.1 Use Case Diagram
![Use Case Diagram](link_to_diagram)

## 5.2 Data Flow Diagram
![Data Flow Diagram](link_to_diagram)

---

# 6. Validation and Verification

## 6.1 Testing Methods
- **Performance Testing**: Ensure response times meet specified criteria.
- **Usability Testing**: Conduct user feedback sessions to gather insights on interface and functionality.
- **Security Testing**: Utilize tools like Burp Suite and Zed Attack Proxy to identify and fix vulnerabilities.
![Screenshot 2024-11-22 001429](https://github.com/user-attachments/assets/f5f42146-358b-4701-ac6a-1dc292e51508)

## 6.2 Acceptance Criteria
- All functional requirements must be implemented and verified.
- Response times must consistently meet the 3-second threshold.
- User ratings and engagement metrics must be collected and reported accurately

---

# 7. Appendix
## 7.1 Glossary
- **AI**: Artificial Intelligence
- **FR**: Functional Requirement
- **DoS**: Denial of Service
## 7.2 References

- [GitHub Repository](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1)
- [Project Documentation](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki)
