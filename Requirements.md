## Electronic Medical Records Project

Secure Software Development

3/28/2016

Draft 1



Ryan McAfee

Austin Bolstridge

Ben Churchill

Hunter Heeke

Michel Katsilis



























## Revision Log

| Revision | Date | Author | Remarks |
| --- | --- | --- | --- |
| 1.0 | March 28, 2016 | Ryan McAfee | Initial Document |
| 1.1 | March 29, 2016 | Benjamin Churchill | 2.3.4-6 |
| 1.2 | March 29, 2016 | Austin Bolstridge | 2.3.3.2-3 |
| 1.3 | March 29, 2016 | Benjamin Churchill | 2.3.3.14-15 |
| 1.4 | March 29, 2016 | Hunter Heeke | 2.3.3.1 & 2.3.3.10 |
| 1.5 | March 29, 2016 | Benjamin Churchill, Ryan McAfee, Hunter Heeke, Austin Bolstridge | Review  |
| 1.6 | March 31, 2016 | Benjamin Churchill | Use/ Abuse Cases |
| 1.7 | April 1st, 2016 | Ryan McAfee | Finished Writing Required Use Cases |
| 1.8 | April 4th, 2016 | Benjamin Churchill, Ryan McAfee, Hunter Heeke, Austin Bolstridge | Reviewed document and approved first draft for submission |













## Table of Contents

1. Introduction

1.1 Project Overview

2. Specific Requirements

2.1 External Interface Requirements

2.1.1 User Interfaces

2.1.2 Hardware Interfaces

2.1.3 Software Interfaces

2.1.4 Communications Protocols

2.2 Software Product Features

2.3 Software System Attributes

2.3.1 Reliability

2.3.2 Availability

2.3.3 Security

2.3.3.1 Security and Privacy Requirements

2.3.3.2 Quality Gates/ Bug Bars

2.3.3.3 Security and Privacy Risk Assessment

2.3.4 Maintainability

2.3.5 Portability

2.3.6 Performance

2.4 Database Requirements

3. Additional Material

















1.
## Introduction

  1. 1.Project Overview

Electronic Medical Records is a project designed by a group of students in Secure Software Development at UWF Spring 2016. Our group is attempting to create a secure implementation of a local medical records system that stores patient info. We will not be using a database, instead we will be storing the records in a flat file system to ease complexity and other possible security issues involving databases.

1.
## Specific Requirements

  1. 1.External Interface Requirements
    1. 1.1.User Interfaces

The user interfaces will be developed using CLI (Command Line Interface). The CLI interface will prompt the user to make choices using menus. The user will enter a number and press the enter key to submit their choice to interact with the program.

The program will also accept string input in some situations that needs to be validated, verified and handled correctly in order to prevent exploitation.

1.
  1.
    1. 1.2.Hardware Interfaces

- ●●The user's machines will be a standard 64-bit processor with at least a 600x800 resolution monitor.
- ●●A keyboard will also be necessary for use of the software system

1.
  1.
    1. 1.3.Software Interfaces

We will be using a CLI interface.

1.
  1.
    1. 1.4.Communications Protocols

The communication for our application will be self contained on the local system to increase security and simplicity.

We will be using File I/O to interact with stored data within the application.

1.
  1. 2.Software Product Features
    1. 2.2.1.Computerized Provider Order Entry (CPOE) for Medication Orders

| Name | Computerized Provider Order Entry (CPOE) for Medication Orders |
| --- | --- |
| Summary | Physician directly enters medication orders into the system. |
| Preconditions | The software is started, loaded and the user is authenticated. |
| Basic Course of Events |
1. 1.The doctor logs into the system.
2. 2.The doctor accesses the main menu.
3. 3.The doctor chooses: CPOE
4. 4.The doctor enters medication orders for a patient.
5. 5.The doctor goes back to the main menu or logs out of the program.
 |
| Postconditions | The CPOE is accessible from the system even after the doctor has logged out of the system and after they log back in. |

1.
  1.
    1. 2.2.2.Drug Interaction Checks

| Name | Drug Interaction Checks |
| --- | --- |
| Summary | The software will check to see if a drug has a known interaction and provide that feedback to the user of the software. |
| Preconditions | The software is started and loaded. The Physician has input a new prescription drug. |
| Basic Course of Events |
1. 1.The doctor is logged into the system
2. 2.The Doctor opens a patient's record
3. 3.The Doctor chooses to add a prescription drug
4. 4.If the Doctor adds a new drug to a patient that has drugs already
5. 5.The system prompts the doctor to check the drug interactions
6. 6.For each drug, the doctor must verify that there is no interaction
 |
| Postconditions | Patient has been prescribed a drug with no interactions |













1.
  1.
    1. 2.2.3.Maintain Problem List

| Name | Maintain Problem List |
| --- | --- |
| Summary | Maintain an up to date problem list of current and active diagnoses. |
| Preconditions | The software is started, loaded and the user is authenticated. |
| Basic Course of Events |
1. 1.The medical professional logs into the system
2. 2.The medical professional is successfully authenticated
3. 3.The medical professional is directed to the main menu
4. 4.Use chooses view diagnoses.
 |
| Postconditions | The diagnoses were not modified by viewing the information. This ensures integrity of the underlying data storage. |

1.
  1.
    1. 2.2.4.e-Prescribing

| Name | e-Prescribing |
| --- | --- |
| Summary | Doctor uses electronic means to prescribe medication |
| Preconditions | The patient has a condition that warrants the prescription of a medication to treat it. |
| Basic Course of Events |
1. 1.The medical professional logs into the system
2. 2.The medical professional goes to the main menu
3. 3.The medical professional chooses: Electronically prescribe from the main menu
4. 4.The user confirms the prescription
5. 5.The computer files the record and notifies the user
 |
| Postconditions | The prescription is in the medical system and can be accessed by other privileged users. |

















1.
  1.
    1. 2.2.5.Active Medication List

| Name | Active Medication List |
| --- | --- |
| Summary | Maintain active medication list |
| Preconditions | Logged into the system |
| Basic Course of Events |
1. 1.User logged into the system
2. 2.User is directed to the main menu
3. 3.User selects active medication
 |
| Postconditions | The user can see a patient's medication list |



1.
  1.
    1. 2.2.6.Medication Allergy List

| Name | Medication Allergy List |
| --- | --- |
| Summary | Maintain active medication allergy list |
| Preconditions | Doctor is logged into the system |
| Basic Course of Events |
1. 1.Doctor is prompted with main menu
2. 2.Doctor selects Allergy List
3. 3.Doctor enters patient's name
4. 4.Doctor sees patient's allergy list
 |
| Postconditions | Doctor can see the Allergy List |

1.
  1.
    1. 2.2.7.Record Demographics and Patient Personal Information

| Name | Record Demographics and Patient Personal Information |
| --- | --- |
| Summary | Record: Preferred language, Gender, Race, Ethnicity, Date of Birth |
| Preconditions | Doctor or Nurse is logged into the System |
| Basic Course of Events |
1. 1.Doctor or nurse has received the main menu
2. 2.Doctor or nurse selects Demographics
3. 3.Doctor or nurse logs information and chooses save
 |
| Postconditions | Doctor or nurse can edit and view Demographics/ Patient Personal Info |





1.
  1.
    1. 2.2.8.Record Vital Signs

| Name | Record Vital Signs |
| --- | --- |
| Summary | Record: Height, Weight, Blood Pressure, Heart Rate |
| Preconditions | Doctor or Nurse is logged into the System |
| Basic Course of Events |
1. 1.Doctor is on the main menu
2. 2.Doctor chooses Record Vital Signs
3. 3.Doctor inputs into app the vital signs of the patient
 |
| Postconditions | Doctor or nurse can edit and view vital signs of patient,the data persists in storage for later viewing after computer or program restart. |

1.
  1.
    1. 2.2.9.Record Smoking Status

| Name | Record Smoking Status |
| --- | --- |
| Summary | Record Smoking Status of Patient |
| Preconditions | Doctor or Nurse is logged into the System |
| Basic Course of Events |
1. 1.Doctor is on the main menu
2. 2.Doctor chooses Record Smoking Status
3. 3.Doctor inputs/ records the smoking status of the patient
 |
| Postconditions | Doctor or nurse can edit and view smoking status |

1.
  1.
    1. 2.2.10.Clinical Quality Measures

| Name | Clinical Quality Measures |
| --- | --- |
| Summary | Report ambulatory clinical quality measures to CMS |
| Preconditions | Doctor or Nurse is logged into the System |
| Basic Course of Events |
1. 1.Doctor is on the main menu
2. 2.Doctor chooses: Clinical Quality Measures
3. 3.Doctor inputs the the ambulatory clinical quality measures
 |
| Postconditions | Doctor or nurse can edit and view the ambulatory clinical quality measures that are reported to the CMS |





1.
  1.
    1. 2.2.11.Clinical Decision Support Rule

| Name | Clinical Decision Support Rule |
| --- | --- |
| Summary | Implement one clinical decision support rule relevant to specialty or high clinical priority along with the ability to track compliance with that rule |
| Preconditions | Doctor or Nurse is logged into the System |
| Basic Course of Events |
1. 1.Doctor is on the main menu
2. 2.Doctor chooses: Clinical Decision Support Rule
3. 3.Doctor inputs the Clinical Decision Support Rule
 |
| Postconditions | Doctor or nurse can edit and view the Clinical Decision Support Rule |

1.
  1.
    1. 2.2.12.Electronic Copy of Health Information

| Name | Electronic Copy of Health Information |
| --- | --- |
| Summary | Provide patients with an electronic copy of their health information (including diagnostic test results, problem list, medication lists, medication allergies) upon request |
| Preconditions | User is an authorized medical patient |
| Basic Course of Events |
1. 1.Patient selects view medical record from menu
 |
| Postconditions | Patient is able to obtain an electronic copy of the health information |

1.
  1.
    1. 2.2.13.Clinical Summaries

| Name | Clinical Summaries |
| --- | --- |
| Summary | Provide clinical summaries for patients for each office visit. |
| Preconditions | User is a medical patient |
| Basic Course of Events |
1. 1.User arrives at medical office
2. 2.User checks in
3. 3.Clinical summary is printed off
4. 4.Clinical summary is given to the patient
 |
| Postconditions | Patient is given a copy of the clinical summary |









1.
  1.
    1. 2.2.14.Electronic Exchange of Clinical Information

| Name | Electronic Exchange of Clinical Information |
| --- | --- |
| Summary | Exchange key clinical information (for example, problem list, medication list, medication allergies, and diagnostic test results), among providers of care and patient authorized entities electronically.. |
| Preconditions | The underlying protocol for sharing and exchanging clinical information among health care providers is secure. |
| Basic Course of Events |
1. 1.Provider requests medical records from another provider
2. 2.The provider verifies the request
3. 3.The provider returns the requested medical records
 |
| Postconditions | Electronic Medical Records are exchanged between providers |

1.
  1.
    1. 2.2.15.Protected Electronic Health Information

| Name | Protected Electronic Health Information |
| --- | --- |
| Summary | Protect electronic health information created or maintained by the certified EHR technology through the implementation of appropriate technical capabilities. |
| Preconditions | There are EHR to protect |
| Basic Course of Events |
1. 1.Verify the environment the EHR system in in.
2. 2.Verify the system for HIPAA compliance
 |
| Postconditions | Medical Records are protected |



1.
  1.
    1. 2.2.16.Drug Formulary Checks

| Name | Drug Formulary Checks |
| --- | --- |
| Summary | Implement drug formulary checks. |
| Preconditions | The patient has medical coverage and qualifies to have drugs covered under their policy. |
| Basic Course of Events |
1. 1.Doctor/ Nurse Picks: Drug Formulary Checks from menu
2. 2.Doctor inputs the conditions of the patient
3. 3.The system compares the conditions to a diagnosis
4. 4.The system compares the diagnosis to treatment options
5. 5.The system offers all possible medications
6. 6.The system compares the possible medications with the covered medications by the policy.
 |
| Postconditions | Doctor makes a drug recommendation to patient based off of what their policy is most likely to cover and the effectiveness of the medication. |



1.
  1.
    1. 2.2.17.Clinical Lab Test Results

| Name | Clinical Lab Test Results |
| --- | --- |
| Summary | Incorporate clinical lab test results into EHR as structured data.. |
| Preconditions | There are clinical lab test results that need to be logged into an EHR |
| Basic Course of Events |
1. 1.Doctor/ Nurse chooses: Clinical Lab Test Results from menu
2. 2.Doctor/Nurse Inputs the Clinical Lab Test Results
 |
| Postconditions | Doctor/ Nurse is able to add clinical lab test results to the EHR system |



1.
  1.
    1. 2.2.18.Patient List

| Name | Patient List |
| --- | --- |
| Summary | Generate lists of patients by specific conditions to use for quality improvement, reduction of disparities, research, or outreach. |
| Preconditions | The medical practice has patients and the admin user is logged in |
| Basic Course of Events |
1. 1.Doctor/ Nurse chooses: Patient List from Menu
2. 2.Generate a patient list report
3. 3.Display the patient list report to user
 |
| Postconditions | Doctor/ Nurse is able to view the patient list report |

1.
  1.
    1. 2.2.19.Patient Reminders

| Name | Patient Reminders |
| --- | --- |
| Summary | Send reminders to patients per patient preferences |
| Preconditions | The medical practice has patientsThe EHR system is internet connectedThe patient consents to receiving notifications and updates from the EHR system. |
| Basic Course of Events |
1. 1.System runs cron job to send scheduled reminders to patients
2. 2.System sends reminder notification to patient
  |
| Postconditions | Patient receives notification |



1.
  1.
    1. 2.2.20.Patient Education

| Name | Patient Education |
| --- | --- |
| Summary | The patient receives educational materials related to their Diagnosis. |
| Preconditions | The doctor has access to educational materialThe doctor has a patient |
| Basic Course of Events |
1. 1.Doctor chooses Patient Education from the main menu
2. 2.Doctor enters the name of the patient
3. 3.Doctor confirms patient information
4. 4.Doctor selects the information to send to the patient
5. 5.Doctor enters the patient's email address
6. 6.(Optional) Doctor chooses print educational pamplet
7. 7.Doctor clicks send educational material to patient
 |
| Postconditions | Patient receives gets educational material |

1.
  1.
    1. 2.2.21.Medication Reconciliation

| Name | Medical Reconciliation |
| --- | --- |
| Summary | The eligible professional who receives a patient from another setting of care or provider or believes an encounter is relevant should perform medication reconciliation |
| Preconditions | The EHR system is logged in on the main menu |
| Basic Course of Events |
1. 1.The Health professional selects Reconciliation
2. 2.The health professional can perform reconciliation on the patient
 |
| Postconditions | The patient has their past history from other facilities etc. checked |

1.
  1.
    1. 2.2.22.Transition of Care Summary

| Name | Transition of Care Summary |
| --- | --- |
| Summary | The eligible professional who transitions their patient to another setting of care or provider of care or refers their patient to another provider of care should provide summary care record for each transition of care or referral |
| Preconditions | The EHR is logged in to an eligible professional |
| Basic Course of Events |
1. 1.The HP selects summary
2. 2.The HP selects the patient
 |
| Postconditions | The HP can see and print the patients records to the screen for transfer |

1.
  1.
    1. 2.2.23.Immunization Registries Data Submission

| Name | Immunization Registries Data Submission |
| --- | --- |
| Summary | Capability to submit electronic data to immunization registries or immunization information systems and actual submission according to applicable law and practice. |
| Preconditions | The EHR system is logged in to an eligible professional |
| Basic Course of Events |
1. 1.The HP selects Immunization
2. 2.The HP selects the patient
 |
| Postconditions | The HP can view and amend Immunization registration |

1.
  1.
    1. 2.2.24.Syndromic Surveillance Data Submission

| Name | Syndromic Surveillance Data Submission |
| --- | --- |
| Summary | Capability to submit electronic syndromic surveillance data to public health agencies and actual submission to applicable law and practice |
| Preconditions | The EHR is logged in to an eligible professional |
| Basic Course of Events |
1. 1.The HP selects data submission
2. 2.The HP selects the scope of the submission
 |
| Postconditions | THe EHR displays the relevant surveillance Data |

1.
  1. 3.Software System Attributes
    1. 3.1.Reliability

The software must be reliable 99.99% of the time. All operations should be unit tested and guaranteed to work when signed off by the development manager.

1.
  1.
    1. 3.2.Availability

The software should be highly available and fault tolerant to protect against failure and possible downtime and data loss.

The software should have an uptime of 99.99% and the customer will sign a SLA guaranteeing it receives high uptime.

1.
  1.
    1. 3.3.Security
      1. 3.3.1.Security and Privacy Requirements

Abuse Case #1: Secure Login

| Name | Brute Force Login |
| --- | --- |
| Summary | The malicious party makes a brute force attack on the login |
| Event |
1. 1.The Hacker gains access to the system with the EHR
2. 2.The Hacker attempts all permutations of a user's password
 |
| Results | The Hacker Gains Access the EHR |
| Prevention | Time out incorrect logins for 1 hour after 5 incorrect logins to prevent the occurrence of Brute Force user logins or implement two factor authentication. |

Abuse Case#2: Persistent data storage

| Name | Persistent Data Storage |
| --- | --- |
| Summary | The malicious party obtains access to the operating system and has access to the file system and the application data folders. |
| Event |
1. 1.The Hacker gains access to the system with the EHR
2. 2.The Hacker gains access to the EHR data storage
 |
| Results | The Hacker Gains Access the the EHR data storage |
| Prevention | Ensure the network is secure, ensure that the application is running as a non privileged user, ensure computer has latest updates, disable external access to the computer, use a intrusion detection and prevention system like Snort and run a vulnerability scanner using OpenVAS. |



Abuse Case #3: Authentication from menu

| Name | Authentication from menu |
| --- | --- |
| Summary | The malicious party can access private data from the menu |
| Event |
1. 1.Hacker gain access to the system
2. 2.From a menu the Hacker inputs "%s" into the CLI
 |
| Results | The Hacker may view/ modify medical records in the EHR system |
| Prevention | All menu inputs will be checked for special character inputs |

Abuse Case #4: Unauthorized Local Access of Data

| Name | Unauthorized Local Access of Data |
| --- | --- |
| Summary | The malicious party can access private data from the file system since we cannot use encryption by default in the Rosebud VM. |
| Event |
1. 1.Hacker gains access to the file system
2. 2.Hacker runs exploit to gain root permissions
3. 3.Hacker has necessary permissions to view and modify contents of the EHR
4. 4.Hacker has data
 |
| Results | The hacker can access the EHR that's stored on disk. |
| Prevention | Check operating system for updates regularly and make sure that the application is running as a non root, non privileged user. Perform a vulnerability assessment on the environment and on the local computer. |



Abuse Case #5: Compromised User Account - Unauthorized Use of System



| Name | Compromised User Account - Unauthorized Use of System |
| --- | --- |
| Summary | The malicious party can access private data from the file system since we cannot use encryption by default in the Rosebud VM. |
| Event |
1. 1.Hacker obtains username and password of personal who has access to the EHR system
2. 2.Hacker logs into the system as the user
3. 3.Hacker gain access of the system
 |
| Results | The hacker can access the EHR that's stored on disk. |
| Prevention | Check operating system for updates regularly and make sure that the application is running as a non root, non privileged user. Perform a vulnerability assessment on the environment and on the local computer. |

1.
  1.
    1.
      1. 3.3.2.Quality Gates/ Bug Bars
      2. 2.3.3.3.Bug Bars
        1. 2.3.3.3.1.All bugs will use a ranking system from 1-5, with 1 being the lowest, and 5 being the highest. 1 will be low and 5 will be the highest level of bugs. A release will only be considered safe and stable if there are only low bugs, bug level 1-2.
        2. 2.3.3.3.2.Quality Gates

There will be 4 quality gates, each relating to a specific area of the software development process. Progress from one area of software development to another can not proceed unless the gate's requirements have been fulfilled.

1.
  1.
    1.
      1.
        1.
          1. 2.3.3.3.2.1.Phase A (Proceeding from Planning to Design)
            1. 2.3.3.3.2.1.1.Are all planning documents completed and approved by the contractor?
          2. 2.3.3.3.2.2.Phase B (Proceeding from Design to Development)
            1. 2.3.3.3.2.2.1.Does the development team have a clear understanding of the requirements provided by the planning team?
            2. 2.3.3.3.2.2.2.Has the planning team and development team communicated to produce development documents that can be used by the development team?
          3. 2.3.3.3.2.3.Phase C (Proceeding from Development to Deployment)
            1. 2.3.3.3.2.3.1.Has all of the features requested been fulfilled and developed?
            2. 2.3.3.3.2.3.2.Are there any security bugs that are greater than Low?
            3. 2.3.3.3.2.3.3.Are there any non-security bugs of any severity?
            4. 2.3.3.3.2.3.4.Is the client happy with the release candidate?
          4. 2.3.3.3.2.4.Phase D (After Deployment)
            1. 2.3.3.3.2.4.1.Have all the security bugs been fixed?
            2. 2.3.3.3.2.4.2.Have all the non-security bugs been fixed?
            3. 2.3.3.3.2.4.3.If the client has added new features to be implemented, have they been implemented, thoroughly tested for bugs, and released, putting them through the gate progress?
      2. 3.3.4.
#
[ANNOTATION:

BY 'Benjamin Churchill'
ON '2016-04-01T07:40:00'
NOTE: 'I think we should reassess these  risk levels based on our own reasoning (Per Mink's Instructions)']
Security and Privacy Risk Assessment
#
[ANNOTATION:

BY 'Benjamin Churchill'
ON '2016-04-01T07:40:00'
NOTE: 'We need to do these for each of the abuse cases']

      3. 2.3.3.5.Brute Force Login
        1. 2.3.3.5.1.Risk Level: 5/Very High
        2. 2.3.3.5.2.Qualification: A brute force login is definitely possible with modern hardware, we will protect against this possibility by preventing logins for a timeout period to mitigate the chances of unauthorized logins.
      4. 2.3.3.6.Persistent data storage
        1. 2.3.3.6.1.Risk Level: 3/ Medium
        2. 2.3.3.6.2.Qualification: If the data storage is compromised all of the PII can be accessed without proper credentials.
      5. 2.3.3.7.Mis-Authentication From Menu
        1. 2.3.3.7.1.Risk Level: 2/ Low
        2. 2.3.3.7.2.Qualification: If the bad actor can access menus that he/she is not supposed to touch, he can _possibly_ gain information or learn of higher credentials.
      6. 2.3.3.8.Unauthorized access of local data
        1. 2.3.3.8.1.Risk Level: 3/ Medium
        2. 2.3.3.8.2.Qualification: If the bad actor can access the application files, they can see personal information and corrupt user data.
      7. 2.3.3.9.Compromised User Account - Unauthorized access of system
        1. 2.3.3.9.1.Risk Level: 4/ High
        2. 2.3.3.9.2.Qualification: If the bad actor gains access to the system via a compromised account.

1.
  1.
    1. 3.4.Maintainability

The product will be considered "as is", upon delivery.  The Codebase will be modularized effectively by the development team, to allow for future maintenance/ expansion.  Any post-delivery maintenance will be considered on an as needed basis.

1.
  1.
    1. 3.5.Portability

The product will be considered not- portable.  It will only be usable on the system in which it is installed.

1.
  1.
    1. 3.6.Performance

The product will be able to execute any command in a reasonable time frame.  Due to uncertainty of the client system's performance, the standard command execution time for the application will be 5 seconds. The program should execute the commands instantly, and show the output to the user instantly upon receiving. In the event that the command takes perceivable time to execute, a message will appear telling the user that the application is working correctly.

1.
  1. 4.Database Requirements

There will be no database used for this project in order to increase security.

1.
## Additional Material