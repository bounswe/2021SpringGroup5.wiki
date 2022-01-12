## Frontend

### Register

- Navigate to `/register`.
- Enter username, name, surname, password(twice).
- Navigate to second step of register with Next button.
- Select 2 sports you are interested in and corresponding skill levels.
- Agree to the terms and conditions.
- Click the Register button.
- If a success message is shown, check your email. Validate your email via the link.
- If an error message is shown, correct the problem described in the error message and try again.

### Login

- Navigate to `/login`.
- Enter username and password.
- Click to Login button.

### Forgot Password

- Navigate to `/forgot-password`. (You can also navigate from Login page).
- Enter your e-mail.
- Click to forgot password.

### Profile

- After login, navigate to `/profile`. (You can also navigate from the user icon on the sidebar)
- On the profile you see avatar, name, surname, username on the left. On the right you can see previously created event and equipment posts. These parts are sliders, you can see more -if there is any- by clicking the arrow icon. You can navigate to the posts by clicking on the cards (white areas only.)
- On the bottom left, you can see sport-skill levels stated at register.
- On the bottom right, you can see earned badges. This part is slider, you can see more -if there is any- by clicking the arrow icon.
- After login, navigate to `/profile?user_id=<user_id>` to view another users profile.
- Everything is the same with your own profile, except that there is a button under the profile information. You can follow or unfollow the user with that button

### Participant Listing

- After login, navigate to `/eventParticipants/<event_id>` to view an events participants. (You can also navigate from event detail page using the Event Participations button)
- On the top, you see event name, number of accepted participants / participant limit, number of spectators / spectator limit.
- You can see the participants as user cards, with avatar, name, surname and username. You can navigate to user profiles by clicking on the cards.
- If you are the event owner:
    - You see 4 slider menus: Waiting Participants (<count>), Accepted Participants (<count>), Rejected Participants (<count>), Spectators.
    - On the waiting participants part, you can see a tick and a cross icon for each user card. You can accept or reject the application. The page will be updated as you click one of the buttons. You cannot accept more than the participation limit, the accept button will be disabled.
- If you are not the event owner:
    - You see a single part: Participants where only accepted participants are visible. This is not a slider menu, the users are placed in a grid.

### Comment

- After login, navigate to `/eventDetail/<event_id>` to view an event.
- On the bottom of the page, you can see the comment section.
- The comment section contains previous comments about that event, with user avatar, username, comment text and comment date.
- On the bottom of the comment section, you can see a text box. You can type your comment here.
- You can send your comment using the Submit button. The page will be updated as soon as you click the submit button and your comment will be listed.
- Same applies to equipment posts, you can navigate via `/equipmentDetail/<equipment_post_id>`

### Search

- After login, navigate to `/search` to search event and equipment posts.
- To search equipment posts, you can navigate with help of the button group which is on the upper center of the page.
- You can search for an event from the search bar. It will search categories and names of the events with a given query. Please note that events will be shown according to default filters such as date. Therefore, you need to change the interval of the date if you want to see more events.

### Sort

- After login, navigate to `/search` to search events and equipment posts.
- To sort equipment posts, you can navigate with help of the button group which is on the upper center of the page.
- You can sort the results with the icon button on the upper left of the page.

### Filter

- After login, navigate to `/search` to search events and equipment posts.
- To filter equipment posts, you can navigate with help of the button group which is on the upper center of the page.
- You can filter the results by clicking the icon button on the upper right of the page.
- After clicking, a sidebar will be shown.
- You can use input bars to filter results.
- You can open a map component by clicking to location button. In the map component, you can click anywhere on the map to choose a location and you can change the radius with the input bar on the bottom left of the map modal.

### Homepage

- After login, navigate to `/home`. (You can also navigate from the user icon on the sidebar)
- You will see the logo of the application and also a description.
- You can scroll the page and you will see generic favorite sports categories.
- You can scroll the page and you will see upcoming events of the followed users. You can click on one of the cards to navigate to an event if there is any.

### Send Badge

- After login, navigate to `/eventParticipants/<event_id>` to view an events participants. (You can also navigate from the event detail page using the Event Participations button)
- You can see an icon button to send a badge on the top of the accepted users if the event time passed.
- You can click on one of the icon buttons. Then, a menu component will be shown and you can select a badge to send to the clicked user.

### Create Event

- After login, navigate to `/createEvent` to view an form.
- You can see many inputs such as input, selectbox, selection of the map, datepicker, file. 
- You can enter all requirement inputs via form.
- After clicking submit, the event will be published.

### Detail Event

- Navigate to `/eventDetail/<event_id>` to view an event details. (You can navigate it from the search basically.)
- You can see all detail of the event.
- You can click the apply event link. Then, a new page will be shown and you can apply event succesfully.

### Create Equipment Post

- After login, navigate to `/createEquipment` to view an form.
- You can see many inputs.
- You can enter all requirement inputs via form.
- After clicking submit, the equipment post will be published.

### Detail Equipment Post

- Navigate to `/equipmentDetail/<event_id>` to view an equipment post details. (You can navigate it from the search basically.)
- You can see all detail of the equipment post.

## Android

### Register

- Click `Sign Up` button on the welcome screen.
- Enter your Name, Surname, Email and click `Sign Up` button.
- Set Username, Password(twice) and click `Next` button.
- Enter 2 favorite sports you interested in and corresponding skill levels, then click `Complete Sign Up` button.
- Validate your account via the link sent to your email.

### Login

- Click `Login` button on the welcome screen.
- Enter Username and Password.
- Click `Login` button.

### Profile

- After login, click `Profile` button on the homepage.
- On the top of profile screen, you can see your profile picture, name, surname, email address, number of followers and followings.
- Below that, you can see your badges which are earned in previously joined events.
- Below that, you can see your previously joined events.
- On the bottom of profile screen, you can click `Logout` button to exit the app.

### Event Details

- On the home page, you can simply access event details by clicking to the `Event Cards`.
- On the opened page, you can see following details: Event Participants, Owner of Event, Sport Name, Created Date, Description, Lat-Long, Event Date, Participation Limit, Spectator Limit, Event Rules, Equipment Requirements, Status of Event, Capacity of Event, Location Requirement, Contact Information, Skill Requirement, Number of Accepted Players, Number of Accepted Spectators, Comments.
- On the bottom of the event details page, you can simply click `Apply Event` button to join the event.

### Search

- On the top of the homepage, you can see the `Search` bar with hint text 'Search For An Event'.
- To search an event, you can you can simply write what you looking for.


### Sort by Name

- On the top of the homepage, next to the `Search` bar, `AZ Button` is sorting events by their first letters.
- To sort events according to the names, simply click the `AZ Button`.

### Sort by Date

- On the top of the homepage, next to the `AZ Button`, `Calendar Button` is sorting events by their event dates.
- To sort events according to the event dates, simply click the `Calendar Button`.


### Filter

- On the top of the homepage, next to the `Calendar Button`, there is `Filter Button` to specify the listed events.
- You can simply click the `Filter Button` and can see the following fields to be filled: Event Date, Sport Type, Capacity, Location.
- To select location, first you can tap on the point, and then long press to another point to determine radius. You can also change the marked point and radius by the same way which is done in the previous step.
- After filling all the fields, and selecting location, you can simply click `Filter` to list the events.
- After clicking `Filter`, you can see the filtered results on the home page.

### Homepage

- After login, you will be directed to the `home page`.
- You can scroll the page to see the created events.
- You can also use 'Search, Filter, Sort by Date, Sort by Name' functions.
- With the help of `Profile` and `Create Event` buttons you can redirect to the related pages.

### Create Event

- On the right bottom of the homepage, you will see the `Create Event Button`.
- You can simply click the `Create Event Button` and fill the following fields to create event: 'Event Image, Event Name, Event Description, Sport Name, Skill Level Requirement, Location of Event, Date and Time of Event, Participant Limit, Spectator Limit, Event Rules, Equipment Requirements, and Contact Info. 
- After filling all the fields, you can simply click `Create` to create your event.
- You will be redirected to the home page and you can see your created event there.