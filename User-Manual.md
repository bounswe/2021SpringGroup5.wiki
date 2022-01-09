## Frontend

### Register
- Navigate to ``` /register ```.
- Enter username, name, surname, password(twice).
- Navigate to second step of register with Next button.
- Select 2 sports you are interested in and corresponding skill levels.
- Agree to the terms and conditions.
- Click the Register button.
- If a success message is shown, check your email. Validate your email via the link.
- If an error message is shown, correct the problem described in the error message and try again.
### Login
- Navigate to ``` /login ```.
- Enter username and password.
- Click to Login button.
### Forgot Password
- Navigate to ``` /forgot-password ```. (You can also navigate from Login page).
- Enter your e-mail.
- Click to forgot password.

### Profile
- After login, navigate to ``` /profile ```. (You can also navigate from the user icon on the sidebar)
- On the profile you see avatar, name, surname, username on the left. On the right you can see previously created event and equipment posts. These parts are sliders, you can see more -if there is any- by clicking the arrow icon. You can navigate to the posts by clicking on the cards (white areas only.)
- On the bottom left, you can see sport-skill levels stated at register.
- On the bottom right, you can see earned badges. This part is slider, you can see more -if there is any- by clicking the arrow icon. 
- After login, navigate to ``` /profile?user_id=<user_id> ``` to view another users profile.
- Everything is the same with your own profile, except that there is a button under the profile information. You can follow or unfollow the user with that button

### Participant Listing
- After login, navigate to ``` /eventParticipants/<event_id> ``` to view an events participants. (You can also navigate from event detail page using the Event Participations button)
- On the top, you see event name, number of accepted participants / participant limit, number of spectators / spectator limit.
- You can see the participants as user cards, with avatar, name, surname and username. You can navigate to user profiles by clicking on the cards.
- If you are the event owner:
   - You see 4 slider menus: Waiting Participants (<count>), Accepted Participants (<count>), Rejected Participants (<count>), Spectators.
   - On the waiting participants part, you can see a tick and a cross icon for each user card. You can accept or reject the application. The page will be updated as you click one of the buttons. You cannot accept more than the participation limit, the accept button will be disabled.
- If you are not the event owner:
   - You see a single part: Participants where only accepted participants are visible. This is not a slider menu, the users are placed in a grid.


### Comment
- After login, navigate to ``` /eventDetail/<event_id> ``` to view an event.
- On the bottom of the page, you can see the comment section.
- The comment section contains previous comments about that event, with user avatar, username, comment text and comment date.
- On the bottom of the comment section, you can see a text box. You can type your comment here.
- You can send your comment using the Submit button. The page will be updated as soon as you click the submit button and your comment will be listed.
- Same applies to equipment posts, you can navigate via ``` /equipmentDetail/<equipment_post_id> ```
