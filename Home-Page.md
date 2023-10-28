# Home Page 


## Abstract
For this sprint, Sub-team #3 was responsible for creating a homepage area for the Tutoring application. In this particular section of the app, we focused on building a user-friendly experience tailored to students' preferences, classes, and their primary focus in order to help them achieve their desired goals. We implemented interactive features and algorithms to match students with the most compatible tutors as possible.

## Introduction
As current struggling students from UPRM, some classes can be quite challenging, especially when time management, professors, and other classes can interfere with one’s learning experience. Some universities can try and help students by giving tutoring services, yet the way they advertise this system is not always the best. Only a few students notice the emails out of the many daily ones, and most students say these services go unnoticed by them. Not only is sometimes finding out about these centers are tedious, but availability, compatibility, and reliability also plays a big role in a successful tutoring session.

In order to facilitate the lives of students from all around, NAME HERE was created. Our mobile app, NAME HERE, will help create a community of learners and teachers who want to share their knowledge and skill. Students will be able to create an account and see all types of tutors for all types of subjects they require extra help on. Students will be able to choose from a variety of tutors based on their ratings, reviews, availability, and price on any topics they need. This will also allow one to chat with tutors, send them files, and schedule sessions all in the comfort of the app without having to share personal information. 

For this sprint, Sub-Team #3, with Manager Gabriel Viera, focused on developing a prototype for the homepage. Here, the group agreed to highlight having an easy-to-use interface with visual and follow-through buttons to facilitate searches for favorable tutors. This would be specifically customized to the users preferences, active classes, main subject of interest, schedule availability, and price range. In the following part, details and further descriptions will be discussed formally for the specific homepage prototype features that were developed on this sprint alongside of ways these features can further progress in the near future.

## Features/Designs 
### Recommend Tutor Documentation
September 25, 2023 - [YAMIL G MORALES-ALVAREZ](mailto:yamil.morales7@upr.edu)
#### Summary:
Implementation of an algorithm that will recommend tutors to student users
#### Description:
The algorithm will recommend tutors based on the tutor’s rating and if a tutor is teaching a course that the student is currently taking or wants to take (will be asked at sign-up). The algorithm will look through the database of tutors and find those that teach a course that the student wants to take or is taking. After fetching these tutors, they will be sorted based on their rating (tutor with the highest rating will take priority in being shown first). Algorithm should also take into account whether a tutor is too busy (is already teaching many students). If a tutor is already teaching many students, other tutors with less students should take priority in being shown, as this will help create an equitable experience for tutors. This can be done by giving them a hidden penalty that might make them appear secondary in the recommended tutors scrolling component. This algorithm will output at most 10 tutors that will be shown to the student user. Rating of tutors will still be shown to users, so that they can make an informed decision about who to choose. 


As soon as an API is integrated to the project that can communicate with the database, we’ll be able to fetch data from it to get information relevant to the algorithm. We’ll first acquire the activeCourses attribute of a user. Then, we’ll get all the tutors that teach the student’s active courses. From those tutors we’ll sort them by highest rating to lowest rating. We will then focus on the top ten tutors. From these top ten, we’ll sort them in such a way that if a tutor already has too many students, they’ll be dropped in shown priority.


In the future, as soon as mock data in our database is complete, we can also recommend tutors based on if the user is available within a tutor’s schedule. Implementation of schedule class and how to compare them to see if segments of time fit within another’s schedule would also be required. 

### Previous Courses Component
September 25, 2023 - [ANGEL Y FELICIANO-PORTALATIN](mailto:angel.feliciano21@upr.edu)
#### Summary:
Create a component that receives information about previous courses and generates a clickable card with 3 of your previously taken courses. Each card acts as a shortcut to each course page.
#### Description: 
Included below is the general format the component will take. Three course cards surrounded by a container and each taking up a third of its space. Each miniature card contains the course name, background image and the instructor that teaches it. Pressing the corresponding card will redirect the user to the respective course. Ideally, the parameter “props” will have a property (container) that holds previously accessed courses and their information, and this code can be altered to instead iterate through the courses and distribute the info in a more organized and automated manner.

### Tutoring Detail Page
September 25, 2023 - [JUSTIN O BALBUENA-SOTO](mailto:justin.balbuena@upr.edu)
#### Summary:
This page would be for when you have an upcoming session with a tutor, allowing you to see everything in more detail. This will show: Reservation Details, Entry and exit time, Meet link, and a Cancellation option.
#### Description:
Upcoming session creates a structures that organizes the session card which stores the title of the course, Session time details that lets the user know the start time of the session and the end time, an google meet button that redirects the user to the google meet assigned by the tutor, and a cancellation button to cancel the session for any reason that the user cant assist. Once the data base and back end is created, this will be queries.

### Combine components to build the home page.
September 25, 2023 -
[YABDIEL A OCASIO](mailto:yabdiel.ocasio@upr.edu) [Jose R Rivera Rodriguez](mailto:jose.rivera471@upr.edu) [YAMIL G MORALES-ALVAREZ](mailto:yamil.morales7@upr.edu)
#### Summary:
This would be the final part of the UI. It involves placing all of the components that have been previously created together to form a cohesive experience for the user.

### Recommended Tutors Component
September 25, 2023 - [WILLIAM X RIVERA-MORET](mailto:william.rivera60@upr.edu)
#### Summary:
Create a component that can receive properties of the Recommended Tutor and generate a card with simplified information about them.
#### Description:
The recommended card receives a tutor object which it uses to populate certain components of the card, like: name, what class they teach, what courses they are offering, rating and profile picture. It also formats it and returns the tutor card.

### Dropdown Menu To Change Between Active Courses and Previous Courses
September 25, 2023 - [Jose R Rivera Rodriguez](mailto:jose.rivera471@upr.edu)
#### Summary:
Make a dropdown menu that allows you to choose whether you want to see your active courses or previous ones.
#### Description:
Allows the change from active courses to past courses. And change between them whenever.

### Horizontal Scroll Component
September 25, 2023 - [YABDIEL A OCASIO](mailto:yabdiel.ocasio@upr.edu)
#### Summary:
Create a horizontal scroll.This allows you to scroll through the Active Courses and Recommended Tutors. This horizontal scroll will have a limit on the number of items.

### Active Courses Component
September 25, 2023 - [Dario M Nazario Garcia](mailto:dario.nazario@upr.edu)
#### Summary:
Create a component that receives information about active courses and generates a clickable card. When you click on this card, it will take you to the "Tutoring Detail Page."
#### Description:
Displays the Active courses as a clickable image of the course. This is by the component creating the Course Card and making an on-press call.

### Researching Front-End Unit Test:
September 25, 2023 - [Nestor S Frontera Rocher](mailto:nestor.frontera@upr.edu)
#### Summary:
This involves finding how to improve testing in the Front-End side by utilizing Unit tests to test each component better.
#### Description:
It was found that there's many frameworks that help create unit tests for the front end. The major one is Jest, which are low level APIs that interact with querying and with the DOM. These calls mimics how a user interacts with the application, like clicking and typing and submitting.
With this we can write test that focuses on the behavior of the application in the user’s perspective.

### Testing
September 25, 2023 - [CAROLINA MORALES-SANCHEZ](mailto:carolina.morales4@upr.edu) [Nestor S Frontera Rocher](mailto:nestor.frontera@upr.edu)
#### Summary:
This involves the testing of the new features and components by hand in the services page.
#### Description:
This step involved reading over the code to find potential errors/bugs that could be damaging the app currently or would in the future. As well as running and testing the components on the application to make sure it works.

## Conclusion
Our team has developed a tutoring app that aims to provide personalized and engaging learning experiences for students of different levels and subjects. What this sprint focused on was a homepage that caters to the students’ needs by offering them various options and resources to enhance their academic performance and motivation. Some of the options include: choosing a tutor from a pool of qualified and experienced professionals, accessing a library of interactive and multimedia content, setting goals and tracking progress, receiving feedback, and joining a community of learners and educators. Our app also uses smart algorithms and data analysis to customize the homepage according to the students’ preferences, learning styles, and goals. We believe that our app can make a positive impact on the education sector by offering a flexible, convenient, and fun way of learning.
