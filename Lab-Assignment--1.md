## Mashup Application
### Contributors
#### Team : 4-2
#### Member 1
* Name : Rahul Reddy Yerva
* Class id : 59
#### Member 2
* Name : Kavin Kumar Arumugam
* Class id : 63
### Objective
1. [To Create Login (using OAuth client) and Register Page (using HTML 5 storage)](https://github.com/kaphc/CS5551_Team_4_2_LabAssignments/wiki/Lab-Assignment--1#oauth-login)
2. [To Create Home Page (a Mashup web page using knowledge service)]()
3. [To Design About and Contact Page]()
4. [Good User Interface]()
5. [Do Quality Check]()
6. [To Create GitHub Repository]()
7. [Use ZenHub for issues and icrements]()
8. [Create Wiki page]()
9. [design a class diagram]()
### Design and Screenshots/Code Snapshots
#### 1. [Login and Register Page](https://github.com/kaphc/CS5551_Team_4_2_LabAssignments/wiki/Lab-Assignment--1#oauth-login)
We have used OAuth 2.0 service from [Google](https://developers.google.com/identity/protocols/OAuth2) and [Facebook](https://developers.facebook.com/docs/facebook-login/web/) to login into home page.
##### Home Page
![](https://github.com/kaphc/CS5551_Team_4_2_LabAssignments/blob/master/Lab_Assignment_1/documentation/login_page.png)
##### Using Google OAuth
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
![](https://github.com/kaphc/CS5551_Team_4_2_LabAssignments/blob/master/Lab_Assignment_1/documentation/signup_page.png)
##### using HTML 5 Localstorage
![](https://github.com/kaphc/CS5551_Team_4_2_LabAssignments/blob/master/Lab_Assignment_1/documentation/localstorage.png)
#### 2. To Create Home Page
We have created a Mashup page using [Google Knowledge Graphs](https://developers.google.com/knowledge-graph/)
##### Home Page
![](https://github.com/kaphc/CS5551_Team_4_2_LabAssignments/blob/master/Lab_Assignment_1/documentation/home_page.png)
##### Home Page Result 1
![](https://github.com/kaphc/CS5551_Team_4_2_LabAssignments/blob/master/Lab_Assignment_1/documentation/home_page_result_1.png)
##### Home Page Result 2
![](https://github.com/kaphc/CS5551_Team_4_2_LabAssignments/blob/master/Lab_Assignment_1/documentation/home_page_result_2.png)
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
#### 3. [To Design About and Contact Page]()
* About page : Description about the project.
* Contact page : To display team information and link github lab assignment repository.
#### 4. [User Interface]()
To make a good design of the HTML pages using CSS3, JQuery etc.
#### 5. [Quality Check]()
Do quality check on JavaScript codes using JSLint tool.
#### 6. [To Create GitHub Repository]()
* Create a repository as "CS5551_teamname_labassignments".
* Create two directories in github as Source and Documentation.
#### 7. [Create ZenHub Tool Account]()
Create a board and make the project into three iterations, make at least 5 tasks and show the analytics graph.
#### 8. [Create Wiki page]()
#### 9. [Creatly Tool]()




