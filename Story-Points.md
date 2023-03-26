### Create Admin Profile Page: 2 story points
1. **Minimal functionality**: the Admin Profile Page require basic functionality, such as displaying user information and allowing basic account management tasks. There are no complex features or integrations required, the task is straightforward and easy to complete.

2. **Familiarity with the technology**: the team is already familiar with the technology stack required to build the Admin Profile Page, we are able to complete the task quickly and efficiently.

3. **Limited impact on the rest of the system**: the Admin Profile Page does not need to interact with other parts of the system in a complex way, it is a relatively isolated task. This makes it easier to complete without introducing significant complexity into the project as a whole.

### Create Admin Dashboard Page: 5 story points
1. **Complexity**: The creation of the Admin Dashboard is a more complex task than creating an Admin Profile Page, as it typically involves more advanced functionality and integrations with other parts of the system. The complexity of the task can increase if the Dashboard needs to display a lot of information, have a complex navigation structure, or require user interaction with data. Therefore, based on the potential complexity of the task, 5 story points can be a reasonable estimate.

2. **Technology**: The experience and skills of the team can  impact the complexity score of a user story. Since the team has experience building similar dashboards and working with the required technology, we may be able to complete the task more quickly and efficiently.

3. **Design and aesthetics**: The design and aesthetics of an Admin Dashboard are important to provide a good user experience. Design can be a complex task that requires both technical and aesthetic knowledge. Depending on the complexity of the design requirements, it can increase the overall complexity of the task.
4. **Integration with the system**: The Admin Dashboard is likely to have integration with other parts of the system, such as data sources, and user management. The more integration points, the more complex the task. This could result in a higher complexity score.


### Notify Users Using Emails : 8 story points.
1. **Complexity**: Sending notifications to the user when they have been selected for an interview can be done through several techniques, one technique is by sending firebase push notifications, which was at first investigated, but unfortunately the developer was not able to properly configure it, then, another method was consulted, OneSignalPushNotification, again, this method did not solve the issue, thus the developer opted for emails. 

2. **Technology**: The experience and skills of the team has impacted the complexity score of this user story. Since the team has less experience regarding this feature, if the team had more experience or has done this task before in one of the previous projects, then it could be done in a short period, with less effort, but in our case, it's the inverse that's why we assigned 8 story points. 

3. **Breakdown user stories**:In order to determine the user stories, this task was divided into subtask, first, configure the emailjs account, create a button, configure the email's template and finally configure the task. 

### Saved Jobs Page : 8 story points.

1. **Complexity**: Saving the jobs of every user requires the usage of both backend and frontend. Backend for generating the queries and fetching them from the database. Since we are using firebase (free plan), we have a certain quotas we should not be exceeding when fetching data. Hence, the code to fetch data from the database has been improved many times to keep the number of read operations minimal. 

2. **Technology**: The experience of the team has impacted the complexity of the user story. As most of the team members were not aware of the firebase quotas. Hence, they spent a lot of time trying to figure out how to improve the code. In addition to introducing many new concepts used in web development that have been used for the project. 

3.  **Breakdown user stories**: The user story has been broken into subtasks to have a structured design. Starting from a rough sketch to determine the UI, to final touches to finalize the page. 

### Employer Profile Page: 8 story points. 

1. **Complexity**: the Employer Profile Page requires basic functionality, such as displaying employer's information and allowing basic operations such as uploading the logo, changing the email address, as well as the company's name. The complex part is updating the employer's info on all documents in the database when any changes are made.

2. **Technology**: the team is already familiar with the technology stack required to build the employer's Profile Page, since we are using the same styling used for the job seekers. 

3. **Breakdown user stories**: the employer's Profile Page has been broken into subtasks to have a structured design. Starting from a rough sketch to determine the UI, to final touches to finalize the page. 
