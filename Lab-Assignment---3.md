_**Name: Esha Mayuri**_

_**Class ID - 8**_

_**Umkc Id - em7gh@mail.umkc.edu**_

_**Deadline: 12/13/2017**_

**Lab Assignment Tasks:**

Below are the set of tasks implemented for the assignment. In order to develop it I have made use of SQLite, Speech to Text and Text to Speech features.

I have created a sample application that would help students pick a topic from the list of topics provided and prepare for their speaking section. By recording their answers and listening back to it.

1. On start of the application in the home page, list of topics would be displayed to the users for speaking practice.
2. Once the user selects a topic, they will be redirected to next page where a question related to the topic would be displayed and read out to the user by the system.
Note: All the topics and their related question are stored and retrieved on demand from SQLite Database.
3. Then the user can choose to record the answer, on selecting this the user will be redirected to next page where they can start recording their answer.(Speech to text option is implemented here where the answer will be stored in Database).
4. On completion of answer they can stop the recording by selecting stop button provided.
5. On click of stop button, there would be a pop up asking for file name by which the user wants to store their response in external storage of the system.
6. Then they can listen to their answer by clicking on play option provided.

Below are the screenshots of the application:

List of topics displayed on home page:(Question displayed will be stored in SQLite DB)

![](https://github.com/EshaMayuri/MobileAppDevelopment/blob/master/LabAssignment-3/Documentation/1-HomePage.png)

On selection of one Topic:(The corresponding question be fetched from SQLite DB and will be read out using Text To Speech)

![](https://github.com/EshaMayuri/MobileAppDevelopment/blob/master/LabAssignment-3/Documentation/2-Question.png)

On selection of start recording:

![](https://github.com/EshaMayuri/MobileAppDevelopment/blob/master/LabAssignment-3/Documentation/3-StartedRecording.png)

On selection of stop recording:

![](https://github.com/EshaMayuri/MobileAppDevelopment/blob/master/LabAssignment-3/Documentation/4-StopRecording.png)

Providing a file name( Speech to text ):

![](https://github.com/EshaMayuri/MobileAppDevelopment/blob/master/LabAssignment-3/Documentation/5-SavingFile.png)

![](https://github.com/EshaMayuri/MobileAppDevelopment/blob/master/LabAssignment-3/Documentation/6-FileSaved.png)

On selection of play option:

![](https://github.com/EshaMayuri/MobileAppDevelopment/blob/master/LabAssignment-3/Documentation/7-PlayingRecording.png)

File Stored on SD card:

![](https://github.com/EshaMayuri/MobileAppDevelopment/blob/master/LabAssignment-3/Documentation/8-FileInFolder.png)

Code Snippets:

SQLite:

![](https://github.com/EshaMayuri/MobileAppDevelopment/blob/master/LabAssignment-3/Documentation/DBClass.JPG)

![](https://github.com/EshaMayuri/MobileAppDevelopment/blob/master/LabAssignment-3/Documentation/QuestionIntoDB.JPG)

Text To Speech and Speech to Text:

![](https://github.com/EshaMayuri/MobileAppDevelopment/blob/master/LabAssignment-3/Documentation/TextToSpeech.JPG)

![](https://github.com/EshaMayuri/MobileAppDevelopment/blob/master/LabAssignment-3/Documentation/Recording.JPG)

Storing file in External storage:

![](https://github.com/EshaMayuri/MobileAppDevelopment/blob/master/LabAssignment-3/Documentation/StoringFile.JPG)