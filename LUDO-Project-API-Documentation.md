# API documentation
## Register Function
This function takes username, name, surname, mail, password, interests and level of that interests and creates a user with these given credentials. Register function also sends mails to given mail address to mail verification. This function controls if given 2 passwords are equal to each other, given username length is smaller than 8 or not and given username, mail address already exist or not. 
Backend endpoint: http://3.122.41.188:8000/register

## Login Function
This function takes username and password and find a user with these given credentials. If user's mail is not verificated, login functionreturns a error response. If user is not found, also there is a response for that situtation. After checks, functions logs user in, and creates token for user. This function returns token generated for user.
Backend endpoint: http://3.122.41.188:8000/login

## Logout function
This function simply logs out user from system.
Backend endpoint: http://3.122.41.188:8000/logout_user

## Activate Function
This function is triggered when registered user clicks link on the verification mail. It takes generated token and uid, tries to find a user with that token, when find it changes the field is_mail_verificated to True. 
Backend endpoint: http://3.122.41.188:8000/activate-user/<uidb64>/<token>

## Create event post function
This function creates an event post using these information: post name, owner of the post, sport name that this post refers to, description of the post, longitude and latitude of the post that this event will take place, the day and time that this event will take place, player participation limit number of the event, spectator limit number, event rules which the creator of the event may want to specify, event's equipment requirements which the creator of the event may want to specify, location requirement of the event if the creator of the event may want to specify such as only people from Istanbul should join etc., contact information of the creator of the event if he/she wants to specify such as telefon number or email etc., image of the event post, skill requirement of the event so that only people who satisfy the skill requirement can join. When an event is created, its created day and time are automatically recorded, the capacity is initially "open to applications", its status is upcoming, current number of players that have been accepted by the event creator is 0, current spectator is 0. Users can either choose one of the sports names stored in the system or choose the "other" option and specify their unique sport name for the event. <br>
Backend endpoint: http://3.122.41.188:8000/post/create_event_post/

## Create equipment post function
This function creates equipment posts using this information: Name of the equipment post, creator of the post, sport name related to this post, description of the post in which the user could explain further his/her intention in this post, longitude and latitude of the location where the user want to specify an exact location of a shop, link of the store that the user want to put on the post, information about the post being active, image of the equipment post. Created day and time are automatically recorded, the status of the post is initially active=True. <br>
Backend endpoint: http://3.122.41.188:8000/post/create_equipment_post/

## Get event post details function
This function returns all information of an event post. These information are post name, owner of the post, sport name that this post refers to, created day and time of the post, description of the post, longitude and latitude of the post that this event will take place, the day and time that this event will take place, player participation limit number of the event, spectator limit number, event rules which the creator of the event may want to specify, event's equipment requirements which the creator of the event may want to specify, status of the event such as upcoming/deleted/passed, capacity of the event such as open to applications/full, location requirement of the event if the creator of the event may want to specify such as only people from Istanbul should join etc., contact information of the creator of the event if he/she wants to specify such as telefon number or email etc., url of the image of the event post, skill requirement of the event so that only people who satisfy the skill requirement can join, current number of players that have been accepted by the event creator, current number of spectators that have joined the event, comments written for that posts, accepted user information of the users that are players of the event posts, rejected user information of the users that wanted to be players of the post, spectator user information of the users that will spectate to the event, waiting user information of the users that are waiting to be accepted and user information of the users that had inadequate skill level to join the event. <br>
Backend endpoint: http://3.122.41.188:8000/post/get_event_post_details/<br>

## Get equipment post details function
This function returns everything about an equipment post. Name of the equipment post, information of the user who created the post, sport name related to this post, created day and time of the post, description of the post in which the user could explain further his/her intention in this post, longitude and latitude of the location where the user want to specify an exact location of a shop, link of the store that the user want to put on the post, information about the post being active, url of the image that is present on the equipment post, comments written for the post.<br>
Backend endpoint: http://3.122.41.188:8000/post/get_equipment_post_details/<br>

## Delete equipment post function
This function deletes the equipment post. It is actual not removing the function from the database, instead its "active" status field becomes passive. In the frontend it is not shown anymore when equipment posts are searched.<br>
Backend endpoint: http://3.122.41.188:8000/post/delete_equipment_post/<br>

## Delete event post function
This function deletes an event post. It updates the event post but the data still remains in the database. Function make 'false' 'active' field. While searching this event post is not shown. Also as return values function returns a message 'Event post is deleted'.<br>
Backend endpoint: http://3.122.41.188:8000/delete_event_post/<br>

## Change event post information function
This function changes values of the fields that user modified on the event post. These fields can be badges of the event, name of the post, sport name related to the post, description of the post, longitude and latitude of the post, day and time that the event will take place, participation limit, spectator limit, rules of the event, equipment requirements of the event, location requirement of the event, contact information of the creator of the event, skill requirement of the event.<br>
Backend endpoint: http://3.122.41.188:8000/post/chane_event_post/<br>

## Change equipment post information function
This function changes values of the fields that user modified on the equipment post. These fields can be name of the post, sport name that is related to this equipment post, description of the post, longitude and latitude of the post, link of the post. <br>
Backend endpoint: http://3.122.41.188:8000/post/change_equipment_post/<br>

## Postpone event
This functionality basically postpones an event. This is a 'patch' request. It basically get two fundamental information. Event id and new date. After necessary checks are done, new date is saved to database and information of the event will be returned as response.<br>
Backend endpoint: http://3.122.41.188:8000/post/postpone_event/<br>

## Apply to event
This function basically creates an entry in 'Application' table if necessarry conditions are met. Function checks if event post is available to apply. After that function creates an entry and its field 'status' is 'waiting' or 'inadequate' (if applicants skill level is not adequate then status will be inadequate) and 'applicant_type' 'player'. In return it responses with a success message.<br>
Backend endpoint: http://3.122.41.188:8000/post/apply_to_event/<br>

## Spectate to event
This function basically creates an entry in 'Application' table if necessarry conditions are met. Function checks if event post is available to spectate. After that function creates an entry and its field 'status' is 'accepted' (note that it does not become waiting) and 'applicant_type' 'spectator'. In return it responses with a success message.<br>
Backend endpoint: http://3.122.41.188:8000/post/spectate_to_event/<br>

## Accept applications
This function just updates an application entry. If necessarry conditions are met, field 'status' become 'accepted' (from 'waiting' or 'inadequate'). In return it responses with a success message.<br>
Backend endpoint: http://3.122.41.188:8000/post/accept_application/<br>

## Reject applications
This function just updates an application entry. Field 'status' become 'rejected' (from 'waiting' or 'inadequate'). In return it responses with a success message.<br>
Backend endpoint: http://3.122.41.188:8000/post/reject_application/<br>

## Create event comment
This functionality creates a comment for an event post. It is a post request and it needs event id. It creates a comment and the comment will be shown in event details page.<br>
Backend endpoint: http://3.122.41.188:8000/post/create_event_comment/<br>

## Create equipment comment
This functionality creates a comment for an equipment post. It is a post request and it needs equipment post id. It creates a comment and the comment will be shown in equipment post details page.<br>
Backend endpoint: http://3.122.41.188:8000/post/create_equipment_comment/<br>

## Search event post
This function allows to search for an equipment post. You can provide a search keyword, a sort function results are sorted by location or by created date (default is date), and a filter function. All filter shoices are optional. In filter function you can filter posts by location and a radius, by sport type, by date interval. Also if you do not provide a search keyword function brings you all posts. The function retuns a sorted list contains events.<br>
Backend endpoint: http://3.122.41.188:8000/search/search_event/<br>

## Search equipment post
This function allows to search for an event. You can provide a search keyword, a sort function results are sorted by location or by date (default is date), and a filter function. All filter choices are optional. In filter function you can filter posts by location and a radius, by sport type, by date interval. Also if you do not provide a search keyword function brings you all posts.  The function returns a sorted list contains events.<br>
Backend endpoint: http://3.122.41.188:8000/search/search_equipment/<br>

## Save sports to the database
This function saves sport names retrieved from Decathlon API to the database. This function is called for once by the admin.<br>
Backend endpoint: http://3.122.41.188:8000/post/save_sports/<br>

## Save skill levels to the database
This function saves skill levels to the database. Skill levels are hardcoded in the code. This function is called once by the admin<br>
Backend endpoint: http://3.122.41.188:8000/post/save_skill_levels/<br>

## Save badges to the database
This function saves badges to the database. Badges are hardcoded in the code and they are from wikidata. This function is called once by the admin<br>
Backend endpoint: http://3.122.41.188:8000/post/save_badges/<br>

## Get event post analytics
This function returns the average event participation of the accepted participants of the given event. <br>
Backend endpoint: http://3.122.41.188:8000/post/get_event_analytics/<br>

## Home page
This function returns the latest upcoming event of the followed users of the current user. <br>
Backend endpoint: http://3.122.41.188:8000/home/<br>

## Badges owned by a user
This function returns the badges owned by the given user<br>
Backend endpoint: http://3.122.41.188:8000/getBadgesOwnedByUser/<br>

## Get all badges
This function returns all badges that created<br>
Backend endpoint: http://3.122.41.188:8000/post/get_all_badges/<br>

## Send Badge
This function sends badge from user to given user<br>
Backend endpoint: http://3.122.41.188:8000/post/send_badge/<br>

## Follow
This function make user following to given user<br>
Backend endpoint: http://3.122.41.188:8000/follow/<userId> <br>

## Unfollow
This function make user non-following to given user<br>
Backend endpoint: http://3.122.41.188:8000/unfollow/<userId> <br>

## Get Profile
This function returns all events, equipments, badges, sports and credentials of given user<br>
Backend endpoint: http://3.122.41.188:8000/profile/<userId> <br>

