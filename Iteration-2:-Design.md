# Team HPCS
[Seokhee Han](https://github.com/Han5420)

[Seoyeon Choi](https://github.com/Seoyeon1021)

[Kayeon Seon](https://github.com/kayeon2)

[Ricky Perez](https://github.com/rickyp51)

# Vision Statement
We would like to develop a consumer facing mobile application for patients with various
features that help them easily find the services they are looking for. Some of the features
that will be in the app include: providing the urgent Care wait times, Chat bot feature
(works from website Chat bot), Links to MyChart, Launch telemedicine visits within the
app, Pay bills within the app, and search for doctors in our system.

# Feature List
**Provide patients with a user friendly pleasing experience.**

* App will greet patients and give them local time and weather.
* App will be easy to use and will have a aesthetically pleasing theme. (background color,
accent colors, icons, etc.)
* Patients can check various health news through the app.
* Patients will have the option to check their health on a daily basis by completing a simple survey (similar to the ASU daily wellness screening).
* App will be able to link to Apple Health App (to list health information that emergency responders can use like health conditions, height, weight, etc.)
* App will be able to link to Android Health App (to list health information that emergency responders can use like health conditions, height, weight, etc.)

**Give patients quick and easy access to important Shannon pages & links.**

* Patients will be able to find Shannon's contact information quickly (phone number, email, etc.)
* App can provide patients with their prescriptions and allow patients to print them.
* Patients can view doctors schedules and be able to schedule appointments.
* Patients can search for nearby Clinics.
* Patients can see waiting times for urgent cares across San Angelo.
* Patients can view & pay their medical bills through the app.
* Patients can view their MyChart through the app.
* Patients can check hospital/urgent care visiting hours through an app.
* Patients can view doctors of different medical fields.

**Patients can be able to communicate with Shannon Chatbot.**

* Patients will be able to launch telemedicine visits through Chatbot after entering symptoms.
* Students attending ASU can receive medical treatment at a hospital/urgent near ASU by linking with the Shannon app and providing a valid OneCard.
* Patients can search for specific information on different medical fields(ex. Cardiology, Dermatology, Ear nose, and throat) and be provided with links to different resources provided by Shannon.

# UML Use Case Diagram
![Shannon Mobile App drawio (1)](https://user-images.githubusercontent.com/113733035/193372720-df6a7faa-3002-4c71-a246-26279658b14f.png)

# Key use-cases
**Searching for Doctors**
> User will select the "Search for Providers" and a list of doctors will appear, the user will then select which doctor they would like to see. A Mechanize script will execute to input information from user into Shannon website. The results will then be displayed to the user.

**View waiting times for treatment centers around San Angelo**
> User will click the "View Waiting Times" button and a script will execute that retrieves the most updated waiting times. The user will then be redirected to a page where they will be able to view the waiting times and also be able to re-update the times.

**View and pay bills online**
> User will click the "View My Bills" button and they will be prompted to login to their myChart. The user will then be able to view their bills in the app and also have an option to pay for it online.

# Sequence Diagrams
![Login Sequence Diagram drawio](https://user-images.githubusercontent.com/112724987/195468471-87a22d67-2085-4280-aae1-69f11a016d22.png)
![Chatbot Sequence Diagram drawio](https://user-images.githubusercontent.com/112724987/195468474-83676682-9a35-4b26-a6b8-7e2ecef9aa1a.png)


# Architecture
Our Main Stack includes: Python, Mechanize, Scrapy, Shannon Online Resources, and Bluescape.
Software: We will be using Python. Python is user-friendly programming language and it has a plethora of libraries that we can utilize to help us overcome any obstacles we may face. We will use mechanize to be able to pick apart certain aspects of Shannon websites so we can display information to users in a fast and efficient manner. Scapy paired with Mechanize lets us submit information from users on their behalf and display results they are looking for.
![Shannon Project](https://user-images.githubusercontent.com/112724987/198154629-8d8c7da3-5795-44d8-b3e5-9c8c00160277.jpg)

# UML Class diagram
![UML_Class_Diagram drawio](https://user-images.githubusercontent.com/112724987/198150188-ff95f549-c89a-476b-8a93-c640d10c83b2.png)


# Project Timeline

![Project_Timeline](https://user-images.githubusercontent.com/112724987/198150200-d6475081-a7a5-400e-8e26-13801c2fd0d3.png)

