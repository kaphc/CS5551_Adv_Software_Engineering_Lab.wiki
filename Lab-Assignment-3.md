## Mean Stack
### Contributors
#### Team : 4-2
#### Member 1
* Name : Rahul Reddy Yerva
* Class id : 59
#### Member 2
* Name : Kavin Kumar Arumugam
* Class id : 63
### Objective
1. [To Create a database in MongoDB and store data related to the application]()
2. [To implement CRUD operations by using REST services on MongoDB related to the application]()
3. [Add a node module related to the application]()
4. [Design good user interface]()
### Design and Screenshots/Code Snapshots
#### 1. Database connection and login, register activity
We have used [mlab](https://mlab.com) for database connection to store user details and performed login action and register action. We have also validated the actions and made alert messages from the server side.
##### mlab collection
![](https://github.com/kaphc/CS5551_Team_4_2_LabAssignments/blob/master/Lab-Assignment-3/Documentation/mlab.PNG)
##### mlab connection code
![](https://github.com/kaphc/CS5551_Team_4_2_LabAssignments/blob/master/Lab-Assignment-3/Documentation/database_connection_code.PNG)
##### Login Page
![](https://github.com/kaphc/CS5551_Team_4_2_LabAssignments/blob/master/Lab-Assignment-3/Documentation/login_page.PNG)
##### Login Page with Validation
![](https://github.com/kaphc/CS5551_Team_4_2_LabAssignments/blob/master/Lab-Assignment-3/Documentation/login_page_with_validation.PNG)
##### Signup Page
![](https://github.com/kaphc/CS5551_Team_4_2_LabAssignments/blob/master/Lab-Assignment-3/Documentation/signup_page.PNG)
##### Signup Page with Validation
![](https://github.com/kaphc/CS5551_Team_4_2_LabAssignments/blob/master/Lab-Assignment-3/Documentation/signup_page_with_validation.PNG)
#### 2. To perform CRUD operations
##### Call from client
![](https://github.com/kaphc/CS5551_Team_4_2_LabAssignments/blob/master/Lab-Assignment-3/Documentation/client_api_call.PNG)
#####  Routes Code
![](https://github.com/kaphc/CS5551_Team_4_2_LabAssignments/blob/master/Lab-Assignment-3/Documentation/routes_code.PNG)
##### Server Code
![](https://github.com/kaphc/CS5551_Team_4_2_LabAssignments/blob/master/Lab-Assignment-3/Documentation/server_code.PNG)
#### 3. Add a node module
We have used [socket.io](https://socket.io/) node module to the application where users can have a group chat among them.
##### Chat box
![](https://github.com/kaphc/CS5551_Team_4_2_LabAssignments/blob/master/Lab-Assignment-3/Documentation/chat_box_1.PNG)
##### Chat box with typing message
![](https://github.com/kaphc/CS5551_Team_4_2_LabAssignments/blob/master/Lab-Assignment-3/Documentation/chat_box_2.PNG)
##### Signup Page
![]()
##### Signup Page
![]()
##### Signup Page
![]()
##### Signup Page
![]()
##### Signup Page
![]()
##### Signup Page
![]()





```
$scope.googleLogin = function () {
        var params = {
            'clientid': YOUR-API-KEY,
            'cookiepolicy': 'single_host_origin',
            'callback': function (result) {
                if (result['status']['signed_in']) {
                    // location.href = "home_page.html";
                    var request = gapi.client.plus.people.get(
                        {
                            'userId': 'me'
                        }
                    );
                    request.execute(function (resp) {
                        $scope.$apply(function () {
                            $scope.gmail.username = resp.displayName;
                            $scope.gmail.email = resp.emails[0].value;
                            $scope.g_image = resp.image.url;
                            localStorage.setItem("logged_user", "{" +
                                "\"name\":\"" + resp.displayName +
                                "\",\"email\":\"" + resp.emails[0].value +
                                "\",\"image\":\"" + resp.image.url +
                                "\"}");
                        })
                    })
                }
            },
            'approvalprompt': 'force',
            'scope': 'https://www.googleapis.com/auth/plus.login https://www.googleapis.com/auth/plus.profile.emails.read'
        };
        gapi.auth.signIn(params);
   };
```
##### Using Facebook OAuth 
```
$scope.facebookLogin = function () {
        FB.login(function (response) {
            if (response.authResponse) {
                FB.api('/me', 'GET', {fields: 'email, first_name, name, id, picture'}, function (response) {
                    $scope.$apply(function () {
                        $scope.facebook.username = response.name;
                        $scope.facebook.email = response.email;
                        $scope.fb_image = response.picture.data.url;
                        localStorage.setItem("logged_user", "{" +
                            "\"name\":\"" + response.name +
                            "\",\"email\":\"" + response.email +
                            "\",\"image\":\"" + response.picture.data.url +
                            "\"}");
                    });
                })
            }
        }, {
            scope: 'email, user_likes',
            return_scopes: true
        })
    };
```
##### Registeration Page
![](https://github.com/kaphc/CS5551_Team_4_2_LabAssignments/blob/master/Lab_Assignment_1/documentation/signup_page.PNG)
##### using HTML 5 Localstorage
![](https://github.com/kaphc/CS5551_Team_4_2_LabAssignments/blob/master/Lab_Assignment_1/documentation/localstorage.PNG
)
#### 2. To Create Home Page
We have created a Mashup page using [Google Knowledge Graphs](https://developers.google.com/knowledge-graph/)
##### Home Page
![](https://github.com/kaphc/CS5551_Team_4_2_LabAssignments/blob/master/Lab_Assignment_1/documentation/home_page.PNG)
##### Home Page Result 1
![](https://github.com/kaphc/CS5551_Team_4_2_LabAssignments/blob/master/Lab_Assignment_1/documentation/home_page_result_1.PNG)
##### Home Page Result 2
![](https://github.com/kaphc/CS5551_Team_4_2_LabAssignments/blob/master/Lab_Assignment_1/documentation/home_page_result_2.PNG)
##### Google API code
```
$scope.getResult = function () {
        let search_word = document.getElementById("search-word").value;
        let url_part_1 = "https://kgsearch.googleapis.com/v1/entities:search?query=";
        let url_part_2 = "&key=YOUR-API-KEY&limit=1&indent=True";
        $http.get(url_part_1 + search_word + url_part_2).then(function (response) {
     }
}
```
#### 3. To Design About and Contact Page
##### Contact Page
![](https://github.com/kaphc/CS5551_Team_4_2_LabAssignments/blob/master/Lab_Assignment_1/documentation/contact_us_page.PNG)
##### About Page
![](https://github.com/kaphc/CS5551_Team_4_2_LabAssignments/blob/master/Lab_Assignment_1/documentation/about_us_page.PNG)
#### 4. User Interface
We have made a good design of the HTML pages using CSS3.
#### 5. Quality Check
We did quality check on JavaScript codes using [JSLint tool](http://jslint.com/).
![](https://github.com/kaphc/CS5551_Team_4_2_LabAssignments/blob/master/Lab_Assignment_1/documentation/report.JPG)
#### 6. To Create GitHub Repository
* Created a repository as ["CS5551_Team_4_2_LabAssignments"](https://github.com/kaphc/CS5551_Team_4_2_LabAssignments).
* Created two directories in github as [Source](CS5551_Team_4_2_LabAssignments/source) and [Documentation](CS5551_Team_4_2_LabAssignments/documentation).
#### 7. ZenHub Tool 
##### Zenhub Board
![](https://github.com/kaphc/CS5551_Team_4_2_LabAssignments/blob/master/Lab_Assignment_1/documentation/zen_hub_board.PNG)
##### Zenhub Increments
![](https://github.com/kaphc/CS5551_Team_4_2_LabAssignments/blob/master/Lab_Assignment_1/documentation/zen_hub_increments.PNG)
##### Zenhub Issues
![](https://github.com/kaphc/CS5551_Team_4_2_LabAssignments/blob/master/Lab_Assignment_1/documentation/zen_hub_issues.PNG)
##### Zenhub Analytic Graph
![](https://github.com/kaphc/CS5551_Team_4_2_LabAssignments/blob/master/Lab_Assignment_1/documentation/analytic_graph.PNG)
#### 8. Create Wiki page
Create wiki page in our repository.
#### 9. Creatly Tool
Created a class diagram for school library system using Creatly tool.
![](https://github.com/kaphc/CS5551_Team_4_2_LabAssignments/blob/master/Lab_Assignment_1/documentation/class_diagram.jpg)
### Video
Link to code execution - [here](https://youtu.be/SfgyHOpP70A)
### Contribution By
#### Rahul Reddy Yerva
* Created Login page (using OAuth client) and Register Page (using HTML 5 storage)
* JavaScript Quality Check
* Class diagram for school management system
#### Kavin Kumar Arumugam
* Created Home Page (a Mashup web page using knowledge service)
* Designed About and Contact Page
* Wiki page creation and documentation
* Integration of over all application