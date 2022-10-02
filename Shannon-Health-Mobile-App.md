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

# UI Sketches
![Shannon_UI_Design](https://user-images.githubusercontent.com/112724987/193436320-6988e153-dc18-457f-b862-de82527b81e0.png)
ches

# Key use-cases
**Searching for Doctors**
* User will select the "Search for Providers"
* Python Scrapy script will run to scrape website
* Information will be displayed to user
* User will input information into form
* Mechanize script will run to input information from user into online form
* Scrapy script will run to scrape results
* Results will be displayed to user

# Architecture
**Packages**
* Python
* Mechanize
* Scrapy 

**Frameworks**
* Shannon Health Website
* Shannon MyChart
* Bluescape
