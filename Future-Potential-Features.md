# Implemented

### Allow Requester to Terminate Tasks
Future iterations of the Mines Crowdsourcing Platform could include a button allowing the requester to terminate a task before the expiration date/maximum number of participants has been met. However, please be aware that in order to implement the button, it would require significant refactorization of the current payment system.

### Robust Searching
Allow the users to search on a variety of fields such as the end date, reward, title...
An addition to the current state of this crowdsourcing system would be the incorporation of elastic search - an open source, distributed search engine built on Apache Lucene.  This would allow administrators to utilize ingestion tools (Ex. ElasticSearch API or Logstash) to send forms to the ElasticSearch engine, which would then add searchable references to the form and allow extremely efficient/flexible searching using the ElasticSearch API.

# Accepted

### Scripting for job posting/completion
Allow users to post or complete jobs fro scripts/CLI. Should be similar to what ahs been done in the security report, just need to write down the documentation for users who want to use these methods.

# Rejected

### Google Form API
To allow the creation of custom job templates, we recommend the use of Google’s Form API.  This API would enable requesters to custom tailor the format of their templates (i.e checkboxes, text fields etc.). This would also add further security to our website by bypassing the need to verify that the task’s link is not malicious. However, be forewarned that this could be a more time consuming feature as one must write in custom Google code for a full integration between Google Forms and our website. 

# Waiting for approval 

### Minimum Transfer Amount
SAIL and the Controller’s Office are not going to process $0.25 transfer requests. They will have some minimum amount required in order to process the payment or money transfer. Currently, the system is hardcoded with minimum amount of $5. However, this is purely developers’ speculation and will need to be verified with SAIL/Controller’s Office. 

### Generate and Autofill Payment and Fund Transfer Forms
Although CSM’s payment system requires physical forms and live signatures, this website could ease the manual process by automatically populating set templates for the appropriate forms with the information ready to be printed off. The first form we recommend implementing would be for paying participants. This would form would likely be the Voucher Request Short Form found on the Mines Controller’s Office website. The implementation we invision is to have a button for the admin to download either a csv or pdf document on each transaction via Django HTML to PDF methods or similar. The second form we recommend is an index-to-index transfer form which is currently only available as a physical form with two carbon copies. 

### Mines Multipass
The client initially desired us to create a crowdsourcing platform that started small for the Mines’ community only. Thus, the current payment design of our website largely rests on the assumption that all users are members of the Mines’ community. Also, we are relying on the fact that the Mines’ community holds to higher ethical and moral standards to ensure that task content is appropriate. A major step that needs to be taken to reinforce this exclusivity is the integration of Mines Multipass into the sign up and login process. We conducted some preliminary research into integrating Multipass. Here is a brief outline of steps:
. Apply to ITS to receive permission for using Multipass
. CPW and Dr. Yue both will need to be involved
. Need to negotiate special permission for CWID
. Need to know server location (may or may not accept Heroku)
. Install Apache so that Django will operate under Apache Server
. Install Shiboleth package from Apache
. Work with CPW to resolve technical details of calling user information. This could be a couple of hours of decently straightforward work or could be messy. 

### Confirmation Emails
To augment validation throughout the crowdsourcing platform, sending confirmation emails to the requesters and participants for key events such as sign up, task creation, and task completion will provide the users with valuable backup documentation/data in case of any externalities or loss.

### Reporting for the Admin
The ability for the admin to sort tasks, transactions, users, and so on based on certain criteria (pending, published, completed, requester, etc) would be much more convenient and user friendly. Moreover, reports are vital in proving that the system is worthwhile to the school. Thus, the administration should have access to reports tracking the total number of tasks being published, the total number of participants completing tasks, and so on. Also, the administration would likely desire to keep records of various index-to-index transfers on this site. This would be helpful to keep track of what funding came from where. 

### Tag Restrictions
Initially, the client desired tags to be a set list of tags for the requesters to choose from when they create a task. This could bound the list of tags to ensure a quick search of all tasks. However, this would need to be reviewed again by the client as this would be difficult to implement without knowledge of all the researchers’ tag needs.  

### Database Clean Up
Quality code ensures that memory is cleaned up after it is used. However, this project does not yet have a script to clean up the database as that was not prioritized this semester. This should be very quick and easy to implement as the architecture already exists. 
