## Overall System

The overall system architecture is fairly straightforward. Django is a Python-based web framework that handles the majority of the details of our system. Django will make calls to and receive data from our database. Uniquely, since the framework handles the direct queries, the database can be SQL-based or some other format custom to the client’s needs. Django also interacts with the webpage by creating the appropriate pages from templates and receiving requests sent from the page. Bootstrap, a mainstream HTML, CSS, and JavaScript library, contributes its own input into the raw pages originally created by Django resulting in an aesthetic, mobile-friendly website with multiple pages.

![](https://github.com/leochely/minesCrowdsourcing/wiki/images/systemArch.png)

## Database Schema

Since our website is a platform for users to create and complete tasks, our database contains two main entities: users and tasks. To remove redundancy in our tables, we have an additional helper entity that handles transactions. A user, who has the permission to be requester, can post many tasks. Thus, requester and task have a one-to-many relationship. To continue, one task can be completed by many participants. So, task and participant also have a one-to-many relationship. Lastly, each transaction has an associated user; thus they have a one-to-one relationship. 

![](https://github.com/leochely/minesCrowdsourcing/wiki/images/models.png)

## Task Life Stages

A task goes through five main stages in its life.  

### Create
The first stage a task can be in is the creation stage. Here, researchers can fill out a form containing multiple pieces of information. In this form, we ask researchers to include a Google Form link, and we verify that the link only directs to a Google Form for security reasons. The Google Form will hold the content of the task (via a survey or some other template), and must be created independently from the Crowdsourcing System website before creating a task. Another important note is that researchers wanting to post a task must first receive approval from the website administrator. In the future, this could hopefully be automated since this supplemental feature was outside the scope of this project. Also in this step, researchers should fill out an index-to-index transfer form provided by the CSM Controller’s Office to provide the appropriate funding for their project as outlined above in the Payment System Architecture.  

### Publish 
In order for the task to “go live” and become available to the general Mines community, the website administrator must first approve the task. This manual step is once again intentional to ensure that the task abides by Mines’ research standards. The administrator should be sure that task appropriate in content, the research project has been approved by the Human Subjects Team, and all of the appropriate funds were successfully transferred to the Crowdsourcing Servicing Fund.  

### Contribute
This is the stage where the task is “live”. Any member of the Mines community will see the task in the “Available Tasks” page and have the option to see its details. After the participant has finished the task, they will be able to mark the task as “completed”. This action adds that participant to a task-specific list of contributors. This action will also add this task to a personalized history. 

### Reward
In order to keep users from maliciously completing a task with faulty information, the Crowdsourcing System allows those who created the job to personally verify that the participant should be awarded for quality work. The researcher would first access the results in the Google Form. Then, they would click on the desired task in their “See My Tasks” page where they would see a list of contributors specific to that job. So, the researcher would click on the corresponding user they would like to compensate and confirm selections. The researcher has option to complete this process while the job is still published or after the job has been completed. When the participant has been confirmed that they should be paid, their account balance will increase by the job’s posted payment amount. Our system does not allow requesters to reverse their confirmation of payments. 

### Completion
The final stage in the life of a task is completion. After the maximum number of participants or after the end date has passed, the task will close. It will no longer be available for contributions, and the general Mines population will not be able to see the job. It will move into the history of the requester’s tasks. Furthermore, the requester will also be able to click on the task and view its contributors for the purpose of compensating participants for their work as described in the Reward stage. 

