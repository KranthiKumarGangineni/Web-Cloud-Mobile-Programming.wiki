Professor: Yug Yung Lee

**Team Member 1:**

`Name: Kranthi Kumar Gangineni`

`Mail Id: kgh68@mail.umkc.edu`

`Class Id : 5`


**Team Member 2:**

`Name : Polareddy Venkata Bhavesh Reddy`

`Mail Id: vp5dt@mail.umkc.edu`

`Class Id : 17`


**TASK: To create a Course Registration Page**
***


**1) Student Login/Registration Page:**

Created a Login/ Registration Page for the Student to LogIn using "**LocalStorage**"

Below is the UI created for the Student Login.

![](https://github.com/KranthiKumarGangineni/Web-Cloud-Mobile-Programming/blob/master/Labs/Lab1/Documentation/MainLoginPage.PNG)

**Html Code Link:** https://github.com/KranthiKumarGangineni/Web-Cloud-Mobile-Programming/blob/master/Labs/Lab1/Source/StudentLoginPage.html

Basic Validations are done to check for the Input fields using Jquery and we are showing Proper Error/ Success messages for different cases as below:

_Case 1: Fields are Empty_

![](https://github.com/KranthiKumarGangineni/Web-Cloud-Mobile-Programming/blob/master/Labs/Lab1/Documentation/EmptyFields.PNG)

_Case 2: Only Password is Empty_

![](https://github.com/KranthiKumarGangineni/Web-Cloud-Mobile-Programming/blob/master/Labs/Lab1/Documentation/PasswordEmpty.PNG)

_Case 3: Successful Registration_

![](https://github.com/KranthiKumarGangineni/Web-Cloud-Mobile-Programming/blob/master/Labs/Lab1/Documentation/SuccessfulRegistration.PNG)

_Case 4: Invalid Credentials_

![](https://github.com/KranthiKumarGangineni/Web-Cloud-Mobile-Programming/blob/master/Labs/Lab1/Documentation/InvalidCredentials.PNG)


Coming to the coding Part, we are calling a Function as shown below which will do all the Required Validations and shows Successful/ Error messages and saves data to localstorage if there are no errors.

![](https://github.com/KranthiKumarGangineni/Web-Cloud-Mobile-Programming/blob/master/Labs/Lab1/Documentation/SaveLoginCode.PNG)


Once the Registration is Successful, the below code will check if the registered user credentials are matching or not when he tries to Login, On Successful Login only we will lead to CourseRegistration Page.

![](https://github.com/KranthiKumarGangineni/Web-Cloud-Mobile-Programming/blob/master/Labs/Lab1/Documentation/VerifyLoginCode.PNG)


***

**2) Course Registration Page:**

Once the User Logged In Successfully, we will be navigating the Student to Course Registration Page which looks like below.

![](https://github.com/KranthiKumarGangineni/Web-Cloud-Mobile-Programming/blob/master/Labs/Lab1/Documentation/CourseRegistrationPage.PNG)


We have different Cases in the page:

> Choosing Education Level

> Choosing the Semester

**Ex:** 

![](https://github.com/KranthiKumarGangineni/Web-Cloud-Mobile-Programming/blob/master/Labs/Lab1/Documentation/Dropdown1.png)

) Choosing the Year to Enroll

> Choosing the Career Option

**Ex:**

![](https://github.com/KranthiKumarGangineni/Web-Cloud-Mobile-Programming/blob/master/Labs/Lab1/Documentation/Dropdown2.png)


We are using Angular Js to iterate the Dropdown list as shown in below code:

![](https://github.com/KranthiKumarGangineni/Web-Cloud-Mobile-Programming/blob/master/Labs/Lab1/Documentation/ListIteration.PNG)

