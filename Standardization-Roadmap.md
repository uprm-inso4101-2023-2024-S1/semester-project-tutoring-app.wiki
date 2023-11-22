# TutoringApp Standarization Roadmap


## Project Structure

  - ```/TutoringApp```

    - ```/assets```
        - Resources used when building out components; mainly images.

    - ```/components```

        - ```/API```
            - Logic used for handling API.

        - ```/atoms```
            - Smallest and most basic building blocks (components) of the application, such as buttons, inputs, that may be reused later on.

        - ```/molecules```
            - Combination of one or more atoms, and are a representation of more complex UI components.

        - ```/organisms```
            - Groups of atoms and molecules that encompass complete functional sections of the application.

        - ```/pages```
            - Final screens or views that the user interacts with, by using templates containing minimal logic, and serving as entry points for data retrieval and manipulation.

        - ```/templates```
            - Definition of layout or structure for specific pages or views, by assembling molecules and organisms into cohesive interfaces.

    - ```/config```
        - Logic used for fetching and inserting data into API.

    - ```/constants```
        - Fixed data used on earlier stages of the project (later replaced with backend), and a general StyleSheet used for the app as a whole.

    - ```Linting``` and ```formatting``` configuration files.

    - File containing the ```main logic``` for the entire project.

    - Other ```configuration files``` for the entire project and some ```JSON files```.


## Naming Conventions
  - ```camelCase``` for variable names 
  - ```kebab-case``` for file names
  - ```PascalCase``` for components in individual jsx files
  - double quotes ```" "``` for text
  - line length limit of ```80-120``` characters
  - indentation of ```2 spaces``` per tab

## Component Architecture
- In this project, there is a preference for functional components with hooks to be able to achieve simplicity, as well as encourage reusability.

    1) **Functional Components**:
        - All components are designed as functional components, enforcing simplicity and reusability.
        Making use of React ```Hooks``` for state management improves component functionality.
    
    2) Styling:
        - Consistent use of dedicated ```StyleSheet``` for styling across each component.
        However, some components involve dynamic styles to satisfy some requirements.

    3) Interaction:
        - Interaction handled through components like ```TouchableOpacity``` and ```Pressable```.

    4) Navigation:
        - Navigation facilitated through the use of ```Pressable``` for specific components.

    5) Separation of Concerns:
        - Modular styles and structured component organization for separation of concerns.
        Enforced through a component-based architecture, encouraging reusability.

    6) Specific Component Highlights:
        - Focus on integration and simplicity
        - Emphasize dynamic styles and navigation
        - Reinforce component-based architecture and reusability
        - Promote modularity and reuse through result mapping.

    7) State Management:
        - State management handled using React ```Hooks``` as needed.

    8) Conditional Rendering:
        - Some components use conditional rendering based on ```props```, which improves flexibility.

    9) Consistent Styling:
        - Consistency in styling choices, ensuring a uniform look and feel across the application.


## Styling

  1) Styling Approach:
        - Consideration of various styling approaches such as inline styles, internal stylesheets, or external stylesheets, based on the team's agreements.
        - Ensure the selected approach aligns with the project's goals, scalability, and ease of maintenance.

  3) Consistent Styling:
        - Establish and follow a consistent styling convention throughout the whole project.
        - Document more generalized styling guidelines for team members to reference and maintain uniformity.

  4) Responsive Design:
        - Implement responsive design principles to ensure the application is visually appealing across various devices and screen sizes.

  5) Modular Styles:
        - Setting up priorities by adopting modular styles; more specifically, for components.
        - Use component-specific styles to enhance reusability and maintainability.

## Linting and Formatting
  - Naming conventions (detailed in **section 2** of this roadmap) along with code formatting, are enforced by ```eslint``` and ```prettier``` configuration files included within the project structure. These configuration files help establish some standards to be held as the proyect makes considerable progress over time.

## Documentation
  - Create a detailed README with project information and setup instructions.

  - Make sure to add helpful comments to complex blocks of code, providing more details on what is being worked on, and the approach that has been taken.

  - Use JSDoc when commenting components. Consider doing so at the beginning of the file, to provide a general view of what that specific component achieves, and what kind of data is being used.

  - Highlight the flow of each of the pages of the app, and detail how each of them handles the different kinds of data.

  - Establish styling options for specific parts of the app, some standards for the entire project to provide a uniform deliverable. Explain the thought pprocess behind those decisions.

  - Detail different scenarios that the user may encounter while using the app and make visual representations for them, to provide better understanding.

  - Use diagrams to represent how the different sections of the app react to the user interactions.

## Build and Deployment
  - Determine scripts for building the project.

  - Consider including environment variables and some configuration files as needed.


## Dependency Management
  - Reach consensus between managers and developers for keeping track of dependencies. That is, create documentation guidelines or establish a rule, for/when managing dependencies.

  - Be aware of outdated versions of dependencies that are being used, and update them accordingly to their latest versions. On the same note, keep an eye out for dependencies that may no longer be needed, and consider removing them.

  - Regularly check the effects of the dependencies used, on the progress of the project. If a certain dependency seems as a viable option when working on the code, but may affect the general goal of the application, consider a different approach that does not do so.

## Code Reviews and Feedback
  - Code reviews are to be enforced mainly by pull requests. Pull requests provide an environment for the developers to make comments on others' work, as well as add any necessary changes to the different parts of the app that is currently being worked on.

  - Other available options for code reviews and collaborations are GitHub discussions, and GitHub Wiki. In these sections, developers can post important information regarding their thought process when building out features, and provide additional details for others to be able to make additional contributions.

  - If there are some disagreements among the developers related to how a certain feature should be tackled, the managers may step in and make a decision on what option fits best.

  - Developers should not leave pull requests unattended for more than two weeks. In more detail, if a new pull request or feedback discussion are opened, these need to be addressed as soon as possible. Otherwise, this may have adverse effects on the goals of the project, keeping it from moving forward.
