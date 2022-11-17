# 1. Introduction
***

**i. Purpose of the system**

The purpose of our Shannon Health Mobile app system is to provide patients with easy access to various aspects of the Shannon Health ecosystem and serve as a tool to help patients efficiently find the answers they are looking for.

**ii. Design goals**

Our design goal with this project is to be a "one stop shop" for patients to easily have access to all the resources and tools Shannon has to offer.

**iii. Definitions, acronyms, and abbreviations**

Nearby Clinics - The Shannon Health app will use the phones location services to find out where they are currently located. The app will then map out all the Shannon Locations and show you which clinic is the closest by.

ChatBot - The chat bot is a robotic helper which you would be able to communicate with. The chat bot would be able to redirect or provide patients with the resources they are looking for.

Contact Us - Patients will be able to easily find Shannon's contact information for quick help (phone number, email, address, etc.)

Check waiting times - Patients will be able to quickly view all the wait times for various clinics to help them decide which will be the quickest to see them.

**iv. References**
* https://kotlinlang.org/docs/multiplatform-mobile-getting-started.html
* https://firebase.google.com/docs

**v. Overview**

The Shannon Health app will provide patients with various features that help them easily find the services or resources they are looking for. Features such as providing the urgent Care wait times, Chat bot feature, Links to MyChart, Launching telemedicine visits, Paying bills within the app, and search for doctors in the Shannon Medical system.

# 2. Current software architecture
***

# 3. Proposed software architecture
***

**i. Overview**

**ii. Subsystem decomposition**

![Subsystem_Decomposition](https://user-images.githubusercontent.com/112724987/202319064-d991761e-732d-4658-a838-de1b3e4e89e5.png)

**iii. Hardware/software mapping**

![Hardware_software_mapping](https://user-images.githubusercontent.com/112724987/202321490-28041c84-4173-4e22-b2ec-79321cddc360.png)

**iv. Persistent data management**

![Persistent data management](https://user-images.githubusercontent.com/112724987/202325120-3c3db5fe-de5d-4656-9f4a-4fd7fca7a1a3.png)

**v. Access control and security**

![Access Matrix drawio](https://user-images.githubusercontent.com/113733035/202326599-dce711e4-56ce-4587-aa47-c572744bcdd1.png)

**vi. Global software control**

We will build each component/function separately to allow for modularity and organization. Once we have completed and tested our individual components to our satisfaction we will then tie it all together using a screen manager. The user will start off in the login page and they will be able to navigate the various parts of the system by interacting with different buttons and their corresponding functions. For example while in the login page the user will be able to check the nearby clinics. Once the user clicks the nearby clinics button the screen manager will then take the user to the nearby clinics page where they would be able to input their geographical data to see what clinics are nearby.  

**vii. Boundary conditions**

Startup Condition -

When the system is initialized the screen manager will run and it will load the login page/function. While in the login page function the user will only have access to the login page function (aside from the check nearby clinics & create account functions). This is to ensure the safety of other users and the overall safety of the app. Once they are successfully logged on or have created an account they will be redirected to the homepage where they will have access to the rest of the system/components.

Shutdown Condition -

Like all other apps on android and iOS, the user will be able to shutdown the app by entering their OS's app manager and closing the application manually. Additionally users will be able to log out of the app which will bring them back to the login function page where they will be able to log back in or log into a different account.

Error Behavior -

If the user is to run into an error, the system will log the error and display an error message to the user. The user will then be redirected to the last page they were on before they encountered the error, if the issue persists the user will have the option to report the error to the developer and the app will restart. 

# 4. Subsystem services
***
![chatbot_subsystem](https://user-images.githubusercontent.com/112724987/202327172-f3a4411c-e46f-4339-a9f3-bc038ba465fc.png)

![menu_subsystem](https://user-images.githubusercontent.com/112724987/202328419-8b92eb7b-6965-4f87-a95a-74cf544cc971.png)
* Glossary

Nearby Clinics - The Shannon Health app will use the phones location services to find out where they are currently located. The app will then map out all the Shannon Locations and show you which clinic is the closest by.

ChatBot - The chat bot is a robotic helper which you would be able to communicate with. The chat bot would be able to redirect or provide patients with the resources they are looking for.

Contact Us - Patients will be able to easily find Shannon's contact information for quick help (phone number, email, address, etc.)

Check waiting times - Patients will be able to quickly view all the wait times for various clinics to help them decide which will be the quickest to see them.

Check prescription - Patient will be able to check their prescription and also be able to pay for their prescription. User will also be able to check the status of their order.

Search for Doctor - Patients will be able to search for doctors in a specific medical field.

* Appendix. Project Plan

![Project_Plan](https://user-images.githubusercontent.com/112724987/202288883-c6000d49-5965-413b-90d9-1d4de67cebb2.png)
