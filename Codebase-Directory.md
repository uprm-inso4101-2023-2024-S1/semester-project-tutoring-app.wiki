# Codebase Directory Structure

The codebase directory used in the Tutoring App project implements an ‘Atomic’ design pattern, the industry-standard structure for React projects, to promote organization and modularity. The code is divided into five distinct levels that range from the simplest, core components to larger components that implement those that precede them as building blocks. The five leves of an ‘Atomic’ design are:

## Atoms

These include the smallest, most modular features of any project, which include buttons, inputs, labels, and more. These components are not supposed to work on their own. In this project, the Atom level includes things such as the search bar used in the Services page and the Tutor component, both of which are used by the next atomic category. 

## Molecules

These combine Atoms to produce functionality, such as combining a button with a search bar.

## Organisms

Combining molecules, Organism form larger sections of an interface, such as sidebar or a header. 

## Templates

These combine organisms to produce a full, cohesive ecosystem for users. 

## Pages

Finally, the pages are where the templates are viewed. A page can show different templates depending on the context.

## Additionally,

the project keeps external, non-code assets, such as images for icons or profile pictures, in a folder in its root to facilitate access. Along with this folder is another for aspects that remain constant during development, such as themes and temporary files for testing. Finally, files such as the .json, configurations, and the code that makes the project run, are all exposed in this core layer, as they are the most crucial and the ones that require the simplest paths. 