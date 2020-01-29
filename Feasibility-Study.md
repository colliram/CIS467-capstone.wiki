# Overview
The transition from high school can be extremely challenging to the mental welfare of students. The pressure of academics, social life, and finding new purpose can create or make mental disorders apparent to others. GVSU's Counseling Center wants to have a resource created for faculty to help guide them with dealing with students that may be experiencing a mental health issue. This resource takes the form of a mobile application for use only with faculty and staff for identifying mental health concerns and how to deal with them. A web application will also be developed for putting information onto the mobile application. They hope for this to expand beyond GVSU to other schools, where mental health can be dealt with much more systemically.
# Languages
This system will be designed in a React Native environment using typescript, HTML5 and SCSS.
# Frameworks, APIs, Libraries
We will be using the Ionic framework for creating each portion of our system: a web application and a mobile application. In addition to this, we will be testing the application in the native development environments for the two major mobile devices (Xcode and Android Studio) to ensure that both systems are designed as expected. Once we get to the point of our first release ionic pro may be utilized for app version control as it is easier to push from the code base than to go through the strict process of apple approval every time.
# Code Repository Organization
We will be using GitHub for organizing our version control. Our repository is public due to our sponsor wanting this application to eventually be open-source. The repository will contain a master branch which will be the official working branch of our project. This branch will require all members of the group's approval before having code pushed into it from the develop branch. Develop will be used as a development branch that we will be able to apply pull requests against. Typically a pull request would require every member of the team to approve it (or just the boss), however, due to our schedules it will be more beneficial for just one person to approve it and all of us to approve develop merging into master. Each release branch will have the title format [story #]/this-is-the-story for easy testing and pulling by other teammates. This structure will allow us to track our work very clearly and ensure that we have a working item at the end of every sprint.
# Database
Our project will not require a database, it will only require local storage on both the web and mobile app
# System Organization
The mobile and web applications will have a very similar code base built on the Ionic system, with most of the code from the mobile application also on the web application. Similar designs will be used in both places. Our web application and mobile applications are the only objects communicating with each other.
## Mobile Application
The mobile application is going to be built utilizing some expandable software techniques. A few base systems are already in place from the framework including the router and some basic ionic/react component classes. We will be building a store to fetch the data from, at first this data will come from a hard set local storage and eventually it will combine that local storage with updates through a rest server. From there everything on top will be custom component work from us. The entire application will be built using custom data types to fill every view, the only components in the mobile app that will be hard-pressed are the views. These views are the categories of interactive information that were discussed in our first client meeting. These views consist of symptom analysis, emergency information, resources and practices/new general information about whats going on in the mental health world. From here each page will have a custom datatype that will keep a hierarchical view of all the information on the page. This will allow us to use for-each loops to generate all the buttons, icons and cards etc. for every page without having to hard code them in. This direction was chosen because it allows the app to grow and be modified more easily as we build the project. It also allows us to do less design which will cause fewer UI issues. It will also shrink the codebase which will help with memory utilization which is necessary as shadow DOM structures can become expensive in data use and processing.
## Web Application
The web application will have a significant portion of the mobile application built into it. The concept here is to use a store as well but add a server for sending an entire or partial JSON file which contains the tree for the mobile app. The user interface will be very similar but will include buttons to add/remove components and then allowing the user to change text/images on buttons, cards, etc. This page will be designed in two halve the right side being the app, which will be functional and will update as you change things and the left side being all of the information about the app which will include version#, theme colors and other helpful information.
# Development
Both applications will be developed locally on our own machines, using Visual Studio Code. The testing portion of this will be done using Android Studio (local) and Xcode which may require the use of a VM. if we're lucky we'll be able to use the original development environments to sideload an application onto our devices for testing outside of a decreased browser size. 
# Non-Trivial Requirements
There are three non-trivial requirements.
The first and most difficult one being GVSU authentication. Currently, we do not know if there is an API for school login, even if we can figure this out the web application will be for an admin only so we will have to somehow create user filtering from the GVSU login API so we can manage who has the ability to manage the data. both of these authentication requirements will require working with the school, which I doubt will allow us to have access to any of the information.

The second non-trivial requirement will be ensuring the client and server API's work. writing both the client and server will be no problem and I can guarantee would work on a localhost, but applying the client to two different types of devices and then trying to communicate with a server that will require authentication for access. this may end up being trivial, however, there are quite a few unknowns that play into this and could become a problem as we get close to the finish line. 

The third non-trivial requirement is the theme and general design of the mobile application. Our sponsor has no experience in creating apps and has no general expectations regarding the theme and design. We plan to fix this through constant iteration on our design and theme until we find something our sponsor approves of.
# WireFrames

# Division of Labor
As it currently stands, Logun will be focusing more on getting the web application and the multiple instances of the mobile application to cooperate to update the mobile application when information is updated from the web application. Ramell will be focusing more on component architecture and designing the systems with which the project will use to populate the information through the entire code base. Tristan will be focused on developing each of the views and populating the incoming data across all views and components in the application

# Work Policies
Each member of the team will be taking on issues independently from the list of what is required in the current sprint. Once a solution has been developed the member will place the code modifications up for approval via PR to merge their work into the develop branch of the application GitHub. At least one person will need to review and approve the code going into the develop branch. At the end of a sprint all members will test the current application and approve it to merge develop into master.

# Test Plan
Since most of this application is UI based, a significant portion of testing will be done manually. These manual tests will involve the whole system involving the web application and the mobile app across several devices.
# Deliverables and Sprint Plan
## Sprint 1
* Basic view development
* Component development
* Router implementation
* Ensure all members have code base installed and functional
## Sprint 2
**These plans are subject to change as we get further into Sprint 1**
* Apply client information to local storage on the mobile app
* Apply information to views and components to create a more realistic sample 
* Develop web application for updating information remotely
## Sprint 3
**These plans are subject to change as we get further into Sprint 1 & 2**
* Develop solution to enable server and client communicating.
* Explore hosting and authentication on GV servers
## Sprint 4
**These plans are subject to change as we get further into Sprint 1, 2, & 3**
* Harden our solution
* Upload application to Android and iOS app stores
* Extensive testing on update functionalities
* General bug hunting