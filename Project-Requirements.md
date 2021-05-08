# Glossary 
* **Subscription**:  Users who sign up and login to app
* **Applicants to an event**: Users who want to be participants to an event as players thus they apply to the event post. They may or may not be chosen as participants to the event by the event creator.
* **Event Creator**: User that creates sports events on the application so that users can apply to that event.
* **Event**: An amateur sport incident, created on the platform by an event-creator that has a specified time&location
* **Spectator**: Users that don't play in events but like to participate as a spectator and follow events, receive notifications and
recommendations from the system.<br/>
* **Badge**: An emblem received by users from other users, system or event creator.
* **Notification**: Remarks/messages about the application that users receive automatically. They can happen when the user is both in or out of the application. 
* **Recommendation**: User is recommended about events, users and sports equipments by the system according to the information that the user provided. Recommendations are made to users according to their interests.
* **Blocking**: When a user blocks another user, he/she doesn't see the posts or the events that the other user participates or creates.
* **Report**: Users are able to report posts or other users when they post or write inappropriately. System administrators may punish these accounts.
* **Follow**: A user can follow another users to be informed of the events they create.
* **Encrypted**: Encryption is the process of encoding information. This process converts the original representation of the information, known as plaintext, into an alternative form known as ciphertext.
* **SSL**: is Secure Sockets Layer which is a protocol for establishing authenticated and encrypted links between networked computers.
* **Direct message**: Private message channel or private communication channel between users.
* **GDPR**: is General Data Protection Regulation which is a regulation in EU law on data protection and privacy in the European Union and the European Economic Area.
* **KVKK**: The Turkish Data Protection Authority is a government organization in Turkey which provides the protection of personal data and works.
* **SHA**: is Secure Hash Algorithm which is a cryptographic hash function which takes an input and produces a 160-bit (20-byte) hash value.  
* **W3C Activity Stream**: A paradigm to display recent activity in a context (ex: UI paradigm)
* **Profile page**: A page accessible to the public, which provides personal information about the user.

# 1.Functional Requirements

## 1.1.User Requirements

### 1.1.1 User profile <br>

- ***1.1.1.1*** Users shall have a profile page. <br>
- ***1.1.1.2*** Users shall be able to make selected information private or public. These information are all informations other than username. <br>
- ***1.1.1.3*** Users shall be able to add profile picture. <br>
- **1.1.1.4** There is a default profile picture. <br>
- ***1.1.1.5*** Users shall be able to show or hide badges that other users sent to them. <br>
- ***1.1.1.6*** Users shall be able to show their interested sports. <br>
- **1.1.1.7** Users shall be able to add/modify their skill levels in sports that they are interested in.<br>
- ***1.1.1.8*** Users shall be able to show the events they previously joined. <br>
- ***1.1.1.9*** Users who created an event before shall be able to show the events they previously created. <br>
- ***1.1.1.10*** Users shall be able to change the informations given at sign in. <br>
- ***1.1.1.11*** Coming events the user created or will be participated shall be seen on the profile page. <br>
- **1.1.1.12** Users shall be able to show their nationality/country/location information.<br/>

### 1.1.2 Users <br>

- ***1.1.2.1*** User shall sign up to the system. <br>
- **1.1.2.2** All users including the user that created the event shall be able to participate in events.<br>
- **1.1.2.3** Users shall receive badges.<br/>
    - **1.1.2.3.1** Users that participate in events shall be able to receive badges from event creators.<br/>
    - **1.1.2.3.2** Users shall be able to receive badges from the system after participating number of events.<br/>
    - **1.1.2.3.3** Users shall be able to receive badges from other users that participated in the same event.<br/>
- **1.1.2.4** Users shall be able to select badges from the options that system provides.<br>
- ***1.1.2.5*** Users shall discover potential sport events of interest. <br>
    - ***1.1.2.5.1*** This discovery shall be done by stating the type of the event, the type of sports, time of the event and location that are specified by the user. <br>
    - ***1.1.2.5.2*** Users shall be able to do such discoveries with the information that is stated in 1.1.2.5.1 directly by searching the keywords and/or indirectly by the system recommendations. <br>
- ***1.1.2.6*** Users shall be able to discover other users. This shall be done by a recommendation from the system or the user itself by viewing the participant list of the event that they participate.. <br>
- **1.1.2.7** Users shall be able to search sports equipments. 
- **1.1.2.8** Users shall be able to post the link to a sports equipment which is useful/ has a good price etc. so that other users may benefit from them.
- ***1.1.2.9*** Users shall receive notifications and recommendations to events, other users, sports gears, tools, merchandise according to their interests that they provide to the system. <br>
- ***1.1.2.10*** Users can customize the notifications. <br>
- ***1.1.2.11*** Users shall be able to tag any item with semantic tags (from Wikidata). <br>
- ***1.1.2.12*** Users shall be able to see the limit to the number of people that can participate in an event, name of the event, types of participants, equipment required for an event, day-time, detailed location information, rules, skill requirement, status, badges that might be given at the end of the event and description of an event. Event creators can edit these information.<br>
- ***1.1.2.13*** Users shall be able to communicate through posts.<br/>
- ***1.1.2.14*** When there are sufficient numbers of interested users for their events, event creators shall choose among the applicants as participants of the event. Event creator shall be free to choose between the candidates. <br>
- ***1.1.2.15*** When an event is being created, event creator shall choose among the types of events, if there is no such event recognized by the system, event creator shall describe the type of the event in terms of its characteristics. <br>
- ***1.1.2.16*** Event creators shall be able to see users near the location of the event they created. <br>
- **1.1.2.17** Event creators shall be able to see the analytics of the event they created: Average age, distance, skill level, event count per year and event count per lifetime of the participants shall be shown.<br>
- **1.1.2.18** Users shall be able to block other users. <br/>
- **1.1.2.19** Users shall be able to report posts and other users.<br/>
- **1.1.2.20** Users shall be able to follow each other so that they shall be able to hear about the events created by them.<br/>
- **1.1.2.21** User shall feedback other users' skill levels and according to these feedbacks skill levels may increase or decrease.
- **1.1.2.22** Admin shall be able to delete comments. <br/>
- **1.1.2.23** Admin shall be able to delete posts. <br/>
- **1.1.2.24** Admin shall be able to ban a user who violate rules. <br/>
- **1.1.2.25** Admin shall be able to remove ban of a user. <br/>
- **1.1.2.26** Admin shall be able to review report. <br/>

### 1.1.3 Sign Up <br>

- ***1.1.3.1*** Users shall input their name, surname, email, username and password. 
- ***1.1.3.2*** Users shall accept the terms & conditions.
- ***1.1.3.3*** After successful sign up, users shall be able to provide detailed information such as age, gender, location, favourite sports etc. on their profile page.


### 1.1.4 Sign In <br>

- ***1.1.4.1*** Users shall be able to sign in with their username (or email) and password.
- ***1.1.4.2*** There shall be an option for forgotten passwords. User could change the password in such a case.
- ***1.1.4.3*** There shall be a “remember me” option on the sign in page.


## 1.2.System Requirements <br>

### 1.2.1 Authentication <br>

***1.2.1.1* *Sign Up*** <br>

- ***1.2.1.1.1*** Sign up shall require the user to enter their e-mail address, name and surname. <br>
- ***1.2.1.1.2*** E-mail shall be verified via a code. <br>
- ***1.2.1.1.3*** After successful sign up, the system shall go on the next step that the user specifies a password, a username and agrees the terms & conditions contracts. <br>
- ***1.2.1.1.4*** The username shall be at least 4 characters long and containing only alphanumeric characters. <br>
- ***1.2.1.1.5*** The username shall be non-taken <br>
- ***1.2.1.1.6*** Password shall be at least 6 characters long, containing at least one number and one letter and containing only alphanumeric characters. <br>
- ***1.2.1.1.7*** Password shall be asked twice <br>
- ***1.2.1.1.8*** After registration steps are completed, users shall enter multiple kinds of sports they are interested in and their skill levels in those sports. <br>

***1.2.1.2*** ***Sign In*** <br>
- ***1.2.1.2.1*** Sign In shall require a e-mail or username and password. 
- ***1.2.1.2.2*** System shall block users who entered password wrong 3 consecutive times and shall ask the user to reset their password using their verified e-mail address.
- ***1.2.1.2.3*** System shall provide reset password functionality using the verified e-mail address

### 1.2.2 Sports Constraints <br>

- ***1.2.2.1*** The system shall support different kinds of amateur spots. <br>
- ***1.2.2.2*** Each sport shall have some specifications, which are: <br>
    - ***1.2.2.2.1*** number of people who can participate (can be limitless) <br>
    - ***1.2.2.2.2*** general rules <br>
    - ***1.2.2.2.3*** equipment requirement <br>
    - ***1.2.2.2.4*** special location requirement <br>

### 1.2.3 Event posts <br>

- ***1.2.3.1.1*** Events shall be discoverable by users that are of their interests and that are nearby. <br>
- ***1.2.3.1.2*** Events shall be applicable by users that satisfy the skill set constraint. <br>
- ***1.2.3.1.3*** Events shall be shown to the users via the search functionality.<br>
- ***1.2.3.1.4*** The following information about the event shall be shown: <br>
    - ***1.2.3.1.4.1*** event’s date and time <br>
    - ***1.2.3.1.4.2*** location <br>
    - ***1.2.3.1.4.3*** sport type <br>
    - ***1.2.3.1.4.4*** skill level requirement <br>
    - ***1.2.3.1.4.5*** quota of the sport <br>
    - ***1.2.3.1.4.6*** participant count <br>
    - ***1.2.3.1.4.7*** status (upcoming, live or passed / full or open to application) <br>
    - ***1.2.3.1.4.8*** name of the event <br>
    - ***1.2.3.1.4.9*** comment section <br>
    - **1.2.3.1.4.10** required equipment<br>
    - **1.2.3.1.4.11** rules<br>
    - **1.2.3.1.4.12** badges that might be given at the end of the event<br>
    - **1.2.3.1.4.13** description of the event<br>
- ***1.2.3.1.5*** Event shall be postponed if necessary participant count could not be satisfied.<br>
- **1.2.3.1.6** There shall be section on the event posts where users can interact via commenting.<br>
- **1.2.3.1.7** If an event is requested to be repeated for consequent weeks on the same day of the week and hour, while the event is being created there shall be an option for such repetition that a user might create multiples of the same event simultaneously.<br>
- **1.2.3.1.8** If there is no default type in the system for an event that a user wants to create, there shall be an "other" option as the type of the sport.<br>

### **1.2.4 Sports equipment posts**

- **1.2.4.1** In the sports equipment posts, there shall be a section to write the types of sports whose equipments are offered, description of the sports equipments and why they are suggested.<br>
- **1.2.4.2** In the posts about sports equipments, there shall be a place to put a link to a site where the sport equipment can be found. When the link is clicked, a new page to the site shall open.
- **1.2.4.3** In the posts about sports equipments, there shall be a place to specify the location of the shop if the shop is not only online and also has a store.
- **1.2.4.4** In the posts about sports equipments, there shall be comment section where users are able to ask questions about the post.

### 1.2.5 Search

***1.2.5.1*** ***Game/Event*** <br>

- **1.2.5.1.1** The system shall allow users to be able to search for events according to a name, location or type of an event. <br>
- **1.2.5.1.2** Event search can be done by typing the keywords on a search bar or finding events near a location on a map like structure.<br>
- **1.2.5.1.3** Event feed shall be filterable according to the specifications stated in date, location, game rate, incomplete number of participants in event. <br>
- **1.2.5.1.4** Default feed sorting shall be changeable by the user to different options (such as but not limited to: newest event, nearest location, nearest date or increasing fee). <br>
- **1.2.5.1.5** When user wants to filter the event posts near a location, he/she shall be able to change the radius of the location circle so that events in the circle are presented. 

**1.2.5.2 Sports equipments**

- **1.2.5.2.1** On the page to discover user posts about sports equipments, posts shall be searched according to the type of sports, location information that is stated in the post.
- **1.2.5.2.2** Location information shall not be mandatory but type of the sports shall be mandatory for equipment posts. 
- **1.2.5.2.3** Posts that don't have location information shall not be listed when user filters the results according to a location.
- **1.2.5.2.4** When user wants to filter the sport equipment posts near a location, he/she shall be able to change the radius of the location circle so that events in the circle are presented. 

### 1.2.6 Recommendation <br>

***1.2.6.2 By Systems*** <br>

- ***1.2.6.2.1*** System shall recommend related events, other users, sports gears, tools, merchandise to users automatically according to a users’ interests. <br>

### 1.2.7 Notifications <br>

- ***1.2.7.1*** People who are selected and not selected for an event shall be notified by the event creator. <br>
- ***1.2.7.2*** People shall be notified about system recommendation (events, people, sports related content) <br>
- ***1.2.7.3*** Users shall be able to customize the type of notifications they will receive. <br>
- **1.2.7.4** When a user's request to participate in an event is accepted or rejected by the event creator, system shall send a notification to these users.<br>

### 1.2.8 Location Services <br>

- ***1.2.8.1*** Users shall be able to see sports events near a specified region by searching. <br>
- ***1.2.8.2*** Event creators specify whether the events take in a special place and the system shall highlight these places. <br>

### 1.2.9 Badges
- **1.2.9.1** System shall provide a number of badge options that users are able to choose one of them and semantically tag them.<br>

# 2.Non-Functional Requirements <br>

## 2.1. Security <br>

- ***2.1.1*** Passwords shall be encrypted.? <br>
- ***2.1.2*** Users should be sent a verification mail when they want to change their passwords. Until the users click the link in the mail, their passwords should not be changed.? <br>
- ***2.1.3*** The website interactions shall use SSL. <br>

## 2.2. Availability <br>

- ***2.2.1*** The system shall have a web application. <br>
- ***2.2.2*** The system shall have an android application. <br>
- **2.2.3** The system shall support English language.<br>

## 2.3. Privacy <br>

- ***2.3.1*** The system shall respect the user privacy laws. <br>
- ***2.3.2*** System shall provide notifications about user feeds and updates on projects and events. <br>
- ***2.3.3*** System shall follow rules defined by GPDR and KVKK. <br>

## 2.4. Deployment <br>

- Deployment details will be announced. <br>

## 2.5. Protocol <br>

- ***2.5.1*** The system shall use the W3C Activity Stream standard 2.0 standard. Subscriptions and notifications shall follow this standard. <br>
- ***2.5.2*** The semantic taggings shall be supported with [Wikidata.org](http://wikidata.org/). <br>

## 2.6. Performance <br>

- Performance details will be announced. <br>

## 2.7 Language <br>

- Language details will be announced. <br>