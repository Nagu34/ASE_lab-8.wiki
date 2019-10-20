#              Advance Software Engineering, Course 5551 Lab Assignment 6
                                      
> ### NagaBabu Chilkuri(class id = 4) 

> ### Bharani Yellanki(class id = 27)

## Introduction :

### Objectives:

* Should include both a wiki link and a 2-minute video link about the work done
* Understand the use case. 
 * Perform User Authentication with Email and Password using the JWT token. 
 * No Database is required.
* UI is needed. 


## Implementation.

### Step-1 :

## Installation.

1. Installation of Node Js with the command ` brew install node.`

1. Install Express with the command ` npm install express --save.`

1. Install jsonwebtoken with command `npm intall express jsonwebtoken.`

  Using npm:

     $ `npm intall nodemon`

##Requirements:

* Webstorm
* Angular
* Html/CSS
* JWT
* Express 

### Step-2:

Start an Angular project and then start installing required node modules into the project and import into the javascript file and also setup nodejs for porting:

`const app = express();`

` const jwt= require(‘jsonwebtoken’);`

`const cors = require(‘cors’);`

![](https://github.com/Nagu34/ASE_lab-8/blob/master/Screen%20Shot%202019-10-18%20at%208.03.15%20PM.png)
# Contributions:
 We both contributed equally and performed all CRUD operations individually.

### Step-3:

Create two angular components:

`ng g c login`

`ng g c home`

>logincomponent.ts

![](https://github.com/Nagu34/ASE_lab-8/blob/master/Screen%20Shot%202019-10-18%20at%208.03.32%20PM.png)

>homecomponent.ts

![](https://github.com/Nagu34/ASE_lab-8/blob/master/Screen%20Shot%202019-10-18%20at%208.03.42%20PM.png)

### Step-4:
Here, from login component.ts the username and password request is sent to the server for authentication and then it stores the information in local storage.

![](https://github.com/Nagu34/ASE_lab-8/blob/master/Screen%20Shot%202019-10-18%20at%208.04.25%20PM.png)

### Step-5:
Here, from app.js which handles authentication and creation of JWT token. it gets a request from login component for verification and then it gives a response back when user requests for details of that token information.
 
![](https://github.com/Nagu34/ASE_lab-8/blob/master/Screen%20Shot%202019-10-18%20at%208.04.59%20PM.png)

![](https://github.com/Nagu34/ASE_lab-8/blob/master/Screen%20Shot%202019-10-18%20at%208.05.08%20PM.png)

### Sample output:

![](https://github.com/Nagu34/ASE_lab-8/blob/master/Screen%20Shot%202019-10-18%20at%208.04.50%20PM.png)

### Team Contribution:

### Nagababu Chilukuri

* Implemented the creation of JWT token and login and home page components.
* Created wiki page report and lab submission. 

### Bharani Yellanki

* Implemented the localStorage information.
* Contributed fro wiki page and lab submission.

# Conclusion.
We successfully implemented token-based authentication JWT as part of assignment.

