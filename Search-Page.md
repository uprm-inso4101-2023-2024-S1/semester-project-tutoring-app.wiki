
The user can access the tutoring apps search page by tapping on the "search" icon that can be found on the second icon on the bottom of the screen. The icon is denoted by an upside down triangle with the word "search" below it. 

When the user enters the search page they are greeted to a search bar at the top of their screen. In said search bar the user can search for specific courses or for the course code(ICOM,CIIC,INGE). For example if the user types in "Programming Class 1" in the search bar, the app will show "programming class 1". If the user types "CIIC" in the seach bar the app will show also show "programming class 1". In addition, you can also search by tutor name. If the course code, course, or tutor name that you type in the search bar does not exist the app will show the message "No result found. Please try a different keyword.".


When the user taps on a specific course, the page will expand to display the tutors of said course in a rectangle. The app displays the tutors name on the top left corner of the rectangle, along with a rating on the bottom right corner. 

If the user does not wish to use the search bar to look for courses they can scroll down to see all of the courses available. The course codes are ordered alphabeticaly(CIIC,ICOM,INGE).

***

_For details and analysis of the search page you can go to the following google doc for up-to-date information:_ [_Google Doc_](https://docs.google.com/document/d/1SxuZ8hGu_4_gYHo_67qJU8hRGkUmRUupD__aRwtDVJg/edit?usp=sharing)

***

## Images

![sspp](https://github.com/uprm-inso4101-2023-2024-S1/semester-project-tutoring-app/assets/112037421/364586f6-e869-48ce-b3b7-373abc510461)





![sspp2](https://github.com/uprm-inso4101-2023-2024-S1/semester-project-tutoring-app/assets/112037421/cdc8f193-e11c-40e7-be9b-640c7ef3a73d)





![sspp3](https://github.com/uprm-inso4101-2023-2024-S1/semester-project-tutoring-app/assets/112037421/240d263b-86d9-4b63-a402-6aef7ae933d6)





![sspp4](https://github.com/uprm-inso4101-2023-2024-S1/semester-project-tutoring-app/assets/112037421/d91309d3-867f-4767-9c7b-207ebef542b1)





![sspp5](https://github.com/uprm-inso4101-2023-2024-S1/semester-project-tutoring-app/assets/112037421/d965ebc4-dc15-4c5f-8fc2-a0449deb7eb9)





![sspp6](https://github.com/uprm-inso4101-2023-2024-S1/semester-project-tutoring-app/assets/112037421/5db6efbe-70c3-4dae-97cf-a80e2f2a82c9)





![sspp7](https://github.com/uprm-inso4101-2023-2024-S1/semester-project-tutoring-app/assets/112037421/8b21fcbb-4e77-4de2-9e5f-019aa4f33c8a)


## Course component 
 
The course component is a box that displays the title of the Course and all the Tutors found inside that course. For the creation of a course component there are two main fields (also known as props): CourseName, Tutors. (Case sensitive information)

### Import example:
(Could vary depending on the where you are importing)

![image](https://github.com/uprm-inso4101-2023-2024-S1/semester-project-tutoring-app/assets/94016523/bffa4348-5197-4682-9d78-66fd702c9f5a)



 
### Fields:

•	CourseName- Input requires a string (This should be the name of the Course)

•	Tutors-Input requires a list of tutors associated with the course. The fields inside this list should be:  name, id, rating (Case sensitive information) 


_Example:_
![image](https://github.com/uprm-inso4101-2023-2024-S1/semester-project-tutoring-app/assets/94016523/8c33b552-8e9b-4bce-9e7b-9941a9c2ced3)

## Search Bar Component

The search bar component is designed to search through the 'contentList' from the API, which contains data consisting of instances of the
'Department,' 'Course,' and 'Tutor' components. Its primary purpose is to provide users with real-time search results as they input characters, allowing them to find relevant departments, courses, and tutors quickly. The search bar expects user input in the form of a string. There is no character limit, and users can enter any relevant search query. The search bar produces 'searchResults', which is an updated list of matching 'Department,' 'Course,' and 'Tutor' instances from 'contentList.' The 'handleSearch' function performs the search. It converts the user input to lowercase and removes any extra whitespace. It then filters 'contentList' based on instances where the name contains the input text, which also includes partial matches. 

![image](https://github.com/uprm-inso4101-2023-2024-S1/semester-project-tutoring-app/assets/115811318/763e2368-fec7-408f-8ccd-e981002c98d9)

The results are then updated in 'searchResults’. The primary output of the search bar component is a user interface element presented as a React Native Paper ‘Surface’ containing a search bar and the filtered content. The filtered content consists of matching courses, tutors, or departments. If nothing is found, it outputs a message (via 'NoResultsSearch') indicating this. 

![image](https://github.com/uprm-inso4101-2023-2024-S1/semester-project-tutoring-app/assets/115811318/deaa8b1f-6e87-43bf-862e-92e91ead0e88)

## Department component 

The Department component is the outer layer of its brethren: the Course component and the Tutor component. The Department component is displayed in the Services page as a ‘Card’, from the React Native Paper library, that holds all courses that belong to it, all of which are folders that hold the tutors that belong to those. 

### Import Example

<img width="333" alt="Screen Shot 2023-10-29 at 11 24 22 PM" src="https://github.com/uprm-inso4101-2023-2024-S1/semester-project-tutoring-app/assets/115811318/bb937a3d-0162-437e-82e4-d1184120b7c5">


### Fields

A department takes a set of properties as input, including a string as the department's name (‘departmentName’), an array of course data (‘courseData’), and an optional string for the department message (‘departmentMessage’). It then iterates through the courseData array, rendering a "Course" component for each course within the department.












