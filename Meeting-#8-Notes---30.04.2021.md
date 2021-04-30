##  Meeting Details
* Date: 30.04.2021
* Time: 12.30PM
* Platform: Discord
* Note-taker: Ozan Kılıç
### Attendees
* Muhammed Furkan Atasoy
* Zuhal Didem Aytac
* Berkay Bor
* Salih Bedirhan Eker
* Umut Gun
* Ozan Kilic
* Kemal Cagin Sertkaya
* Gozde Unver
* Emre Bilgili

##  Meeting Objectives & Agenda
*  Class Diagram review
*  Sequence Diagram review
*  Use-case Diagram reviw
*  Q/A
*  Issues review

## Meeting Notes & Discussions

CLASS DIAGRAM PART

* There should be make comment function under comment diagram. No need to state that the function is static.

* Equipment and event post should have different notification functions.

* It would be better not to use feed. Feed class’s name would be search result. 
* Sort and filter can be connected to search.

SEQUENCE DIAGRAM PART
* Sport Event Creation: post creation should be under post class(in class diagram).  Create post also should be under event class not user. 
* Apply to a Sport Event: apply post should be under user post not event post. Applying as a player and spectator can be different.
* Postpone Event: check postpone criteria can be changed.
* Approve a Participant: Application should be change status request. 
* Equipment Post Creation: Firstly, it should be controlled if post can be created or not. 
* Equipment Post comment: Comment id has some issues.  Comment id can be added to user class.
* Sign Up: Is okey
* Login: There should be a controller function
* Search Event Post: Filter engine should ask for data and search engine control if return values true. 

USE CASE DIAGRAM PART
* Report user can be via an e-mail to the system.
* Extend and include are different things. They should reviewed by students again. 
* Balloons should be bigger when there are lot of words.
* More things can be added to Use-case diagram.
* Accept and reject can be different balloons.
* Equipment seller and buyer can be face to face in diagram.
* Add a badge can be stay in admin.
* View your equipment post balloon can be under Equipment seller instead of equipment buyer.
* Change status can be separated to be more descriptive.
* More balloon should be added.





