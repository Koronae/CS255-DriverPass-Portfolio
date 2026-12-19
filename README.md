# DriverPass System Analysis and Design

This portfolio contains the business requirements and system design documents developed for DriverPass in CS 255.

## Portfolio Documents

- [Business Requirements Document](DriverPass_Business_Requirements_Document_Expanded.docx) — Project One
- [System Design Document](DriverPass_System_Design_Document.docx) — Project Two

## Project Reflection

### Briefly summarize the DriverPass project. Who was the client? What type of system did they want you to design?

DriverPass is a driver training business whose owner, Liam, wanted to help students prepare for their DMV driving tests. The client needed a web-based system that would support student registration, training packages, online practice tests, and scheduling two-hour driving lessons. It also needed to give staff access to the records and reports relevant to their roles.

### What did you do particularly well?

I think I did particularly well translating the interview into specific requirements and connecting those requirements to the design. For example, the lesson scheduling diagrams account for both driver and vehicle availability and show what happens when a requested time is unavailable. I also included a way to track who created, canceled, or last modified a reservation, which addresses the owner's need to review activity when something goes wrong.

### If you could choose one part of your work on these documents to revise, what would you pick? How would you improve it?

I would revise the lesson scheduling requirements to define how cancellations and rescheduling should work. The documents identify the need to check availability and offer other times, but the interview did not specify cancellation windows or how to handle conflicting changes. I would confirm those rules with DriverPass and then update the requirements and activity diagram to show how the system should respond in each case.

### How did you interpret the user’s needs and implement them into your system design? Why is it so important to consider the user’s needs when designing?

I reviewed the interview for each user's tasks and translated them into requirements and UML diagrams. Students need to book lessons and review practice test results, while the secretary needs to schedule lessons for callers. The owner needs activity reports, and the IT officer needs controls for resetting and blocking accounts. Considering these differences helps make the system useful for each role and limits access to information and actions that role does not need.

### How do you approach designing software? What techniques or strategies would you use in the future to analyze and design a system?

I start by identifying the people involved, the information they use, and the steps they follow. I use requirements to define what the system should do, activity diagrams to examine decisions and alternate paths, sequence diagrams to show how components exchange information, and class diagrams to organize the data. In future projects, I would walk through both the usual workflow and cases such as unavailable resources with the client, then trace agreed changes back to the requirements and diagrams.
