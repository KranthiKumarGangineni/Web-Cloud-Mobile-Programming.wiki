**Team Member 1:**

`Name: Kranthi Kumar Gangineni`

`Mail Id: kgh68@mail.umkc.edu`

`Class Id : 5`

**Team Member 2:**

`Name : Venkata Bhavesh Reddy Polareddy`

`Mail Id: vp5dt@mail.umkc.edu`

`Class Id : 17`


**In this Lab of Mobile, we have 4 Different Tasks.**


***

TASK 1: Login, Registration Screen ( Used SQLite Database), Twitter Login (Social Login)

***

Created a Registration Screen with fields as shown below,


![](https://github.com/KranthiKumarGangineni/Web-Cloud-Mobile-Programming/blob/master/Labs/Lab3/Documentation/RegisterScreen.jpg)


> Required Validations are made once the user clicks on 'Sign Up' button.
* Fields should not be Empty
* Email Id should match with Regexp [^(.+)@(.+)$]
* Password and Confirm Password should match
* Email Id passed should not register before.


**Code Snippet for Registration Activity:**

![](https://github.com/KranthiKumarGangineni/Web-Cloud-Mobile-Programming/blob/master/Labs/Lab3/Documentation/RegistrationCodeSnippet.PNG)


**Reset Button just resets all the fields**

`public void reset(View view){`
        `registerFirstName.setText("");`
        `registerLastName.setText("");`
        `registerEmail.setText("");`
        `registerPassword.setText("");`
        `registerConfirmPassword.setText("");`
        `displayText.setText("");`
        `displayText.setVisibility(View.INVISIBLE);`
    `}`


> Successful SignUp


![](https://github.com/KranthiKumarGangineni/Web-Cloud-Mobile-Programming/blob/master/Labs/Lab3/Documentation/SuccessfulSignUp.jpg)


**DatabaseHelper Interaction [SQLite]:**

We are using Android's SQLite Database to save the User Information during SignUp and also using the same when someone tries to login to the application.


**Code Snippet for Database helper:**


![](https://github.com/KranthiKumarGangineni/Web-Cloud-Mobile-Programming/blob/master/Labs/Lab3/Documentation/DatabaseHelperCode.PNG)


* First, we will be creating a Database
* Then, we will be creating a Table with the Required Columns.
* Then, we will write to database if any valid user is trying to Register.

On SignUp click we will be using 'checkIfUserExist' method below to check if user already exist, if user already exist then we will throw a error.


![](https://github.com/KranthiKumarGangineni/Web-Cloud-Mobile-Programming/blob/master/Labs/Lab3/Documentation/DatabaseHelperCode1.PNG)


Navigation to 'Login' screen button is present in the Register screen.



**Created LoginScreen to allow user to Login to the App,**


![](https://github.com/KranthiKumarGangineni/Web-Cloud-Mobile-Programming/blob/master/Labs/Lab3/Documentation/LoginScreen.jpg)


* Basic Validations like fields should not be empty are done first before checking if the user already registered or not.
* We will be checking if the emailId is present or not
* If email Id exists, then we will check if the password is matching or not for that user.
* Then, we will allow the user into the application, else we will be throwing errors 


Code Snippet:

![](https://github.com/KranthiKumarGangineni/Web-Cloud-Mobile-Programming/blob/master/Labs/Lab3/Documentation/LoginCodeSnippet.PNG)


We will be using SQLite database to check for the Valid user.


> If user haven't registered yet

![](https://github.com/KranthiKumarGangineni/Web-Cloud-Mobile-Programming/blob/master/Labs/Lab3/Documentation/SignUpError.jpg)

> If password is Incorrect

![](https://github.com/KranthiKumarGangineni/Web-Cloud-Mobile-Programming/blob/master/Labs/Lab3/Documentation/InvalidPasswordError.jpg)


**Twitter Login**

Used, same Twitter API Keys which are Generated for Web Lab2

![](https://github.com/KranthiKumarGangineni/Web-Cloud-Mobile-Programming/blob/master/Labs/Lab3/Documentation/UsingTwitterAPIKeys.PNG)

* Those keys are kept in 'string.xml' file

![](https://github.com/KranthiKumarGangineni/Web-Cloud-Mobile-Programming/blob/master/Labs/Lab3/Documentation/APIKeys.PNG)


* Required Imports

![](https://github.com/KranthiKumarGangineni/Web-Cloud-Mobile-Programming/blob/master/Labs/Lab3/Documentation/RequiredLibs.PNG)


* Created a 'TwitterLoginButton' in Login activity screen, and writter code in LoginActivity once the user clicks on 'Twitter Login' button.

![](https://github.com/KranthiKumarGangineni/Web-Cloud-Mobile-Programming/blob/master/Labs/Lab3/Documentation/LoginTwitterCodeSnippet.PNG)


* On Click of Twitter Login, it will redirect to twitter app to request for Login Credentials,

![](https://github.com/KranthiKumarGangineni/Web-Cloud-Mobile-Programming/blob/master/Labs/Lab3/Documentation/TwitterCredentials.jpg)

* Authenticating the Twitter app,

![](https://github.com/KranthiKumarGangineni/Web-Cloud-Mobile-Programming/blob/master/Labs/Lab3/Documentation/TwitterAuth.jpg)


* On Successful Login, below UI will be displayed with a Greeting at the Top showing Logged In user's Twitter username.


![](https://github.com/KranthiKumarGangineni/Web-Cloud-Mobile-Programming/blob/master/Labs/Lab3/Documentation/TwitterGreeting.jpg)


***

**Task 2: Home Screen, Guardian API**

***

It have two buttons, one for Machine Learning API using Phone's Hardware feature Camera and Other is Guardian News API.

> Guardian API is used to search for top 10 news based on Input text.

* First, registered for Guardian API,

![](https://github.com/KranthiKumarGangineni/Web-Cloud-Mobile-Programming/blob/master/Labs/Lab3/Documentation/GuardianAPIKey1.PNG)


* Successful registration will send an email with a Key, which will be used in API.

![](https://github.com/KranthiKumarGangineni/Web-Cloud-Mobile-Programming/blob/master/Labs/Lab3/Documentation/GuardianAPIKeySuccess.PNG)


**Code Snippet:**

![](https://github.com/KranthiKumarGangineni/Web-Cloud-Mobile-Programming/blob/master/Labs/Lab3/Documentation/GuardianAPICode.PNG)



**To fetch JSON**

![](https://github.com/KranthiKumarGangineni/Web-Cloud-Mobile-Programming/blob/master/Labs/Lab3/Documentation/GuardianAPIJSONFetch.PNG)


> On Click of Guardian API Button,

![](https://github.com/KranthiKumarGangineni/Web-Cloud-Mobile-Programming/blob/master/Labs/Lab3/Documentation/GuardianAPIMain.jpg)


> Inputted 'cricket' as searchteam and got below results,


![](https://github.com/KranthiKumarGangineni/Web-Cloud-Mobile-Programming/blob/master/Labs/Lab3/Documentation/SearchTextGuardian.jpg)

![](https://github.com/KranthiKumarGangineni/Web-Cloud-Mobile-Programming/blob/master/Labs/Lab3/Documentation/GuardianOutput.jpg)


> On Click of any of the List view, we will be showing the webURL in a browser. For this we used HashTable to store the
News Title along with WebURL. On Click of any of the Title, we will get the value (WebURL) based on the Key (News Title) from the HashTable that is created in code when the ListView is loaded.


![](https://github.com/KranthiKumarGangineni/Web-Cloud-Mobile-Programming/blob/master/Labs/Lab3/Documentation/GuardianOnClick.jpg)


***
**Task 3: Machine Learning API ( Watson Visual Recognition) along with Camera Feature:**
***

> For Watson Visual Recognition, created a Project and generated credentials to use in code.


![](https://github.com/KranthiKumarGangineni/Web-Cloud-Mobile-Programming/blob/master/Labs/Lab3/Documentation/MachineLearningMain.jpg)


![](https://github.com/KranthiKumarGangineni/Web-Cloud-Mobile-Programming/blob/master/Labs/Lab3/Documentation/WatsonCredentials.PNG)


* Added Required Libraries to the build.gradle
* Added Key in strings.xml file.
* Created activity to take a Picture
* Added permissions in AndroidManifest.xml 
* Used Watson 'CameraHelper' to use Phone's camera Feature.


> **Code Snippet for Watson API and Camera:**

![](https://github.com/KranthiKumarGangineni/Web-Cloud-Mobile-Programming/blob/master/Labs/Lab3/Documentation/MLCode1.PNG)


![](https://github.com/KranthiKumarGangineni/Web-Cloud-Mobile-Programming/blob/master/Labs/Lab3/Documentation/MLCode2.PNG)



> On Click of 'Take a Picture'


![](https://github.com/KranthiKumarGangineni/Web-Cloud-Mobile-Programming/blob/master/Labs/Lab3/Documentation/Permissions.jpg)


> Once the user takes a Pic, and click on 'Ok'


![](https://github.com/KranthiKumarGangineni/Web-Cloud-Mobile-Programming/blob/master/Labs/Lab3/Documentation/TakingPic.jpg)


> It will interact with Watson Visual Recognition API by passing the Image and shows the result as below,


![](https://github.com/KranthiKumarGangineni/Web-Cloud-Mobile-Programming/blob/master/Labs/Lab3/Documentation/WatsonOutput.jpg)

