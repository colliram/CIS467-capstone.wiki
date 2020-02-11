# Introduction
Our group is tasked with creating a mobile app and web app for GVSU's Counseling Center to guide faculty and staff into dealing with students exhibiting mental health issues. Our solution involves using the Ionic framework to create the various views and UI necessary for the mobile and web app. Our work has been divided as such: Tristan (Creating Views), Ramell (Creating components), Logun (Creating interaction between web and mobile). Since we decided that building the mobile app components and views was important to implement before our meeting with our sponsor on Thursday, Logun worked on the components with Ramell.

In this report, we describe our intended progress, progress reflection, and problems we encountered in Sprint 1 and projected progress for Sprint 2.
# Intended Progress
### Web App
There is not much work done on the web app, as it is more imperative that our mobile app meets the standards of our sponsor before the web app. With this said due to the overlap in the components and much of the code base once development begins we will be well on our way to completion
### Mobile App
Our main goal for Sprint 1 is the creation of various components and views for the mobile application. On top of that we wanted to create building blocks so we could build a sample app for our sponsor on Thursday. We received a mock-up from our sponsor late into the sprint that better reflects what they want, so our original plan for our views had to be modified. Most of the components required are completed with the exception of the field header components and the dropdown scorecard that were waiting on work. Tristan set out to create some views and help in creating components when needed. Logun set out to develop various components like infinite scrolling. Ramell set out to prototype a few components, add a store, add local storage to the mobile application and better configure how data will be populated into the views from the store.
# Progress Reflection
We have completed the majority of the components and views we will need to create the app. Progress was somewhat slow as Logun and Tristan were still learning the technologies used. However, we completed the things we set out to do in our first sprint as specified in the Feasibility Report. Tristan created a login view and created the card component, which will be used to show various information. Logun created the infinite scrolling and horizontal scrolling components. Ramell created a local store, but it still needs local storage and more thorough planning to finish and implement into the mobile app.
# Problems Encountered
### Scripting Issues
Tristan encountered problems with installing the Ionic framework for quite some time. This made it so he could not see any progress that he was making on his own machine. It turned out to be a problem with permissions on his own machine, not allowing remote signed scripts to run. This issue has been solved.
### TypeScript and Ionic Syntax
Logun and Tristan do not have much experience in TypeScript or in using Ionic, so the syntax of language and framework were quite troublesome. This meant that progress was slow due to a lack of knowledge and constant reference to online sources. This is slowly being solved by using the development environment. After working through the components both Logun and Tristan were much more comfortable working in Ionic, so we believe there will be much more progress in the next sprint.
### ZenHub Management
Our ZenHub went largely ignored throughout most of this Sprint. This led to confusion as to which person was working on which issue, as well as where it should be in our pipelines and the amount of story points each should be. Most of this was figured out through contacting each other on Discord. We ended up assigning story points and moving things down the pipelines as we finished our issues. We plan on using the assign feature to assign ourselves to the issue we are working on to avoid confusion, assigning story points once we take on an issue, and move the issues to their correct place on our board to fix our management problems.
# Projected Progress
We seem to be on track for our sprint, so we are projecting that we will get a version of the mobile app that better reflects what our sponsor wants finished early in the start of Sprint 2. Also, we will apply the client's information into the app's local storage so that the app will display the actual information. With most of the mobile application development out of the way, development on the web app can begin.

We do not have a team velocity established yet, so we have no relevant information to plan our backlog for the upcoming Sprint nor any deviations.
# Update of Burndown Chart
### Summary
Below is a link to our burndown chart. We had some trouble with assigning our story points and moving our tasks to the specific pipelines to reflect our progress. We did not take into account moving our issues once we were finished, and our burndown chart reflects that.

This sprint largely reflects a learning curve of us with Ionic and with using ZenHub as a project management platform. Our story points we assigned based on the level of difficulty, with 1 being the easiest and 3 the hardest, each with respect to the person on each issue. We accomplished a good amount of story points, but we expect to handle more in the next sprint as we become more accommodated working with Ionic and each other. Our issue involving creating a local store is being pushed back to Sprint 2, as it is not entirely finished.

### Burndown chart link
[Burndown chart](https://i.imgur.com/MW8mulc.png)

# Teamwork Reflection
Our team is working surprisingly well together with our conflicting schedules. Our Discord server is lively with us constantly updating each other on our progress, along with a weekly call to establish ourselves. We are all willing and able to look over each others code and help out if or when we get stuck working.

Where we are lacking is in our ZenHub. We aren't used to the platform, so using it to manage our project has been troublesome in figuring out who is working on what, since we would rarely move issues down the pipeline. Our Discord alleviates some of those problems, but this can lead to greater confusion down the road as our issues grow. We plan to use ZenHub more effectively in the coming Sprints.
# Conclusion
In conclusion, we have achieved the majority of our goals, but there were issues getting started. We finished creating many of the components and views we will need for the app, however more thorough styling and theme implementation will be required across the components. The architecture of the project has finally reached a solid point and is essentially finished on the mobile application side. With experience under our belt working with Ionic, sufficient progress can be made toward finishing the mobile app and starting on the web app.