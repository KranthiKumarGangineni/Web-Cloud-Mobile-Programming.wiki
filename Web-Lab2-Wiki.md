**Team Member 1:**

`Name: Kranthi Kumar Gangineni`

`Mail Id: kgh68@mail.umkc.edu`

`Class Id : 5`

**Team Member 2:**

`Name : Venkata Bhavesh Reddy Polareddy`

`Mail Id: vp5dt@mail.umkc.edu`

`Class Id : 17`


**Main UI:**


![](https://github.com/KranthiKumarGangineni/Web-Cloud-Mobile-Programming/blob/master/Labs/Lab2/Documentation/MainHomeScreen.PNG)

We used Navigation bar, where in One screen we can navigate to all the Tasks.


**Task1: Create a Web Application for YouTube API:**
***

Using YouTube API we will be searching for the Videos based on the Input text.
For this, created an App in developers.google.com and created and Enabled YouTube API for the App and got the Token by which we can access the YouTube API.


Creating App:


![](https://github.com/KranthiKumarGangineni/Web-Cloud-Mobile-Programming/blob/master/Labs/Lab2/Documentation/CreatingAppForYouTubeAPI.PNG)


Enabling API:


![](https://github.com/KranthiKumarGangineni/Web-Cloud-Mobile-Programming/blob/master/Labs/Lab2/Documentation/EnableYouTubeAPI.PNG)


Generated Token:


![](https://github.com/KranthiKumarGangineni/Web-Cloud-Mobile-Programming/blob/master/Labs/Lab2/Documentation/GeneratedCredentials.PNG)


**Main UI:**


![](https://github.com/KranthiKumarGangineni/Web-Cloud-Mobile-Programming/blob/master/Labs/Lab2/Documentation/YouTubeSearchMain.PNG)

> Error Validations (Text if Empty, If No Records found for the Input)

![](https://github.com/KranthiKumarGangineni/Web-Cloud-Mobile-Programming/blob/master/Labs/Lab2/Documentation/YouTubeError1.PNG)


![](https://github.com/KranthiKumarGangineni/Web-Cloud-Mobile-Programming/blob/master/Labs/Lab2/Documentation/YouTubeError2.PNG)


> Valid Output


![](https://github.com/KranthiKumarGangineni/Web-Cloud-Mobile-Programming/blob/master/Labs/Lab2/Documentation/YouTubeOutput.PNG)


**Code Snippet for Js and Html:**


![](https://github.com/KranthiKumarGangineni/Web-Cloud-Mobile-Programming/blob/master/Labs/Lab2/Documentation/YouTubeJsCode.PNG)


![](https://github.com/KranthiKumarGangineni/Web-Cloud-Mobile-Programming/blob/master/Labs/Lab2/Documentation/CodeSnippetHtml.PNG)


**Task 2: Tic Tac Toe:**
***

For this we built a Tic Tac Toe game using 3 * 3 Grid and 2 players using Angular Js.

**Main UI:**

![](https://github.com/KranthiKumarGangineni/Web-Cloud-Mobile-Programming/blob/master/Labs/Lab2/Documentation/TicTacToeMain.PNG)


**Rules (Modal Box):**


![](https://github.com/KranthiKumarGangineni/Web-Cloud-Mobile-Programming/blob/master/Labs/Lab2/Documentation/Rules.PNG)


**Once player is won based on the rules, we will be showing a alert and a Text Message as well**


![](https://github.com/KranthiKumarGangineni/Web-Cloud-Mobile-Programming/blob/master/Labs/Lab2/Documentation/TicTacToeWinAlert.PNG)


![](https://github.com/KranthiKumarGangineni/Web-Cloud-Mobile-Programming/blob/master/Labs/Lab2/Documentation/TicTacToeWinner.PNG)


**Task 3: Twitter Friends List**
***

Created a App in Twitter API,


![](https://github.com/KranthiKumarGangineni/Web-Cloud-Mobile-Programming/blob/master/Labs/Lab2/Documentation/CreatingTwitterApp.PNG)


From the Token & Secret, following Twitters developer site rules, we generated a Encoded Authenticated String online like below:


![](https://github.com/KranthiKumarGangineni/Web-Cloud-Mobile-Programming/blob/master/Labs/Lab2/Documentation/TwitterAuthGeneration.PNG)


![](https://github.com/KranthiKumarGangineni/Web-Cloud-Mobile-Programming/blob/master/Labs/Lab2/Documentation/TwitterAuthOutput.PNG)


Imported Required Modules as we built Twitter friends list app using Express Js along with Angular Js


![](https://github.com/KranthiKumarGangineni/Web-Cloud-Mobile-Programming/blob/master/Labs/Lab2/Documentation/RequiredModulesImport.PNG)


**Express JS code:**

![](https://github.com/KranthiKumarGangineni/Web-Cloud-Mobile-Programming/blob/master/Labs/Lab2/Documentation/ExpressJsCode.PNG)


**If there are No friends found we will be throwing a Error:**

![](https://github.com/KranthiKumarGangineni/Web-Cloud-Mobile-Programming/blob/master/Labs/Lab2/Documentation/TwitterError.PNG)


Else, using D3 JS we will be showing Output like below,


![](https://github.com/KranthiKumarGangineni/Web-Cloud-Mobile-Programming/blob/master/Labs/Lab2/Documentation/TwitterOutput.PNG)