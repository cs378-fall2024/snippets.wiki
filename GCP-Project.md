Follow these steps to set up your group's shared GCP project for this class. You want to end up with one GCP project per group, which means that only one person per group needs to go through these steps. 

### Create a GCP project

1. Go to the [GCP Console](https://console.cloud.google.com) and log in using your gmail account (not your utexas account). If you do not have a gmail account, please create one now before proceeding.

2. Once logged in, if you have never used Google Cloud Platform before, you will see the following: Click on **Try for Free**. GCP gives you $300 initially as a free trial, which is for your personal use. If you have used GCP before, you won't see this free trial option and you can skip to step 4. 

![](https://github.com/cs327e-spring2019/snippets/blob/master/Screenhots/Google%20Try%20for%20Free.PNG)

3. Please enter all the information in the form. (Note: Though credit/debit/bank account information is being asked for, you will only be charged if you exceed the $300 credit. We will be creating a billing alert to avoid this issue.)

4. Create a new GCP project by clicking on the drop-down at the top of the page and selecting new project. If you signed up for the free trial, a GCP project should have been created for you by the name of **My First Project**. 

5. Change the name of your project to match your code repository name. If you don't know your repository name, talk to your partner and agree on a name before continuing. To rename the GCP project, click on the three dots on the top right on the navigation bar and click on **Project Settings** in the dropdown.

![](https://github.com/cs327e-spring2019/snippets/blob/master/Screenhots/three%20dots.PNG)

6. Under **Settings**, you will be able to rename the project. 

### Grant permissions on your project

7. Click on the navigation menu on the top-left corner, select **IAM & admin**, and navigate to the **IAM** menu.

8. Click on **Add** to add the instructor account as a co-owner of your GCP Project. This will give the instructors access to your GCP Project for grading and debugging purposes.

9. Enter **cs378.fall2024@gmail.com** in the **New Members** input box. Under **Role**, select **Project** and assign the **Owner** role to this email account.

10. Repeat the previous two steps with your partner's gmail account, so that they can access your shared GCP project. 

### Requesting a GCP coupon

11. Retrieve your coupon from this [link](https://gcp.secure.force.com/GCPEDU?cid=k26JqA7ixbfEpJmoROgwpIYfxBu%2BNYytwGW3%2BBUd8iFhpNihFSlPU6Y7WTPGAPIu/).

12. After submitting the form, you should receive an email asking you to verify your information; upon verification, you will receive your coupon code by email.

### Activating your coupon

13. Before moving forward, please ensure that you are logged in to your gmail account and not your utexas.edu account.

THE UTEXAS.EDU ACCOUNT IS ONLY TO BE USED FOR RETRIEVING YOUR COUPON CODE. THE ACTIVATION OF THE COUPON MUST BE DONE ON THE GMAIL ACCOUNT. IF YOU HAVE ANY QUESTIONS ABOUT THIS, PLEASE STOP HERE AND POST YOUR QUESTION ON ED OR COME TO OFFICE HOURS.

14. Once you receive your coupon code, log out of your utexas account and log in to your gmail account before activating your coupon. Click [here](https://console.cloud.google.com/education) to activate your coupon.

15. Copy and paste your coupon code into the form and click Accept and Continue. This will activate the coupon and a billing account will be created.

### Linking your GCP Project to your billing account

If you are a new GCP user and have signed up for the free trial, you should skip this section and go directly to step 20. 

16. Click on the billing menu

17. Look for My Projects on the Billing dashboard

18. Locate your GCP project and click on the three dots next to it.

19. Select 'Change billing' and choose your billing account from the dropdown and, click on Set Account.


### Create a billing alert

Create a billing alert so that you get notified when you are running low on credits. When you run out of credits, your group will need to request a coupon.  

20. Click on the navigation menu on the top-left corner, select **Billing**. 

21. From the Billing overview page, click on the Budgets & alerts link on the left-hand side of the page. 

22. Click on the Create Budget button and fill out the form as follows:
    * Budget name: Free trial budget
    * Time range: monthly
    * Projects: make sure that your project shows up in the drop-down (Note: if you only have one project you may not see it)
    * Services: all services
    * Uncheck Discounts
    * Uncheck Promotions and others
    * Budget type: specified amount
    * Target amount: $100
    * Keep the default alert threshold rules of 50%, 90%, and 100%. 
    * Make sure that Email alerts to billing admins and users is checked
    * Click the Finish button


