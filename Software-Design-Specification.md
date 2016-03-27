## Document Goal
This document's goal is try to describe the project architecture and the coding conventions to every person who is interested.

### Main Product Features

|   | Main Ability| Description| Risk |  
|---|-------------|------------|------|  
| 1 | Admin signs up | Admin sign up to manage the web app | High |  
| 2 | Senior and junior sign up | Users sign up to use the web app | High |  
| 3 | Admin sign in | Admin will be able to control the data provided |High |  
| 4 | Senior and junior sign in| Students and seniors use the web app functionality | High |  
| 5 | Admin post a new event | Admin can post upcoming events| Low |  
| 6 | Junior and senior tick option to "attend" an event | Use "attending" option | Mid |  
| 7 | Junior searches for seniors by category | juniors can look up for people by cat. like "serving in the army" | Mid |  
| 8 | Facebook Login | Login threw  FaceBook |Low |  
| 9 | Database accessibility | Use database | High |  
| 10| Security | Access of unwanted officials | High |  



Our main Product feature is to create a platform which will manage all the seniors who finished the Ein Prat academy and willing to help the organisation and the freshmans.

## UML Diagrams

### Sequence Diagrams

## Sign Up

![sign up](https://github.com/Bu1ly/Ein-Prat-The-Academy-For-Leadership/blob/master/seqDiags/sign%20up%20seq%20D.jpg?raw=true)

## Sign in

![sign in](https://github.com/Bu1ly/Ein-Prat-The-Academy-For-Leadership/blob/master/seqDiags/Sequence%20D-%20login.jpg?raw=true)

## Create event

![create an event](https://github.com/Bu1ly/Ein-Prat-The-Academy-For-Leadership/blob/master/seqDiags/createEvent%20seq%20D.jpg?raw=true)

##Senior search

![senior search](https://github.com/Bu1ly/Ein-Prat-The-Academy-For-Leadership/blob/master/seqDiags/senior%20search%20seq%20D.jpg?raw=true)

### Deployment Diagrams
![sign in](https://github.com/Bu1ly/Ein-Prat-The-Academy-For-Leadership/blob/master/seqDiags/Deployment%20Diagram.jpg?raw=true)
#### . Web Application  
The site itself which the Client will be able to interact. Including all the logic and GUI.
#### . Server 
The DataBase server from an external site.

### CRC Cards & Class Diagrams

![sign in](https://github.com/Bu1ly/Ein-Prat-The-Academy-For-Leadership/blob/master/seqDiags/Class%20Diagrams.jpg?raw=true)


### Behaviour : Use/Case Diagram

![logo](http://www.uml-diagrams.org/examples/website-admin-top-use-case-diagram.png)

### Persistence
The website will build on WordPress platform, therefor it's DataBase.
Each page, profile and any kind of data will be saved on our DataBase.


### Non-functional Requirements  

* Keep it simple and user friendly.
* User private attributes will be protected by login pass.
* Single instance of database, we decided to use Singlton design pattern.
* Two types of users - we chose "Chain of resp." design pattern for faster and easier creation of objects.


## Related Documentation
- [Risk Management](https://github.com/Bu1ly/classProject/wiki/Inception)
- [user manual](https://github.com/Bu1ly/classProject/wiki/User-Manual)
- [SDS Review Summary](https://github.com/Bu1ly/classProject/wiki/SRS-Review-Summary)