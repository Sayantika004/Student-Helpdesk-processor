# Student HelpDesk Automation System

An AI-powered student support solution built with **UiPath Studio Web,
UiPath AI Agents, UiPath Apps, and UiPath Maestro BPMN**. The system
processes student email queries, classifies their purpose, retrieves
relevant student information, supports administrative review, and
prepares email responses.

## Overview

The Student HelpDesk Automation System is designed to streamline common
university helpdesk requests. It uses a coordinated workflow of AI
agents and an admin approval application to handle student queries in a
structured way.

The workflow shown in the project connects the following components:

1.  **Student HelpDesk Processor** -- receives and coordinates the
    student helpdesk request.
2.  **Category Classification Agent** -- identifies the main purpose of
    the student's email and assigns a category.
3.  **Data Extraction Agent** -- matches the student's email with the
    connected student database and extracts information relevant to the
    classified query.
4.  **Admin Approval App** -- provides an application step for
    administrative review.
5.  **Query Response Agent** -- prepares the response for the student's
    query.
6.  **Send Email Response** -- sends the generated response to the
    student.

The project also includes a **Mail Response Agent** for generating a
professional email subject and HTML-formatted body using the extracted
information.

## Supported Query Categories

The classification agent is configured to identify these categories:

-   Fee Inquiry
-   Exam Eligibility
-   Attendance Query
-   Certificate Request
-   Hostel Query
-   Library Fine
-   Placement Status
-   Other

## Key Features

-   AI-based classification of student email queries.
-   Extraction of relevant student details from a connected student data
    source.
-   Case-insensitive student email matching.
-   Admin review through a UiPath application.
-   Generation of concise, professional email responses.
-   HTML-formatted email content.
-   Workflow orchestration using UiPath Maestro BPMN.

## Technology Stack

-   **Automation:** UiPath Studio Web
-   **AI:** UiPath AI Agents
-   **Application:** UiPath Apps
-   **Orchestration:** UiPath Maestro BPMN
-   **Email integration:** Configured email/Google Workspace activities
-   **Data source:** Connected student database / knowledge source

## Project Components

  Component                  Responsibility
  -------------------------- -----------------------------------------
  StudentHelpdeskProcessor   Coordinates the helpdesk process
  ClassifyCategoryAgent      Classifies incoming student queries
  DataExtractionAgent        Retrieves relevant student information
  AdminApprovalApp           Supports administrative review
  QueryResponseAgent         Generates a suitable query response
  SendEmailResponse          Sends the response email
  MailResponseAgent          Creates the email subject and HTML body

## Workflow

1.  A student query is received by the helpdesk process.
2.  The classification agent identifies the query category and provides
    a short explanation.
3.  The data extraction agent checks the student's email against the
    connected student database.
4.  Relevant information is extracted for the identified category. If a
    matching student record is not found, the agent returns a not-found
    status; queries requiring further handling can be marked pending.
5.  The request proceeds through the admin approval application.
6.  The response agent prepares an appropriate reply.
7.  The email response component sends the response to the student.

## Getting Started

This repository contains a UiPath solution export (`.uis`) and its
related project resources.

1.  Download or clone this repository.
2.  Open UiPath Studio Web in your UiPath account.
3.  Import the `.uis` solution file, if included in the repository,
    using the supported solution import option.
4.  Review the individual projects and configure the required
    connections and credentials.
5.  Connect the student database or knowledge source used by the Data
    Extraction Agent.
6.  Configure the email integration and verify the sender/recipient
    settings.
7.  Check the Admin Approval App and Maestro process configuration.
8.  Test the workflow with sample student queries before using it.

> **Note:** Access to the required UiPath account, integrations,
> connected data source, and configured permissions may be needed to run
> the complete solution. Do not upload passwords, API keys, access
> tokens, or private student records to a public repository.

## Repository Structure

The solution export includes these project areas:

``` text
StudentHelpdeskProcess/
├── AdminApprovalApp/
├── ClassifyCategoryAgent/
├── Agentic Process/
├── DataExtractionAgent/
├── SendEmailResponse/
├── StudentHelpdeskProcessor/
├── MailResponseAgent/
├── resources/
└── SolutionStorage.json
```

The exact files and folders may vary depending on the exported solution
version.

## Expected Benefits

-   Reduces repetitive manual handling of student emails.
-   Helps route queries to the appropriate category.
-   Retrieves relevant information in a consistent way.
-   Supports administrative review.
-   Makes student communication faster and more structured.

## Future Enhancements

-   Add more student query categories.
-   Provide query status tracking for students and administrators.
-   Add dashboards and reports for helpdesk activity.
-   Integrate additional university systems and communication channels.

## Contributors

Add the names of all project team members here.

## License

This project is developed for educational purposes. Add a suitable
license before permitting reuse or distribution.
