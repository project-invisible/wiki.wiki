# Problem definition
The idea behind the Invisible project was created by Kamalanetra AJ C Hung. 
When we are denied expressing our identity and participating in education we become invisible.
IN_VISIBLE is an interactive, bottom ­up, visualization tool and open mapping prototype that monitors the changing landscape of access, inclusion, and exclusion from public spaces, services and private institutions for transgender communities.
IN_VISIBLE stands for Inclusion and Visibility.
The first mapping will focus on the monitoring of higher education spaces in Germany. The second mapping of the prototype will monitor health care access (start Spring 2020).

Goal of the Project will be to design and build a prototype for the In_Visible Project that
implements a useful and viable first set of data entry, visualization and administration functionality based on a brief contextual design process conducted during the project
provides a robust system architecture and deployment strategy that will be the basis for expansion during the second and possible later phases of the IN_VISIBLE project

# Demarcation
This prototype is a work in progress and builds the foundation for future development and expansion.
Therefore the focus will be on documenting the current progress of development and how to work with what is already implemented. The software architecture will be described in terms of technology, processes and integration to give a perspective on how the software will look like and what is currently implemented.

# Architecture
The following diagram shows the current software landscape with components from frontend, backend, the database and deployment. 
![Software landscape](https://user-images.githubusercontent.com/30317136/78170930-f6350980-7453-11ea-84f4-c0498a3fb131.png)

# User of the system
The system will be mainly used by two user groups which can be divided into subgroups:
* normal web user
  * single user
  * group of users (mapathon)
* admins
  * site / user admins 
  * moderators
  * technical admins

# Security
As the project will be openly accessible as a web page and there are few restrictions for user registration and content creation securing personal information as well as system information security is a major factor in the architecture. 
Therefore the team trusted existing technology and software to ensure encryption and authentication.

The prototype uses a basic authentication via username and password. Further architecture plans to use Spring Security with JWtokens to ensure a more sofisticated authentication process. An out-of-the-box user management solution like [Keycloak](https://www.keycloak.org/) would be also recommended. 
Furthermore the usage of Springs cloud gateway is highly recommended and partly implemented as part of the prototype already. All request against the backend will go through the gateway which will authenticate / authorize (token check) and redirect for a collected watchpoint and gateway for the backend.

# Requirements
Specific requirements for the product will be displayed under the section for Contextual Design and the teams process throughout the method.
