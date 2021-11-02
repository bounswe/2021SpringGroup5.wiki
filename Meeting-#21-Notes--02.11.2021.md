##  Meeting Details
* Date: 02.11.2021
* Time: 15.00
* Platform: Zoom
* Note-taker: Gözde Ünver
### Attendees
* Mehmet Fatih Aksoy 
* Muhammed Furkan Atasoy
* Zuhal Didem Aytac
* Berkay Bor
* Salih Bedirhan Eker
* Umut Gun
* Gozde Unver

##  Meeting Objectives & Agenda
*  Discussing questions from the backend meeting and frontend meeting results with the whole group

## Meeting Notes & Discussions

* Cancelevent method will be removed from the class diagram and deleteEvent will be added instead. Event status will be a string in the class diagram
* When repeating frequency=2 it means the event will be repeated for two weeks on the same day automatically, this repeatition should be triggered by the backend code
* Location requirement means if it is a special location such as "halısaha"
* contact_info and repeating_frequency properties of an event can also be changed later
* There is no accept applicants method but instead changeStatusRequest() will behave like it by changing the statuses of the applicants.
 getApplicants method is actually gathering all the applicants whose statuses are approved.
* Backend should be dockerized
* It is better to rent/use another server for images
* Backend will look if amazon deployment is free or not
* Commit messages should not be short
* Weekly efforts should contain commit link, commit message, link of the related issue if there is, here commit message can be further explained, even if the push was not accepted, it should be documented here explaining the reason why and what were the things that have been worked on
* Name of the pull requests should be the new feature that is implemented
* When we first open the website login page is displayed, in the home page interested sports of the user will be displayed, when these images are clicked, events related to these sports will be shown by automatically redirecting to the search event, in the home page the latest events that were created will be seen.
* Statistics data will be sent as integer of floats to the frontend
* Turkish or unused characters will be removed in the inputs of location informations then these processed words will be queriedin sql by % operator
* Images will be either saved in postgresql or in amazon bucket, url or the image will be sent to the frontend 

## Action Items
|    Responsible      |      Action      |      Due Date      |
|---------------------|------------------|--------------------|
|Gozde Unver, Salih Bedirhan Eker, Mehmet Fatih Aksoy |Backend team will work on docker and post implementation this week|08.11.2021 23.59 pm |
|Gozde Unver, Salih Bedirhan Eker, Mehmet Fatih Aksoy |Backend team will will look if amazon deployment is free or not|08.11.2021 23.59 pm |
|Furkan Atasoy |Class diagram update|08.11.2021 23.59 pm |

