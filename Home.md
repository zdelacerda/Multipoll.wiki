# Multipoll 
([GitHub](https://github.com/zadelacerda/Multipoll))

CSCI 412: Mobile Device Programming - Winter 2020 - Dr. Shameem Ahmed
### Authors
* Zephren de la Cerda - delacez@wwu.edu
* Andrew Strong - stronga3@wwu.edu
* Mikel Bresko - mikel1br@gmail.com



### Description
1. The **purpose** of Multipoll is to help people make group decisions by creating polls and voting on them with their phones
2. **Features** 
   * Multiple Screens - Menu Bar - Google Firebase Storage - Animations - Voice-enabled Command - Google Maps (GPS location + Searching of unique places - Fragments
3. Apps we analyzed
   1. [SurveyMonkey](https://www.surveymonkey.com/)
   2. [SurveyJunkie](https://www.surveyjunkie.com/)
   3. [Pollscape](https://pollscape-d2b4b.firebaseapp.com/)
   4. [Pollie](https://www.pollie.app/)
   5. [Doodle Poll](https://doodle.com/make-a-poll)
   6. [Poll for iMessage](https://apps.apple.com/us/app/polls-for-imessage/id1142329922)
- The apps we analyzed had aspects to them that made using them easy and convenient, without being too complicated.

   All of the apps we reviewed had similar functionality on creating and voting for polls, however none of them had the ability to create a group and invite specific people to them, which was what we envisioned for our app. So we had to grab the best features from each app and then come up with our own ideas to create the product we have today.

### App Evolution (pictures and description of checkpoints)
Checkpoint 1: Planning stage, basic skeleton of view was made

![](https://github.com/zadelacerda/Multipoll/blob/master/images/checkpoint1.png)
![](https://github.com/zadelacerda/Multipoll/blob/master/images/checkpoint1.2.png)

Checkpoint 2: Basic components added to most pages

![](https://github.com/zadelacerda/Multipoll/blob/master/images/checkpoint2.png)

Checkpoint 3: Pages linked, database setup started, added some base functionality

![](https://github.com/zadelacerda/Multipoll/blob/master/images/checkpoint3.png)

Checkpoint 4: Database setup complete, live values are displayed on pages, pages are complete

![](https://github.com/zadelacerda/Multipoll/blob/master/images/checkpoint4.png)

Checkpoint 5: Full app functionality, updated poll results page, design choices fluid through the app, successful implementation.

![](https://github.com/zadelacerda/Multipoll/blob/master/images/Screenshot_20200317-141915.png =100x20)
![](https://github.com/zadelacerda/Multipoll/blob/master/images/Screenshot_20200317-141902.png =100x20)
![](https://github.com/zadelacerda/Multipoll/blob/master/images/Screenshot_20200317-141843.png =100x20)


### Final Product 

1. Links
   1. [code](https://github.com/zadelacerda/Multipoll) 
   1. [readme](https://github.com/zadelacerda/Multipoll/blob/master/README.md)

1. MVC Design Pattern 
   1. Model - Category, Controller, Element, Group, Poll, User, and UserInfo.java
   2. View - all the xml files in our res/layout folder
   3. Controller - ChooseGroup/Category/Element.java, DatabaseController.java, Friend/GroupsSelected.java, NewFriends/Groups.java, PollResults.java, SignIn/Up.java 
1. Features

()[https://github.com/zadelacerda/Multipoll/blob/master/images/Screenshot_20200317-141843.png]
()[https://github.com/zadelacerda/Multipoll/blob/master/images/Screenshot_20200317-142011.png]
()[https://github.com/zadelacerda/Multipoll/blob/master/images/Screenshot_20200317-141937.png]
()[https://github.com/zadelacerda/Multipoll/blob/master/images/Screenshot_20200317-141928.png]
()[https://github.com/zadelacerda/Multipoll/blob/master/images/Screenshot_20200317-141925.png]
()[https://github.com/zadelacerda/Multipoll/blob/master/images/Screenshot_20200317-141915.png]
()[https://github.com/zadelacerda/Multipoll/blob/master/images/Screenshot_20200317-141911.png]
()[https://github.com/zadelacerda/Multipoll/blob/master/images/Screenshot_20200317-141902.png]
()[https://github.com/zadelacerda/Multipoll/blob/master/images/Screenshot_20200317-141855.png]
()[https://github.com/zadelacerda/Multipoll/blob/master/images/Screenshot_20200317-141851.png]
()[https://github.com/zadelacerda/Multipoll/blob/master/images/Screenshot_20200317-141843.png]
### Video 

(video)[https://www.youtube.com/watch?v=y7pyGIubvpI&feature=youtu.be]

### Future Work
* Poll settings page
* Group chat page
* User authentication
* Friend/Group Requests
* Multiple votes and data visualization options