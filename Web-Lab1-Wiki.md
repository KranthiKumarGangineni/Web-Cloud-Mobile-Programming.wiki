Professor: Yug Yung Lee

Team Id: 11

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

> Choosing the Year to Enroll

> Choosing the Career Option

**Ex:**

![](https://github.com/KranthiKumarGangineni/Web-Cloud-Mobile-Programming/blob/master/Labs/Lab1/Documentation/Dropdown2.png)


We are using Angular Js to iterate the Dropdown list as shown in below code:

![](https://github.com/KranthiKumarGangineni/Web-Cloud-Mobile-Programming/blob/master/Labs/Lab1/Documentation/ListIteration.PNG)


Once the Student selects the desired options and Clicks on Button "Search for My Courses", a UI will be displayed like below, where available courses are displayed as a collapsible div's (Using Bootstrap we built all the UI's):


![](https://github.com/KranthiKumarGangineni/Web-Cloud-Mobile-Programming/blob/master/Labs/Lab1/Documentation/CoursesSearch.PNG)


_Case 1: On Click of any of the Course_

![](https://github.com/KranthiKumarGangineni/Web-Cloud-Mobile-Programming/blob/master/Labs/Lab1/Documentation/OnClickCourse1.PNG)


It have different Sections (In any Course selected)

> Course Descriptions (Which we can see from above Image)

> Link/Image click to enroll for Course (Which we can see from above Image)

> Instructors Information (Reviews, Ratings, Other Info)

> Course Timings, Details, Credit Hours etc..

> Course prerequisites

> Similar Courses Online

Above 4 Details will be like below:

![](https://github.com/KranthiKumarGangineni/Web-Cloud-Mobile-Programming/blob/master/Labs/Lab1/Documentation/Course2ClickOtherInfo.PNG)


_Case 2: On Click of any Prerequisite_

On Click of any Prerequisite, a Modal Box will be displayed with the Course description and number of Credit hours for the Course.


![](https://github.com/KranthiKumarGangineni/Web-Cloud-Mobile-Programming/blob/master/Labs/Lab1/Documentation/ModalBoxPreReq.PNG)

Here, we are using Bootstrap Modal box classes which are handling the required Display.


_Case 3 : Ratings of the Instrcutor_

When we hover on the 'Top Review for Instructor', we will be showing the top Review of the Instructor (We are using title attribute for this)


![](https://github.com/KranthiKumarGangineni/Web-Cloud-Mobile-Programming/blob/master/Labs/Lab1/Documentation/Ratings.png)


_Case 4 : On Click of Online Courses_

We will be navigating to similar Online Courses.

![](https://github.com/KranthiKumarGangineni/Web-Cloud-Mobile-Programming/blob/master/Labs/Lab1/Documentation/OnlineCourses.png)


_Case 5 : On Click of any Course Image/ Link_

We will be leading to Course Enrollment Page which will look like below,

![](https://github.com/KranthiKumarGangineni/Web-Cloud-Mobile-Programming/blob/master/Labs/Lab1/Documentation/CoursesEnroll.PNG)


**3) Course Enrollment:**


As seen above, is the UI for Course Enrollment,
On Click of Enroll, we will be displaying a Success message saying the Student Successfully enrolled into the Course and a Enroll button will be changed to 'Drop' button where the Student can be able to drop from the course.


**Successful Enrollment:**

![](https://github.com/KranthiKumarGangineni/Web-Cloud-Mobile-Programming/blob/master/Labs/Lab1/Documentation/SuccesssFullEnrolling.PNG)


**Successful Dropping**

![](https://github.com/KranthiKumarGangineni/Web-Cloud-Mobile-Programming/blob/master/Labs/Lab1/Documentation/SuccessFullDropping.PNG)


Code for this Enroll/ Drop and Seats change is written using Angular Js like below,

  `// Function to Enroll/Drop for a Course`
    `$scope.enrollOrDrop = function (event) {`
        `$scope.modifiedSeats = [];`

        `// If Event is Enroll, then Modifying the Available Seats`
        `if(event.target.innerHTML == 'Enroll'){`
            `$scope.availableSeats.forEach(function (value) {`
                `if(value.text == 'Available Seats'){`
                    `// Decreasing the Available Seats`
                    `value.seats = value.seats-1;`
                `}`
                `$scope.modifiedSeats.push(value);`
            `});`
            `$scope.availableSeats = $scope.modifiedSeats;`
            `// Showing a Success Message`
            `$("#successEnrolling").text("Congrats, You have Successfully Enrolled into the Course");`
            `// Changing the Button text to Drop`
            `$("#course1Enroll").text('Drop');`
        `}else{`
            `// Else, if Button Event is Drop`
            `$scope.availableSeats.forEach(function (value) {`
                `if(value.text == 'Available Seats'){`
                    `// Increasing the Available Seats on Click of Drop`
                    `value.seats = value.seats+1;`
                `}`
                `$scope.modifiedSeats.push(value);`
            `});`
            `$scope.availableSeats = $scope.modifiedSeats;`
            `// Showing Success message of Dropping the class`
            `$("#successEnrolling").text("Congrats, You have Successfully Dropped from the Course");`
            `// Changing the button text to Enroll`
            `$("#course1Enroll").text('Enroll');`
        `}`
    `};`


Proper comments are given in each Html as well as the Javascript Code.

We have a Navigation Bar at the Top, with Greetings to Students and a SignOut button.

On Click of SignOut Student will be navigated to Login Page again.

`$scope.signOut = function () {`
        `window.location = "StudentLoginPage.html";`
    `};`

Greetings in the Navigation bar is formed based on the LocalStorage EmailId as below:


![](https://github.com/KranthiKumarGangineni/Web-Cloud-Mobile-Programming/blob/master/Labs/Lab1/Documentation/GuestFreetingFunction.PNG)


**Checked for the Page Responsiveness as well by changing the size in browser, as we are using Completely Bootstrap responsive classes, the Page is very responsive.**