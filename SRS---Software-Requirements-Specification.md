
### SRS Document: 

[Client Requirements](https://drive.google.com/file/d/0B4vpisbK8R6dVlBpR2E4MW5vQjA/view)


## Introduction
### Goal
1. Our first goal is to create a connection between the Ein Prat seniors and the rest of the academy, by "connect" we mean create an interaction between the 2 sides by giving real life advice, participate in different academy activities.
2. Create a "control panel" for Ein Prat academy, where admins will be able to submit new activities for every person related to the academy.

### **Scope**

The application will design in Social Network module.

**Back-End**

*  Sync with Facebook
*  User verification
*  User Registration
* Senior Details System


**_Front-End_**

* Calendar view showing all the scheduled event
* User Signup system
* User Login system
* User profile
* Searching System
* Post massege system
* Creating events system (By Coordinator)


### Glossary

|   | Term| Description| 
|---|------|----------|
| 1 | Senior| Person who graduate the preparatory program.|
| 2 |Joniur | Person who is now in the preparatory program.|
| 3 | Coordinator | Person frow the crew of the organiztaion. |



### Overview

The rest of the document contains:

* Use-Case diagrams

*  Other / Non-functioanl Requirements



# Use Cases

## Actor and Stakeholder Table

|   | Term| Interests| 
|---|------|----------|
| 1 | Senior| System sign up, sign in, post messages, attending to events.|
| 2 |Joniur | System sign up, sign in, post messages, attending to events, searching for seniors.|
| 3 | Coordinator | creating events, posting messages, sign in, sign up. |

## Main Use-case Diagram
![UseCase](https://github.com/Bu1ly/Ein-Prat-The-Academy-For-Leadership/blob/master/Use%20Case.jpg?raw=true)

## User Stories
|   | User Story| Short Description| 
|---|------|----------|
| 1 | Junior| Log in to the web app, looking for upcoming events, look up for a senior for help.|
| 2 |Coordinator| Log in as Coordinator and create a new event.|
| 3 | Senior | Log in to the web app, look for upcoming events and register his special atts.|


## Main Formal Uses

| |scenario 1 - Creating new Profile| 
|-----------|----------------|
| Main Actor| Senior, Junior |
| Goal      | Creating new profile for the website  |
| Level     | System|
| Intres    | **USER**- creating profile with the most relvant deatils. Keep updating in events of the preparatory program see and posting messages. **Coordinator**- gets the most accorate and relevant details about juniur and senior.                          **Preparatory Program** - Creating a big DB the hold the needed details.  |
|Description | When the user enter to "Ein-Prat"'s site, he choose the registartion button, then fill all the required filed, after the mail have been confirmed, the system will creates the new profile.| 
|Triger| The user press the resgstartion button.|
|Prerequisite| The user does not have profile yet. The user entered valid E-Mail address.|
|Success| The user verified his mail by the authorization sent to his E-Mail address.|
|Failure| The user did not complete his regestration process|
|Success Scenario| 1. The user press the regestration button and enter the relevant details.
|| 2.The user press the SignUp Buttun. 
||3. The system check the perfection of the details.
|| 4. The system send a verification to the user mail. 
||5. The user verified his mail.
|| 6. The system creates the new profile|


| |scenario 2 - Editing existent Profile| 
|-----------|----------------|
| Main Actor| Senior, Junior |
| Goal      | Editing existent Profile |
| Level     | System|
| Intres    | **USER**- editing profile with the most relvant deatils. **Coordinator**- gets the most accorate and relevant details about juniur and senior. **Preparatory Program** - Hodlinng a big DB the hold relevant details.|
|Description | When the user enter to "Ein-Prat"'s site, he choose the Sign In button, then he can editing each filled as he want. User also can delete his profile.| 
|Triger| The user identify by maill and password, then press the "Edit Profile" button.|
|Prerequisite| The user have existent profile.|
|Success| The user Press the "Save" buttom and all the filled saved.|
|Failure| The user was unable to edit his profile|
|Success Scenario| 1. The user press the Sing In button and identify by maill and password.
|| 2.The system verified there is such user. 
||3. The user enter his profile.
|| 4. The user press "Edit Profile" button. 
||5. The user change relevant fileds and press save.
|| 6. The system save the fileds.|
             
 

| |scenario 2 -Posting Message| 
|-----------|----------------|
| Main Actor| Senior, Junior |
| Goal      | Editing existent Profile |
| Level     | System|
| Intres    | **USER**- editing profile with the most relvant deatils. **Coordinator**- gets the most accorate and relevant details about juniur and senior. **Preparatory Program** - Hodlinng a big DB the hold relevant details.|
|Description | When the user enter to "Ein-Prat"'s site, he choose the Sign In button, then he can editing each filled as he want. User also can delete his profile.| 
|Triger| The user identify by maill and password, then press the "Edit Profile" button.|
|Prerequisite| The user have existent profile.|
|Success| The user Press the "Save" buttom and all the filled saved.|
|Failure| The user was unable to edit his profile|
|Success Scenario| 1. The user press the Sing In button and identify by maill and password.
|| 2.The system verified there is such user. 
||3. The user enter his profile.
|| 4. The user press "Edit Profile" button. 
||5. The user change relevant fileds and press save.
|| 6. The system save the fileds.|




## Other / Non-functioanl Requirements


### Environmental Requirements
* None at the moment.

### Hardware Requirements
* Device with web accessibility.

### Additional Requirements
* User friendly intrface.
* Social Networking like web.
* Searching tool.
* Facebook sync/log in.
* Event creating/Attending system.
* Messages system.

## User Interface Prototype

The initial interface is based on a custom built html, css and javascript.

## [[SRS-Review-Summary]]