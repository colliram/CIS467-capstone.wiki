# Introduction
Our group is tasked with creating a mobile app and web app for GVSU's Counseling Center to guide faculty and staff into dealing with students exhibiting mental health issues. Our solution involves using the Ionic framework to create the various views and UI necessary for the mobile and web app. These last two weeks have been very busy for all of us, so the work was done towards the end of the sprint.

We will cover our intended progress, our actual progress, and our projected progress for Sprint 5 in this report.

# Intended Progress
Sprint 4 was intended to be a "catch-up sprint" in a way. There were still lingering issues that needed to be resolved from Sprint 3 such as the models, the search bar, and the communications between the web and mobile apps. That is, we wanted to finish rendering the components of the app via JSON files that could be sent via the REST server. The rest of the sprint would be spent on styling the app before adding the authentication in Sprint 5. Logun set out to accomplish the communication part. Ramell worked on finishing the models and the search bar. Tristan set out to learn how to add authentication to the mobile and web applications, as well as the legal rights to using GV's logos and colors.

# Actual Progress
Unfortunately, a lot happened in the last two weeks. There were still some midterms in the first week of the sprint, and then the quarantine occurred. There was a period of adjustment to online classes in the second week that hurt our progress as well. Fortunately, we were able to get a lot of our intended work done. Logun was able to get the client-side of the mobile app completed as Ramell handed over the last of the models for the views. The search bar is not yet completed, but Ramell also did some styling on our main tile component. Logun worked on getting the web app to update the embedded mobile app, but he is having issues with that. Tristan was unable to accomplish what he set out to do, detailed in the next section.

# Problems Encountered
Logun had issues getting the mobile app to save the updated JSON file. He hadn't thought about the fact that it probably wouldn't let you save anything to src. The normal filesystem package in Javascript (fs) also didn't work in this context, so he had to use React Hooks. Getting the timing correct was another issue as the GET request, the file read, and file write are all asynchronous. This was solved by using a timeout.

Logun also had trouble getting the web app to update its embedded mobile app in real-time. He is still working on the solution to that. 

Before Tristan could make any progress, school closed down and Tristan flew back home. Once word came out that school was closed down to the end of the semester, he flew back to GV, packed all of his stuff and drove home. This process took several days and had provided no internet services, so he was unable to make any progress.

# Projected Progress
We made some really important progress during this sprint. The app is now almost entirely rendered from a JSON file, and it is able to update from the server. Sprint 5 will be spent polishing the mobile app, adding the GVSU authentication, and finishing the web app. As mentioned in the previous sprint report, most web app views should be buildable from the mobile app components. By the end of Sprint 5, we should have something very close to our finished product.

Our [Velocity Chart](https://imgur.com/ODnjFXz) shows our average story points to be 8.67, with our last two sprints being very low compared to that. Our lack of story point accomplishments can be fetched up to the Coronavirus utterly disrupting our way of life. Even though we all went home, it is a large adjustment to go from a largely academic environment to a homely one. We hope to amend this problem through our quarantines hopefully allowing us the boredom to put our heads down and get this project done.

# Burndown Chart
As previously mentioned, a lot happened these past two weeks. We've all been busy adjusting to our new schedules and going home, so many of our story points were completed at the very end of the sprint or not at all. This adjustment to a sedentary life puts a greater toll on the mind than one might think. Just like the previous sprint, this shows our near completion of our mobile application and us putting our brainpower toward the web application.

[Burndown Chart](https://imgur.com/XwM289p.png)

# Teamwork Reflection
The Discord group died down a bit while everyone was finding their bearings during this crazy week. However, there isn't really any issue with our teamwork. We are all continuing to make progress on the app, and communicate with each other when we need to. 

# Conclusion
Extenuating circumstances meant we made slightly less progress than we wanted, but a global pandemic will do that to you. As we all adjust to the quarantine, Sprint 5 will go much smoother, and hopefully will show the completion of our mobile application and the modularity the web application will provide our sponsor.