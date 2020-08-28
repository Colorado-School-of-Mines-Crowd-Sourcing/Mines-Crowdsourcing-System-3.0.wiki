MCS fundamentally relies on a payment service in order to function. 

## Money Flow

A general Crowdsourcing Servicing Fund is established with a unique index number. This index number never changes and is never associated with a particular grant or department account. If a requester creates a task, they first must authorize the total task’s payment amount to be transferred into the Crowdsourcing Servicing Fund before the task can be published. For example: The MIRROR lab wants to create a task where 200 people take a survey payable at $2/survey. The MIRROR lab must transfer $400 from their index fund to the Crowdsourcing Servicing Fund in order for the survey to “go live”. When students complete tasks and want to redeem their accumulated balance, the appropriate funds are guaranteed to be available in the Crowdsourcing Servicing Funds account because the researchers have already transferred the appropriate amount. 

![](https://github.com/leochely/minesCrowdsourcing/wiki/images/paymentArch.jpg)

## Advantages 

With this frontloading design, if a user does not redeem their money for an extended period of time, then they do not have to be concerned about an unavailable redemption due to expired grant funding or terminated department accounts. 
Additionally, the frontload ensures that the requesters are honest and do not over-promise funding to users. Having the single index number for the servicing account makes individual payments to each participant possible; the transaction for Student Activities, Involvement, and Leadership (SAIL) office or the Controller’s office is only out of a single index number instead of multiple indexes. This makes the transaction simpler and more feasible. So, a simple payment request will be generated, signed, and sent by the Crowdsourcing Servicing Fund Manager to the appropriate department on campus. 
	
## Potential Flaws

This process has some pitfalls that we foresee. To summarize, this system has the flaw of not handling excess money in exchange for the benefit of handling possible under-funding conflicts. More specifically, we have identified the following three flawed scenarios. 

1. The scenario when a requester authorizes 200 students to complete a task and only 150 students actually finish. The excess money would have to be transferred out of the Crowdsourcing Servicing Fund back into the original index. The Crowdsourcing Servicing Fund Manager will need to be notified of the extra funding and the appropriate index-to-index transfer paperwork.
2. Grant money expires before the student redeems their balance. For example, if a student completes a task as a freshman but does not redeem their balance until they are a senior, the grant may expire in that time frame. In that time gap, the grant may need additional authentication proving the money was spent within certain requirements.
3. Similarly, a student never redeems their balance. This process does not have a clear direction of what is to be done with the leftover money especially if the original funding source has since been terminated. 

Technically, we implement this payment system by ensuring that we require the users to enter the necessary data to populate a index-to-index transfer form and a student voucher form. Django’s Crispy Form library takes care of formatting the HTML form used for the task creation. This data is then placed into a new Task object that Django stores in the database. Next, we display various logistical requirements to the users on the redeem page. Finally, once again using Django’s built in functionality, the website retrieves, groups, and displays the payment info for the admin’s use.  

