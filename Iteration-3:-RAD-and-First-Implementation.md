# 1. Introduction
***

**i. Purpose of the system**

The purpose of our Shannon Health Mobile app is to provide patients with easy access to various aspects of the Shannon Health ecosystem and serve as a tool to help patients efficiently find the answers they are looking for.

**ii. Scope**

Our goal with this project is to be a "one stop shop" for patients to easily have access to all the resources and tools Shannon has to offer. This can be (in partly) achieved by:

* Providing patients with a user friendly, pleasing experience.
* Giving patients quick and easy access to important Shannon links & landing pages.
* Supply patients with Doctor information/ helping find a Doctor right for them.
* Showing all Shannon locations and wait times for convenience.

**iii. Objectives and success criteria of the project**

* The success criteria of the project is that the client (Shannon) finds the app suitable and is held to all the standards they were looking for.
* Make the app as easy to use for older users as well as the average user.
* Provide patients with a reliable, robust system to fulfill all their needs as a patient.

**iv. Definitions, acronyms, and abbreviations**

Nearby Clinics - The Shannon Health app will use the phones location services to find out where they are currently located. The app will then map out all the Shannon Locations and show you which clinic is the closest by.

ChatBot - The chat bot is a robotic helper which you would be able to communicate with. The chat bot would be able to redirect or provide patients with the resources they are looking for.

Contact Us - Patients will be able to easily find Shannon's contact information for quick help (phone number, email, address, etc.)

Check waiting times - Patients will be able to quickly view all the wait times for various clinics to help them decide which will be the quickest to see them.


**v. References**

* https://kotlinlang.org/docs/multiplatform-mobile-getting-started.html
* https://firebase.google.com/docs

**vi. Overview**

The Shannon Health app will provide patients with various features that help them easily find the services or resources they are looking for. Features such as providing the urgent Care wait times, Chat bot feature, Links to MyChart, Launching telemedicine visits, Paying bills within the app, and search for doctors in the Shannon Medical system. 



# 2. Current system
***
Our current system is designed to provide a user friendly experience that makes it easier to navigate the services that Shannon provide. Our system is being created to be an enhanced and expanded version of the "Shannon on Demand" app that already exists today. We would like to keep the current functionality of the existing application, but the goal of the current system is to create an application system that adds functions such as a chatbot, finding a nearby Shannon hospital, and quickly finding a doctor, seeing waiting times, etc.

# 3. Proposed system
***
**i. Overview**
- Login
- Main page
- View prescription
- MyChart in-app
- View bill/Pay online
- Urgent care page
- Check daily health news


**ii. Functional Requirements**
- The system should let patients be able to log in to their accounts.
- The system should access the patient’s information they want by using the chatbot system.
- The system should check patients’ information and print their medical certificates.  
- The system should show health-related news and check nearby clinics for the patients.
- The system should let patients view & pay their medical bills through the app.
- The system should let patients view their My chart through the app.
- The system should let patients view their waiting time and make reservations for meetings.


**iii. Non functional Requirements**

   a. Usability
     -	The system should check that the email is valid.
     -	To create a Shannon account, the user should get a certification mail within 3 minutes.
     -	If an account already exists, the user should be able to log in within 1 minute.
     -	If the login is successful, the user should be able to access the main page within 5 seconds.
   
   b. Reliability
     -	The user must be able to log in without failure.
     -	If the user is interrupted, the user must exit the program or provide a pop-up window with an explanation that the request cannot be found.
     -	The User must be able to move to the correct position when they click the button
   
   c. Performance
     -	The user must be able to access each page within 5 seconds.

   d. Supportability
     -	The purpose of this application is to provide a more readable and simpler service. This application is built to support the Android mobile 
        operating system by default and requires that the device support a minimum of Android 5.0 or higher.
   
   e. Implementation
     -	Must run on all Android mobile devices with a minimum of 5.0(Lollipop) or higher.

   f. Interface
     -	The entire interface of this application is implemented through Android Studio.
        Android Studio is an integrated development environment created by Google based on JetBrains' IntelliJ IDEA for Android app development.

   g. Packaging
     -	The basic packaging of this application will be made to the specifications of Android mobile devices. In addition, as an IDE to test all of 
        this, Android Studio will be utilized, which will allow you to install and utilize the completed application of the .apk extension on the 
        user's device.
	 
   h. Legal
     -	Protecting user privacy is more important than anything else. Developers should be careful when processing personal information. And also have a 
        "non-reciprocal" license or open source licensing.

**iv. System Models**

    a. Scenarios 
![Scenarios](https://user-images.githubusercontent.com/112724987/200454051-657b2112-4290-48df-9fc1-6f5f5a2fc480.jpg)

    b. UML Case Diagram
![UML Use Case Diagram](https://user-images.githubusercontent.com/112724987/200454272-2188f3d0-6285-4861-94b1-585e3a7b95db.png)

    c. Dynamic Model
 ![dynamic_model](https://user-images.githubusercontent.com/112724987/200454355-745fa72d-dc5b-46f3-bbee-eee670ad9fc4.jpg)

    d. Object Model  
![UML_Class_Diagram drawio](https://user-images.githubusercontent.com/112724987/200454623-17e9ab9c-6151-4d6f-b8d3-ee54026ba944.png)

    e. User interface—navigational paths and screen mock-ups
![UI_Design](https://user-images.githubusercontent.com/112724987/200989255-ec7b795a-c85d-4ac3-b432-29d5daee254c.jpg)

# 4. Glossary
***
Nearby Clinics - The Shannon Health app will use the phones location services to find out where they are currently located. The app will then map out all the Shannon Locations and show you which clinic is the closest by.

ChatBot - The chat bot is a robotic helper which you would be able to communicate with. The chat bot would be able to redirect or provide patients with the resources they are looking for.

Contact Us - Patients will be able to easily find Shannon's contact information for quick help (phone number, email, address, etc.)

Check waiting times - Patients will be able to quickly view all the wait times for various clinics to help them decide which will be the quickest to see them.

Check prescription - Patient will be able to check their prescription and also be able to pay for their prescription. User will also be able to check the status of their order.

Search for Doctor - Patients will be able to search for doctors in a specific medical field.