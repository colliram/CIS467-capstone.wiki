# Introduction
Our group is tasked with creating a mobile app and web app for GVSU's Counseling Center to guide faculty and staff into dealing with students exhibiting mental health issues. Our solution involves using the Ionic framework to create the various views and UI necessary for the mobile and web app. Our work has been divided as such: Tristan (Creating Views), Ramell (Creating components), Logun (Creating interaction between web and mobile). We did not set out to accomplish a ton over this sprint because it coincided with spring break, which we took advantage of the limited time off we have normally.

In this report, we describe our intended progress, progress reflection, and problems we encountered in Sprint 3 and projected progress for Sprint 4.
# Intended Progress
### Web App
We intended to get a basic web app spun-up with the current mobile app embedded in the side. Also, we wanted to establish communication between that web app and the mobile app through the REST server. Logun set out to do this work.
### Mobile App
We intended to have the necessary components and views completed for our mobile app that can be filled with dummy data. We want this so our app can be dynamic and change with the changes made inside of our web app can be reflected in the mobile app. Tristan set out to create the modal component for several views to take advantage of. Ramell set out to finish a bunch of partially finished component stories and implement the shift to JSON populated data objects for filling the app.
# Progress Reflection
For the most part, we have made good progress this sprint regardless of how much work we gave ourselves. The mobile app is almost functionally complete, so now more attention can be made toward the web app and its interaction with the mobile app. There is still some styling to do so that the app looks clean and professional. Tristan created the modal component for use in multiple views. Ramell finished the scrollbar component and started the model conversion, but could not complete the 2 stories before the end of the sprint.

Logun was able to create the web app with the mobile app embedded within. He didn't account for the fact that he didn't have to work over Spring Break when initially set his expectations. Ultimately, he started work on creating the client-side for the mobile app, but he wasn't able to finish that work.
# Problems Encountered
Logun had some issues getting the mobile app to behave and stay contained to one part of the screen while embedding it into the web app. This problem was swiftly handled once he discovered the iframe (and how to use it in this context).
# Projected Progress
We are on track with the completion target however this sprint not much was done due to spring break and midterms, so for the most part, main development on the mobile application will be halted so more resources can be put into the web application. The last thing that needs to be added to the mobile application is GVSU's authentication services, but it should be relatively easy to implement into our system, as well as basic SCSS styling. We can import our components from the mobile app and reuse most of the code so it shouldn't be difficult to create the views we need for the web app. In sprint 4, we should have done some styling of the mobile app, created the web app views, and have the web app and mobile app talking to the REST server.

Our team [velocity chart](https://imgur.com/Wh9PcX1) shows our average amount of story points to be 11. Our amount of story points for this sprint is far higher than any of the rest. This is due to us getting better at estimating how many story points each task is worth. Another contributing factor is that we have tasks that have more story points, and this sprint also fell during spring break, which we took advantage of. We hope to amend this through accomplishing our tasks that we did not during this sprint in the next, and better use the info our velocity chart gives us.
# Update of Burndown Chart
### Summary
Below is a link to our burndown chart. A lot of stuff was finished at the end of the sprint, due to spring break happening in the middle of it. So a majority was started on a weekend and finished on the weekend before the end of the sprint.

This sprint reflects the near completion of the mobile app and the start of the web app. Almost all of the issues we assigned during this sprint were pushed back to the next sprint, since they were tasks with lots of story points. Significant progress was made on each, but the burndown chart does not reflect that since it only cares about completion not partial completion.
### Burndown chart link
[Burndown chart](https://imgur.com/cyAdIaC)

# Teamwork Reflection
Every member of the team showed interest in fulfilling some work toward this project even with spring break coming on. Little was done, but it overall doesn't affect our forward momentum as we have already done most of the work required for this project. In the next sprint, we will all be geared toward finishing everything for the mobile app and getting as much as possible done on the web app

# Conclusion
We achieved a good amount of the goals we set out for ourselves this sprint. The only remaining parts to complete with the mobile app is styling and authentication, so that can be put on hold so we can spend more time developing the web application. The web app has had some work done on it, but since we all can work on it more, more progress is expected on it for the next sprint.