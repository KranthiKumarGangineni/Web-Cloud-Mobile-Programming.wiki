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