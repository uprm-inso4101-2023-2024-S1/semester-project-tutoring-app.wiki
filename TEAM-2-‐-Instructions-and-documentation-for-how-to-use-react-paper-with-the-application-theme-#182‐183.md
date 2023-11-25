In our application, we use the React Native framework. To present the basics of general theming and styling within this framework, this page will outline key points accompanied by our own examples showcasing how React Paper is employed. 

## 1. Make sure you have the required dependencies and correct versions of the framework. 
* This is the most important step, because you will not be able to utilize all of the frameworks components, swell it can affect the source code by having missing dependencies.


## 2. Withing the code you will need to import the desired components. 
* Such components can be found withing the React Native documentation. By making the imports you will have various elements that can ensure a functional and well made user interface. 
* There are many approaches to use the framework for the theme, a common one that is based on JavaScript and CSS, is "[Style](https://reactnative.dev/docs/style)". This approach is often implemented with a StyleSheet that allows to define several styles for the theme in one place. To view a list of the components for this approach you can visit the [Text Component Reference ](https://reactnative.dev/docs/text) page that offers explanation for all the components. 
* Examples of theme related components within our application are: 

![image](https://github.com/uprm-inso4101-2023-2024-S1/semester-project-tutoring-app/assets/112049051/a8609a71-25de-4ae7-830e-f17244cac895)
![image](https://github.com/uprm-inso4101-2023-2024-S1/semester-project-tutoring-app/assets/112049051/349403e7-47a6-49a3-ba57-7a11fa2a5532)
![image](https://github.com/uprm-inso4101-2023-2024-S1/semester-project-tutoring-app/assets/112049051/bceba5e5-6729-471c-b3ac-96f034d58dc4)

## 3. Applying our custom theme
* Now that we know what are the components and how to use them, we can begin the process for our own theme.
* By creating a custom JavaScript file, and writing reusable style organized our applications theme in a single place.

![image](https://github.com/uprm-inso4101-2023-2024-S1/semester-project-tutoring-app/assets/112049051/73f7ff4e-b239-47da-b5c6-b31c2f2aab31)
![image](https://github.com/uprm-inso4101-2023-2024-S1/semester-project-tutoring-app/assets/112049051/4035f5ea-6c83-4962-96e4-42cf7f58c5b3)


* After creating that file we export it and utilize the import in any file the we wish to apply the theme, and in doing so we can have and organized and uniform theme across the application. This includes the colors, text sizes, effects, etc. 

![image](https://github.com/uprm-inso4101-2023-2024-S1/semester-project-tutoring-app/assets/112049051/10b34c6c-3c32-4557-8a87-4df335c10e40)
* With a custom file we can obtain great maintainability and re usability for the whole application.
# 4. Using the components and customizing
* After adding some new style, or component make sure that as a developer, make sure you go through testing, review changed and collaborate with other members regarding such addition.
* As each developer adds new implementations, and uses different tools from the framework our applications code keeps expanding and obtains even more functionality, it is important to identify recurrent styles and think whether they should be included in the Theme file so we can optimize our code. It is important to notify changes to the file and make sure what component works better with different implementations and to ensure that our application is uniform and organized. 
