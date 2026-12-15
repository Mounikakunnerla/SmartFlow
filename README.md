# SmartFlow
## Smart Traffic Incident Management System

**Project Documentation**

**Platform:** ServiceNow  
**Application:** SmartFlow  
**Project Type:** Web-Based Traffic Incident Management System  
**Technology:** ServiceNow App Engine Studio, Service Portal, JavaScript, HTML, CSS, GlideRecord, Flow Designer

---

## 1. Abstract

SmartFlow is a web-based Smart Traffic Incident Management System developed on the ServiceNow platform. The primary objective of this application is to simplify and improve the management of traffic-related incidents through a centralized digital platform.

Traditional traffic incident management may involve delays in reporting, communication gaps between departments, and difficulties in tracking incident progress. SmartFlow addresses these challenges by providing a centralized system for incident registration, automatic department assignment, incident tracking, notifications, and dashboard-based monitoring.

The application provides separate access for employees and supervisors. Employees can report incidents, view department-specific incidents, and update incident statuses. Supervisors can monitor incidents across departments and manage incident assignments.

SmartFlow aims to improve coordination, transparency, and efficiency in traffic incident management.

## 2. Introduction

Traffic incidents such as road accidents, road damage, traffic congestion, signal failures, and vehicle breakdowns can affect public safety and transportation efficiency.

Managing these incidents manually can create communication and coordination challenges.

SmartFlow provides a centralized platform where incidents can be reported, assigned to the appropriate department, monitored, and resolved.

The system uses ServiceNow platform capabilities to manage records, automate workflows, and display incident information through dashboards.

## 3. Problem Statement

Traditional traffic incident management systems may face the following challenges:

- Manual incident reporting and tracking.
- Delays in assigning incidents to responsible departments.
- Lack of centralized incident information.
- Difficulty monitoring incident progress.
- Limited communication between departments.
- Lack of real-time visibility for supervisors.

SmartFlow is designed to address these challenges through workflow automation and centralized incident management.

## 4. Project Objectives

1. Develop a centralized traffic incident management application.
2. Provide a user-friendly incident reporting interface.
3. Implement user registration and login.
4. Provide department-based access.
5. Automatically assign incidents to appropriate departments.
6. Enable employees to update incident statuses.
7. Provide supervisors with an overall incident monitoring dashboard.
8. Implement notifications for incident-related updates.
9. Enable incident tracking using unique incident numbers.
10. Monitor incident response and resolution through SLA-related functionality.

## 5. Technologies Used

| Technology | Purpose |
|---|---|
| ServiceNow App Engine Studio | Application development |
| Service Portal | User interface |
| HTML | Page structure |
| CSS | Styling and layout |
| JavaScript | Client-side functionality |
| AngularJS | Service Portal widget interactions |
| GlideRecord | Server-side database operations |
| Business Rules | Server-side automation |
| Record Producers | Incident and registration forms |
| Flow Designer | Workflow automation |
| ServiceNow Tables | Data storage and management |

## 6. System Architecture

SmartFlow follows a platform-based architecture.

### 6.1 Presentation Layer

The presentation layer provides the user interface through ServiceNow Service Portal.

It includes:
- SmartFlow Home Page
- Registration Page
- Login Page
- Report an Incident Page
- Employee Dashboard
- Supervisor Dashboard
- Track Report Page
- Traffic Alerts Page

### 6.2 Application Layer

The application layer handles:
- User registration and login validation.
- Department-based access.
- Incident creation.
- Automatic department assignment.
- Incident status updates.
- Notification generation.
- Dashboard data processing.

### 6.3 Data Layer

The data layer stores application information in ServiceNow tables, including incident records, department access information, user information, and notifications.

## 7. Main Modules

### 7.1 Home Page

The SmartFlow home page provides the main navigation interface.

It includes:
- Home
- Report Incident
- Track Report
- Traffic Alerts
- Report Now

The homepage introduces the system and provides access to its main functionalities.

### 7.2 User Registration

New employees can register through the registration page.

The registration process collects user information such as:
- User ID
- Full Name
- Email
- Phone Number
- Department

The registration information is processed and stored in the ServiceNow user table (`sys_user`). A Business Rule is used to create the corresponding user record and handle duplicate User IDs.

### 7.3 Login and Authentication

SmartFlow provides a custom login interface.

Users log in using their registered User ID and the configured department access credentials.

The system validates the user's registration, department access, and account status before providing access.

Based on the user's department or role:
- Employees are redirected to the Employee Dashboard.
- Supervisors are redirected to the Supervisor Dashboard.

### 7.4 Incident Reporting

Employees or users can report traffic incidents through the Report an Incident form.

The form collects information such as:
- Incident Title
- Incident Type
- Severity
- Location
- Description
- Reported By

After submission:
1. The incident record is created.
2. A unique incident number is generated.
3. The incident is stored in the custom incident table.
4. The incident is made available for department assignment and tracking.

### 7.5 Automatic Department Assignment

SmartFlow assigns incidents to the appropriate department based on the incident category.

| Incident Type | Responsible Department |
|---|---|
| Accident | SmartFlow Traffic Police |
| Road Damage / Pothole | SmartFlow Road Maintenance |
| Traffic Congestion | SmartFlow Traffic Control |
| Signal Failure | SmartFlow Signal Maintenance |
| Vehicle Breakdown | SmartFlow Road Assistance |
| Other | SmartFlow Supervisor |

This process helps reduce manual assignment effort and improves department coordination.

### 7.6 Employee Dashboard

The Employee Dashboard provides department-specific incident information.

Features include:
- Total incidents.
- Active incidents.
- Pending incidents.
- Completed or resolved incidents.
- Department-specific incident records.
- Incident location information.
- Incident status update functionality.
- Notifications.

Employees can update the progress of assigned incidents using the available status actions.

### 7.7 Supervisor Dashboard

The Supervisor Dashboard provides an overall view of traffic incidents across departments.

Features include:
- Overall incident monitoring.
- Department-wise incident visibility.
- Incident status monitoring.
- Incident reassignment.
- Monitoring employee and department activity.

The supervisor can review incidents and coordinate their assignment to appropriate departments.

### 7.8 Incident Tracking

Users can track an incident using its unique incident number.

The tracking functionality displays the available incident information and its current status.

The configured incident statuses include:
- Pending
- Reached
- Resolved

This helps users understand the progress of reported incidents.

### 7.9 Notification Management

SmartFlow includes a notification mechanism for incident-related communication.

Notifications can be associated with:
- Incident creation.
- Department assignment.
- Incident status updates.
- Supervisor-related updates.

The custom notification table stores notification information, including recipient, message, read status, event type, and related incident.

### 7.10 SLA Monitoring and Escalation

SmartFlow includes SLA-related incident monitoring functionality.

The project uses a 30-minute response monitoring target for escalation-related handling. This helps supervisors identify incidents that require additional attention.

The exact SLA start, stop, and escalation conditions should be documented according to the configured ServiceNow implementation.

## 8. Database Design

SmartFlow uses custom ServiceNow tables and the standard `sys_user` and `sys_user_group` tables.

### 8.1 Main Custom Tables

**1. Incident Table**

Technical name: `x_snc_smartflow_incident`

Purpose: Stores traffic incident information.

Important fields include:
- Number
- Title
- Description
- Incident Type
- Severity
- Priority
- Status
- Active
- Reported By
- Report Source
- Location
- Reported Time
- Assignment Group
- Is Duplicate

**2. Department Access Table**

Technical name: `x_snc_smartflow_department_access`

Purpose: Stores department access configuration.

Fields:
- Department
- Password
- Active

**3. Notification Table**

Technical name: `x_snc_smartflow_notifications`

Purpose: Stores notifications related to incidents and users.

Fields:
- Recipient
- Read
- Message
- Event Type
- Incident
- Created Date

### 8.2 Other Application Tables

The application contains eight custom SmartFlow tables in total. The remaining table names, fields, and relationships should be documented from the final ServiceNow table definitions to ensure the database design is accurate.

### 8.3 Standard ServiceNow Tables

**sys_user:** Stores registered user information.

**sys_user_group:** Stores department and supervisor groups.

## 9. Department Structure

SmartFlow uses the following department groups:

1. SmartFlow Supervisor
2. SmartFlow Traffic Police
3. SmartFlow Road Maintenance
4. SmartFlow Traffic Control
5. SmartFlow Signal Maintenance
6. SmartFlow Road Assistance

These groups support department-based incident management and access control.

## 10. Workflow and Business Logic

The overall incident management process is:

1. A user registers in SmartFlow.
2. The registration information is stored in ServiceNow.
3. The user logs in through the custom login page.
4. The system validates the user's access.
5. The user opens the incident reporting form.
6. The user submits the incident details.
7. A new incident record is created.
8. The incident is assigned to the responsible department based on its category.
9. The assigned department reviews and updates the incident.
10. Notifications communicate relevant incident updates.
11. The supervisor monitors the incident progress.
12. The incident is marked as resolved after completion.

## 11. Security and Access Management

SmartFlow separates employee and supervisor access.

Employee access:
- View department-related incidents.
- Update assigned incident progress.
- View relevant notifications.

Supervisor access:
- Monitor incidents across departments.
- Review incident assignments.
- Reassign incidents where required.
- Monitor overall incident progress.

The department access configuration is used by the custom demonstration login mechanism.

**Production security consideration:** The demonstration login mechanism should be replaced with ServiceNow's native authentication, roles, ACLs, and secure credential handling before real-world deployment. Plain-text shared department passwords should not be used in production.

## 12. Testing

The following test scenarios can be used to validate the application.

| Test Scenario | Expected Result |
|---|---|
| New user registration | User record is created |
| Duplicate User ID | Duplicate registration is rejected |
| Valid employee login | Employee Dashboard opens |
| Valid supervisor login | Supervisor Dashboard opens |
| Invalid login details | Access is rejected |
| Incident submission | Incident record is created |
| Accident assignment | Traffic Police group is assigned |
| Road damage assignment | Road Maintenance group is assigned |
| Congestion assignment | Traffic Control group is assigned |
| Signal failure assignment | Signal Maintenance group is assigned |
| Vehicle breakdown assignment | Road Assistance group is assigned |
| Incident status update | Updated status is displayed |
| Incident tracking | Incident details are retrieved |
| Supervisor monitoring | Incidents across departments are visible |
| Notification generation | Relevant notification is stored |

## 13. Advantages

- Centralized incident management.
- Faster incident assignment.
- Improved department coordination.
- Easy incident tracking.
- Department-based dashboards.
- Better supervisor visibility.
- Reduced manual work.
- Structured incident status monitoring.
- Extensible ServiceNow-based architecture.

## 14. Limitations

- The current application is designed as a demonstration project.
- Department-based demonstration credentials are not suitable for production authentication.
- Real-time external traffic sensor integration is not included unless separately configured.
- Live emergency-service integration is outside the current implementation scope.
- AI-based incident classification should be considered a separate enhancement unless an active and tested AI skill is integrated.

## 15. Future Enhancements

The following features can be considered for future development:

1. Integration with live traffic data sources.
2. Map-based incident visualization using live location services.
3. AI-based incident classification and department recommendations.
4. Mobile application support.
5. SMS and email notification integration.
6. Advanced SLA analytics and reporting.
7. Predictive traffic incident analysis.
8. Integration with emergency response services.
9. Enhanced role-based security using native ServiceNow authentication and ACLs.

## 16. Conclusion

SmartFlow provides a centralized and structured approach to traffic incident management using the ServiceNow platform.

The application brings together user registration, incident reporting, automatic department assignment, employee dashboards, supervisor monitoring, notifications, and incident tracking.

By automating important incident management activities, SmartFlow aims to improve coordination between departments and provide better visibility into incident progress.

The project demonstrates how ServiceNow application development, workflow automation, database management, and portal customization can be combined to develop a practical real-world management solution.

## 17. Project Outcome

The SmartFlow project demonstrates the development of a complete traffic incident management application with separate employee and supervisor experiences.

It provides a structured workflow from incident reporting to department assignment, progress updates, and resolution monitoring.

**Project Name:** SmartFlow – Smart Traffic Incident Management System  
**Platform:** ServiceNow  
**Demonstration Video Link:** https://drive.google.com/file/d/1eKAFangCbSYxTLi-noIL5aItCruZh4Lm/view?usp=drivesdk

