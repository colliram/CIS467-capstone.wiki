# Abstract
College can be a taxing experience on all students at this level mentally. The pressure of academics, social life, and finding a new purpose can cause all sorts of stress mentally. Grand Valley State University offers a counseling center that does its best to manage any student that comes to them with any issues they are having, or any faculty or staff that needs guidance with a student they are suspect of. There is an issue with this, as there is a high volume of people utilizing the counseling center, and needing to use the counseling center after hours.

The counseling center wanted us to create a resource for guiding faculty and staff to dealing with students exhibiting mental health issues. This resource takes the form of a mobile application, so faculty and staff will always have this resource with them, and will provide the necessary resources for guiding staff. As programmers we do not have the credentials for putting the information on the app, so a web application was made as well so the counseling staff can put the information on there. Authentication methods allow us to prevent students from using this resource, as it could cause more harm than help if they are in a poor mental state.

# Introduction
The counseling center informed our team that faculty and staff were supposed to be given what is called the "red folder", which was often put into a filing cabinet to never be seen again. It provides some resources for guiding them with dealing with mental health issues. Most faculty and staff that we've talked to said that they have never seen or heard of this folder. Even if they have, if they receive an email from a student late at night, or a student has a meltdown during class, they would not have this resource with them or be able to reach out to the counseling center. This can lead to ignoring the issue, which can lead to greater problems. By giving a resource that they will always have on them, this will hopefully deal with mental health on a greater scale while also reducing the volume of people using the counseling center as a resource.

The mobile application has a login wall to prevent students from accessing the information. The Ionic Framework that we are using lets us create our applications to work on all devices, from iOS, to Android, and internet browsers. The framework uses React, and uses MobX for holding the storage of information and state of the application. Firebase is being used for our authentication method, as it allows us to use the Google Authentication for our mobile application so it is compatible with GVSU faculty and staff accounts. It is also used for the web application, but for registered emails and passwords, not utilizing Google Authentication. The communication from the web app and the mobile app is done through I DO NOT KNOW.

# Mobile Application
The mobile application utilizes the Ionic framework for React, created in the TypeScript language. This means that this project is broken down into interchangeable components. We also use MobX to handle whether a user has logged in, and to populate the information on our application. We also use Firebase's Google Authentication service for authorizing our users, since GVSU's account system is hooked in with Google.

Other sections here probably


### Firebase and Authentication
Firebase provides more tools than just authentication. They provide hosting, database storage, and all sorts of goodies. We chose to use this because of its simplicity and interconnection with Google. GVSU's emails are wrapped in Google's suite of services, and with being able to set a domain for what accounts can use our application lets us allow only GVSU faculty and staff access the application with their already existing accounts. Firebase's authentication also allows us to view all of the users that have signed into our application, so we can manage our users if we need to.

Upon opening the app and pressing the login button, users are redirected to GVSU's central login service, where they can sign in with their username and password. Upon logging in, Firebase checks that the login was successful, and once that is done they are allowed to access the application. With Firebase and MobX, when closing and opening the application, we can verify that the user has already signed in on the device, and pressing the login button does not redirect but just allows access to the application.



# Web Application
The web application also uses Ionic and Firebase. Instead of Google Authentication, it uses an email and password system for users to login, as we do not want any GVSU member to be able to access this.

Other sections here probably

### Firebase and Authentication
Unlike the previous use of Firebase in the mobile application, this time we use an email and password chain for allowing users access to the web application. We need tighter security on this as we only want those that have the professional credentials to have the tools for modifying the mobile application.

Users are currently redirected to a login screen upon entering the url, where submission of an authorized username and password will allow them to access the rest of the application. Once they are authorized, they are given access to sign up new users by entering an email and password. We only keep the state of the authorized user during the session, so once they close the web app they will no longer be logged in, and will have to login again to access. With Firebase we can manage the users that have been created for this application. We can add a user there, or remove users.


# Software Engineering Code of Ethics and Professional Practice

_Principle 1.01 Accept full responsibility for their own work_

We acknowledged each others contributions to this project, and tasks assigned to each individual was done by the individual. We each took up our own tasks and made sure it worked for the benefit of the team.

_Principle 3.07 Strive to fully understand the specifications for software on which they work_

As we did not know much about the design of our application from our sponsor, the issue we were trying to address, and the relevant information to put into the application, it was important for us to all collaborate to define the specifications and understand them.

_Principle 3.08 Ensure that specifications for software on which they work have been well documented, satisfy the users’ requirements and have the appropriate approvals_

Once the specifications were hashed out, we were able to act on this in creating documentation of our work and the various tasks we needed to complete to meet our specs.

_Principle 3.10 Ensure adequate testing, debugging, and review of software and related documents on which they work_

We needed to talk to our sponsors consistently to help guide them in their vision of an application, which constant revision meant constant testing.

_Principle 5.03 Ensure that software engineers know the employer’s policies and procedures for protecting passwords, files and information that is confidential to the employer or confidential to others_

We understood that what we were creating needs to be protected from students, so we put methods in place for protecting that information.

_Principle 5.04 Assign work only after taking into account appropriate contributions of education and experience tempered with a desire to further that education and experience_

We started off assigning work slow, as part of the team had not had much experience with React, and even less using Ionic. It was important to not create tasks that were too big so we could get them done in a reasonable amount of time. We assigned our story points based off of the difficulty to the individual rather than in general.

_Principle 8.02. Improve their ability to create safe, reliable, and useful quality software at reasonable cost and within a reasonable time_

We worked to create this app to the best of our ability to a high degree of satisfaction from all parties involved. Using free frameworks and API that have some familiarity allowed us to lower our costs and raise the quality of our work.

_Principle 8.06 Improve their knowledge of this Code, its interpretation, and its application to their work_

With working in React, our team has developed knowledge that was either never there or not fully developed. Now we can use Ionic and React in our coding careers now that we have a better understanding of how it works.

# Teamwork Reflection
We organized our communication with each other through Discord. Any form of communication that was needed could be done with a quick message, and could be responded to quickly with having the mobile app as well. We would have Discord calls before the end of our sprints to discuss what we were doing, but most communication was done through messages because of our conflicting schedules. We also organized our work into portions that would not heavily rely on each other. We had Logun working on the web app as well as the communication between mobile and web apps. Ramell worked on component architecture, system design, and general project leader. Tristan worked on developing views, some components, and integrating authentication. We would help out in each others areas when necessary, so there was some crossover with our division of labor.

Tristan has learned much more about React, hybrid application development, mobile development, and general development practices throughout this project. He feels like he was able to get work done in a reasonable amount of time, as well as learn how to manage a project more effectively and communicate with teammates frequently.

Ramell has learned

Logun has learned


# Conclusion

### Lessons Learned

We learned that everyone comes from different places in experiences and education. It is important to let people grow their own way and not expect everyone to be at the highest level or the same level. People learn at their own pace. It is also important to communicate consistently. It's what helped us learn, fix mistakes, and keep everyone informed of our current status. Organization of the project is highly important, as well as making sure that everyone is contributing.

### Difficulties

We faced a number of difficulties throughout this project. The main one was Logun and Tristan's unfamiliarity with React and non-professional experience with coding. This meant that the whole team started at different points in education and experience, leading to a slow start and many complications with the code due to lack of understanding.

The Coronavirus epidemic lead to some drastic changes in our normal lives, which heavily impacted our work on this project. Tristan spent an entire sprint having to travel back home to Oregon and move out due to this, Ramell lost his job YOU CAN TAKE THIS OUT IF YOU WANT, and Logun INSERT SOB STORY HERE. We all had to learn how to work with us all in different time zones, new environments, and how to be effective in a completely online schooling system. This also affected our communication with our sponsor and each other, leading to more disarray.

### Future Work
The initial hope of this project by the counseling center is for it to go beyond Grand Valley State University to other schools. Ramell is going to continue to work with our sponsor over the summer to get the web application and mobile application ready for deployment.

### Keys to Success

We found that we were fairly well prepared to take this project on from our previous experiences at GVSU and in our professional lives. Organization and setting expectations is highly important to succeed in this course, as there are due dates only every two weeks. Consistent communication also helped us out, as it is what drives us to fix our mistakes and make sure that everyone is on the same page. This communication is not only important between team members, but with the sponsor as well to keep them engaged with us and not forget.