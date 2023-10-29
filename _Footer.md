# Search Bar Component

The search bar component is designed to search through the 'contentList' from the API, which contains data consisting of instances of the
'Department,' 'Course,' and 'Tutor' components. Its primary purpose is to provide users with real-time search results as they input characters, allowing them to find relevant departments, courses, and tutors quickly. The search bar expects user input in the form of a string. There is no character limit, and users can enter any relevant search query. The search bar produces 'searchResults', which is an updated list of matching 'Department,' 'Course,' and 'Tutor' instances from 'contentList.' The 'handleSearch' function performs the search. It converts the user input to lowercase and removes any extra whitespace. It then filters 'contentList' based on instances where the name contains the input text, which also includes partial matches. 

![image](https://github.com/uprm-inso4101-2023-2024-S1/semester-project-tutoring-app/assets/115811318/763e2368-fec7-408f-8ccd-e981002c98d9)

The results are then updated in 'searchResults’. The primary output of the search bar component is a user interface element presented as a React Native Paper ‘Surface’ containing a search bar and the filtered content. The filtered content consists of matching courses, tutors, or departments. If nothing is found, it outputs a message (via 'NoResultsSearch') indicating this. 

![image](https://github.com/uprm-inso4101-2023-2024-S1/semester-project-tutoring-app/assets/115811318/deaa8b1f-6e87-43bf-862e-92e91ead0e88)
