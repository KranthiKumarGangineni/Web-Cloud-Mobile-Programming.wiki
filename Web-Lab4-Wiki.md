Professor : Yug Yung Lee


**Team Member 1:**

`Name: Kranthi Kumar Gangineni`

`Mail Id: kgh68@mail.umkc.edu`

`Class Id : 5`

**Team Member 2:**

`Name : Venkata Bhavesh Reddy Polareddy`

`Mail Id: vp5dt@mail.umkc.edu`

`Class Id : 17`


**In this Lab2 of Mobile, we have 4 different Tasks.**

**Main UI:**
***

![](https://github.com/KranthiKumarGangineni/Web-Cloud-Mobile-Programming/blob/master/Labs/Lab4/Documentation/MainActivityUI.jpg)



**JAVA Code for Activity Transfer**
* Used OnClickListeners for all the Buttons present in the Main Activity.

![](https://github.com/KranthiKumarGangineni/Web-Cloud-Mobile-Programming/blob/master/Labs/Lab4/Documentation/MainActivityJAVA.PNG)



> **Storage** : Used Firebase File Storage and Firebase Database as well

> For this, we created a Project in Firebase and given permissions to read and write from Storage in Firebase.

> Database is also Configured with Read and Write access for this Task.

> **Service** : Used Camera & Media Feature for this case where user can click a Picture or Choose a Picture.

* Project Creation:

![](https://github.com/KranthiKumarGangineni/Web-Cloud-Mobile-Programming/blob/master/Labs/Lab4/Documentation/FBProjectCreation.PNG)

* GoogleServices JSON generated and kept under /app folder

![](https://github.com/KranthiKumarGangineni/Web-Cloud-Mobile-Programming/blob/master/Labs/Lab4/Documentation/FBRegisterApp.PNG)


* Modified Storage Rules

![](https://github.com/KranthiKumarGangineni/Web-Cloud-Mobile-Programming/blob/master/Labs/Lab4/Documentation/FBStorageRulesChange.PNG)


* Firebase Real Time Database Rules changed

![](https://github.com/KranthiKumarGangineni/Web-Cloud-Mobile-Programming/blob/master/Labs/Lab4/Documentation/FBDatabaseRulesChange.PNG)


> There will be 2 buttons initially in 'FIREBASE STORAGE' Activity.
1. CHOOSE Button --> To Choose from Gallery.
2. CLICK PIC Button --> To Click a Picture using Camera.
3. Once we show the Image on UI after above 2 steps, there will be a UPLOAD Button present to upload the image to firebase storage.

> UI for Firebase Activity

![](https://github.com/KranthiKumarGangineni/Web-Cloud-Mobile-Programming/blob/master/Labs/Lab4/Documentation/FBMainActivityUI.jpg)


* Added Required JARS for Firebase.

![](https://github.com/KranthiKumarGangineni/Web-Cloud-Mobile-Programming/blob/master/Labs/Lab4/Documentation/FirebaseJARS.PNG)


* On Click listeners for the 3 Methods.

![](https://github.com/KranthiKumarGangineni/Web-Cloud-Mobile-Programming/blob/master/Labs/Lab4/Documentation/FBActivityJAVA1.PNG)


* On Click of CHOOSE, we will use Implicit Intent 'ACTION_GET_CONTENT' to ask user to select Image from Gallery.


![](https://github.com/KranthiKumarGangineni/Web-Cloud-Mobile-Programming/blob/master/Labs/Lab4/Documentation/FBActivitySelectImageJAVA.PNG)



> For this we gave permission in AndroidManifest.xml
* Required Permissions added for APP.

`<!-- Adding Permissions for Internet, Storage, Camera -->`
    `<uses-permission android:name="android.permission.INTERNET" />`
    `<uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />`
    `<uses-permission android:name="android.permission.CAMERA"></uses-permission>`


* On Click of Picture, below method will be called, where INTENT is ACTION_IMAGE_CAPTURE.

![](https://github.com/KranthiKumarGangineni/Web-Cloud-Mobile-Programming/blob/master/Labs/Lab4/Documentation/FBActivityClickPicJAVA.PNG)


* For both of the Scenarios above, further step is using 'OnActivityResult' method by checking the INTENT Codes used and based on the INTENT data, fetching the Images and showing it in UI.


**JAVA code for OnActivityResult [Proper Comments are given in Each Step] :**
> Get the Image in form of BitMap & set it into ImageView
> Enabling the Visibility of 'UPLOAD' button after setting the Image.

![](https://github.com/KranthiKumarGangineni/Web-Cloud-Mobile-Programming/blob/master/Labs/Lab4/Documentation/FBActivityResultCode.PNG)


* Now, we will be using the FilePath Intent Data which the user choose from Gallery and save it to Firebase once user clicks on 'UPLOAD' Button.

> For this Case, we will be using StorageReference Class of Firebase which have different Listeners i.e. OnSuccessListener,OnFailureListener, OnProgressListener.
> OnSuccessListener, we will upload the Image and set a URL for the image in RealTimeDatabase.
> OnFailureListener, we will show a TOAST to user saying Upload Failed.
> OnProgressListener, we will show the user a ProgressBar of the % of Image Uploaded to Firebase.


![](https://github.com/KranthiKumarGangineni/Web-Cloud-Mobile-Programming/blob/master/Labs/Lab4/Documentation/FBActivityFileActivityResultJAVA.PNG)


* For Clicked Picture, we will be using the byteData of the Image & use same code as above to save the Image into FirebaseStorage.
> For this Scenario also, the Listeners will be same as above.


![](https://github.com/KranthiKumarGangineni/Web-Cloud-Mobile-Programming/blob/master/Labs/Lab4/Documentation/FBActivityClickPicActivityResultJAVA.PNG)



**How this works in UI ?**
***

* On CLICK PIC button, it will Enable CAMERA Feature of the Mobile and User can Click a Pic and Select OK.


![](https://github.com/KranthiKumarGangineni/Web-Cloud-Mobile-Programming/blob/master/Labs/Lab4/Documentation/FBImageClick.jpg)


* Upload Button will be visible as shown above and OnClick of Upload, we will be showing a Progress Bar like below & Once the Image upload is Successful, a TOAST will be displayed saying Image Upload is Successful.


![](https://github.com/KranthiKumarGangineni/Web-Cloud-Mobile-Programming/blob/master/Labs/Lab4/Documentation/ClickedPicUpload.jpg)


* On CHOOSE, app will interact with Phone Media to select a Picture, On Selecting a Picture & Click on UPLOAD UI will look like below.


![](https://github.com/KranthiKumarGangineni/Web-Cloud-Mobile-Programming/blob/master/Labs/Lab4/Documentation/ChoosenPicUpload.jpg)


**We uploaded 3 Images, and this is how the Firebase Storage looks**


![](https://github.com/KranthiKumarGangineni/Web-Cloud-Mobile-Programming/blob/master/Labs/Lab4/Documentation/ImagesSavedFB.PNG)


**Database storing the URL of each of the Stored File**


![](https://github.com/KranthiKumarGangineni/Web-Cloud-Mobile-Programming/blob/master/Labs/Lab4/Documentation/URLForImagesDatabase.PNG)


