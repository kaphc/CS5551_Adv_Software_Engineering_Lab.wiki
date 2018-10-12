## Android and Mashup Application
### Contributors
#### Team : 4-2
#### Member 1
* Name : Rahul Reddy Yerva
* Class id : 59
#### Member 2
* Name : Kavin Kumar Arumugam
* Class id : 63
### Objective
#### Part 1:
1. Design Login Activity and Register Activity using a cloud service for realtime storage like [Firebase](https://firebase.google.com/docs/database/).
2. Use a Machine Learning API like [IBM Watson](https://www.ibm.com/cloud/machine-learning), [Google Machine Learning](https://developers.google.com/machine-learning/crash-course/ml-intro), [Amazon Web Service](https://aws.amazon.com/machine-learning/).
3. Use any one hardware features in smart phone like sensors, maps, connectivity, media etc.
#### Part 2:
1. Design a [Web Mashup page](https://en.wikipedia.org/wiki/Mashup_(web_application_hybrid)) of two web services. 
2. State three unit test cases for the Web Mashup page.
3. Add a [Cordova Plugin](https://cordova.apache.org/plugins/).
4. Analyze the performance of the page using [YSlow](http://yslow.org/)
### Design and Screenshots/Code Snapshots
#### Android App (Part-1)
#### 1. Login Activity and Register Activity using Firebase
We have used [firebase](https://firebase.google.com/docs/database/) for user authentication where a new user can register a account using a email id and password and an existing user can login using their credentials.
##### Code Snapshot:
code to login a user using firebase
![](https://github.com/kaphc/CS5551_Team_4_2_LabAssignments/blob/master/Lab-Assignment-2/Documentation/firebase_login_code.PNG)
code to register a user using firebase
![](https://github.com/kaphc/CS5551_Team_4_2_LabAssignments/blob/master/Lab-Assignment-2/Documentation/firebase_register_code.PNG)
##### Firebase user authentication:
![](https://github.com/kaphc/CS5551_Team_4_2_LabAssignments/blob/master/Lab-Assignment-2/Documentation/firebase_authentication.PNG)
##### Screenshots from the app:
![](https://github.com/kaphc/CS5551_Team_4_2_LabAssignments/blob/master/Lab-Assignment-2/Documentation/login_and_register.png)
#### 2. Using a Machine Learning API from the [list](https://www.kdnuggets.com/2017/02/machine-learning-data-science-apis-updated.html)
We have used [Google Cloud Vision Text Recognizer](https://developers.google.com/android/reference/com/google/android/gms/vision/text/TextRecognizer). It is a machine learning algorithm to detect text shown in the camera.
##### Code Snapshot:
![](https://github.com/kaphc/CS5551_Team_4_2_LabAssignments/blob/master/Lab-Assignment-2/Documentation/google_text_recognizer.PNG)
##### Screenshots from the app:
![](https://github.com/kaphc/CS5551_Team_4_2_LabAssignments/blob/master/Lab-Assignment-2/Documentation/text_recognizer.png)
#### 3. Add a Hardware Feature:
We have added camera to get the text shown in them.
##### Code Snapshot:
![](https://github.com/kaphc/CS5551_Team_4_2_LabAssignments/blob/master/Lab-Assignment-2/Documentation/camera_code.PNG)
#### Ionic App
<to be filled>
### Zenhub Tool
![]()
#### Zenhub Board
![]()
#### Zenhub Issues
![]()
#### Zenhub Analytic Graph
![]()
### Video
Link to code execution - [here](<to be filled>)
### Contribution By
#### Rahul Reddy Yerva
* <to be filled>
#### Kavin Kumar Arumugam
* Implemented Login and Register Activity in Android using Firebase Authentication.
* Used Google Cloud Text Recognizer Vision API to do text recognition from the camera.
* Added camera source to the android app. 