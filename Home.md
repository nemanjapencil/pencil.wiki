## **app** smoke manual test procedure


### Creating new party

Steps to reproduce | Expected | 
--- | --- | ---
   Go to ```http://localhost:3000``` route | System redirects you to ```http://localhost:3000/login``` route   
  On the ```log in``` page enter superadmin credentials (```email :```, and ```password: ```)  | System redirects you to the form for adding new party    
fill in field ```Party name```, select ```Type``` (you can choose between ```Company``` and ```Consultant```), select ```Licence``` (you can choose between ```Free``` and ```Paid```),  and then fill in fileds for ```Admin first name```, ```Admin last name```, ```Admin email```, ```Admin password``` and then press ```ADD PARTY``` button|Success message
After successfull adding of a new party click on a tab for ```log out``` which appears on the left side and then click on ```Log out``` button to log out as a superadmin|System logs you out as a superadmin and you should see only standard log in page|

---
---
### Logging as admin 

Steps to reproduce | Expected | 
--- | --- | ---
  Enter now previously saved credentials for a new admin  |  System needs to redirect you to the ```http://localhost:3000/home``` page. In this route (```http://localhost:3000/home```), system shows ```To do's``` list and also ```Ongoing assessments``` if some assessment is previously saved in base   |

  ### `/home` route
  Steps to reproduce | Expected | 
--- | --- | ---
In ```To do's``` list click on checkbox input to seleck one or more tasks and then click on ```Mark as done``` button|Selected task should disappear and message 'To do is marked as done!' should be displayed|
 Click on icon in ```Go to task``` collumn in ```To do's``` list|Should redirect user to ```Progress tab```, but is is not implemented yet|
 Click on the pointer icon in ```Ongoing assessments``` row if there is previously saved assessment|System should redirect you to the ```http://localhost:3000/dpia``` route|



### `/progress` route
 Steps to reproduce | Expected | 
--- | --- | ---
in the left menu, click on ```Progress```|system redirects you to ```http://localhost:3000/progress``` route|
in ```milestones``` tab, click on ```Filters```, select or deselect milestone and click on ```Apply```||
click on ```Reset```||
click on ```Milestones and actions``` tab, select or deselect milestone and click on ```Apply```|
click on ```Reset```||


### `/controls` route
Steps to reproduce | Expected | 
--- | --- | ---
In the left menu, click on ```Controls```|System redirects you to ```http://localhost:3000/controls``` route|
Click on ```Add controll```, fill in ```Title``` and ```Please summarize the process step``` fields||
Click on ```ADD TASK OR COMMENT``` button and fill in ```Rasks description``` field, set ```owner due date``` and click ```Add task``` button, then fill in ```Comments``` input and Click on ```ADD COMMENT``` button||
Click on ```Submit`` button to save the card||
In the right corner of this page, click on ```Filters``` button||
In the ```Status``` collumn, click on radio input ```Available```| Only cards with status ```Available``` should be shown|
In the ```Status``` collumn, click on radio input ```In progress```|Only cards with status ```In progress``` should be shown|
Click on ```Reset``` button|Cards with both statusses are shown|
In the ```Tags``` collumn click on ```Security policy```, ```Organization of information security```, ```Asset Management```,```Human resources security```, ```Physical and environmental security```, ```Communications and operations management```, ```Access Control```, ```Information systems acquisition, development and maintenance```, ```Information security incident management```, ```Business continuity management```, ```Business continuity management```, then Click on ```Reset``` button||
Click on ```Views``` button then click on ```Status``` button |All cards are shown divided in ```Available``` and ```In progress``` collumns|
Click on ```Tags``` button||
Click on ```Views``` button then click on ```All``` button| All cards are shown|
In the right top corner of the card click on button, then click on ```Edit``` to change the card||
Edit ```Title``` and ```process step``` and then click on ```Submit```||
In the right top corner of the card click on button, then click on ```Delete``` to delete the card||

### `/risks` route
Steps to reproduce | Expected | 
--- | --- | ---
In the left menu, click on ```Risks```|System redirects you to ```http://localhost:3000/risks``` route|
Click on one or more checkboxes in ```Risk Sources``` section and then click on ```Delete``` button to delete selected||
Click on ```Add row``` button to add new row||
Click on top checkbox in a ```Category``` collumn to select all rows in a ```Risk Sources``` section and delete it by clicking on a ```Delete``` button||
Click on one or more checkboxes in ```Feared Events``` section and then click on ```Delete``` button to delete selected||
Click on ```Add row``` button to add new row||
click on top checkbox in a ```Taxonomy of feared events``` collumn to select all rows in a ```Feared Events``` section and delete them by clicking on a ```Delete``` button||

### `/assessments` route
Steps to reproduce | Expected | 
--- | --- | ---
In the left menu, click on ```Assessments```|System redirects you to ```http://localhost:3000/assessments``` route|
Click on ```Add assessment``` button||
Fill in ```Name``` and ```Summary``` inputs, select one or more users  and click ```Add``` button||
On the right side of the table with all previously saved assessments, click on button and then select ```Edit``` option to edit the assessment| System should redirect you to the `/dpia` route|
Turn back to `/assessments` route||
On the right side of the table with all previously saved assessments, click on button and then select ```Delete``` to delete the assessment| Assessment should be deleted|
Now click on ```Add assessment``` button to add new assassment and fill in ```Name```, ```Summary``` inputs, select one or more users  and click ```Add``` button ||
Click on a newly created card for that assessment which is located above the table with assassements if it is visible. If not, then find that assessment in the table below and click on button on the right and then select ```EDIT```|in both cases system should redirect you to ```http://localhost:3000/dpia```|


### `/dpia` route
Steps to reproduce | Expected | 
--- | --- | ---
In the left menu, click on ```Dpia```|System redirects you to ```http://localhost:3000/assessments``` route|
Check first if you are in adequate assessment by checking ```Selected assessment``` on the top of the page||
In the ```Data categories``` tab, select or deselect one or more checkboxes||
In the right corner of list item of ```Data categories``` tab, click on button, then click on ```Delete``` option to delete that list item| Data should be deleted|
In the right corner of another list item of ```Data categories``` tab, click on button, then click on ```Edit``` option to edit that list item||
In the edit window click on ```ADD TASK OR COMMENT``` button||
In the next edit window fill in ```description``` filed, select ```owner```,  pick```DueDate``` and click on  ```ADD TASK``` button | Check if it is showing correctly in the ```Tasks``` tab below|
Fill in ```Comments``` input with some data and click on ```ADD COMMENT``` button | Check if it is showing correctly in ```Comments``` tab below|
Close second edit window||
In first edit window fill in all input fields and click on ```Submit```||
After submit, enter in edit mode again to check if changes are saved||
Click on ```General``` tab||
Fill in all inputs with some data and in section ```What is the motivation for performing this DPIA?``` select or deselect some of the checkbox inputs and then click on ```Submit```||
Click on some onother tab and turn back to ```General``` tab to check if changes are saved||
Click on ```Purposes``` tab, then click on ```Add new``` button||
On newly formed list item, click on the button in the right corner of that list item and select ```Edit``` option||
In the edit window click on ```ADD TASK OR COMMENT``` button||
In the next edit window fill in ```description``` filed, select ```owner```,  pick```DueDate``` and click on  ```ADD TASK``` button | Check if it is showing correctly in the ```Tasks``` tab below|
Fill in ```Comments``` input with some data and click on ```ADD COMMENT``` button | Check if it is showing correctly in ```Comments``` tab below|
Close second edit window||
In first edit window fill in all input fields and click on ```Submit```||
After submit, enter in edit mode again to check if changes are saved||
On that edited list item, click again on the button in the right corner of that list item and select ```Delete``` option to delete it|List item should be deleted|
Click on ```Processing steps``` tab||
Click on ```Add new``` button||
On newly formed list item, click on the button in the right corner of that list item and select ```Delete``` option| Item should be deleted|
Click on some other tab, then come back on ```Processing steps``` to check your previously made changes||
Click on ```Data assets``` tab, then click on ```Add new``` button||
On newly formed list item, click on the button in the right corner of that list item and select ```Edit``` option||
In the edit window click on ```ADD TASK OR COMMENT``` button||
In the next edit window fill in ```description``` filed, select ```owner```,  pick```DueDate``` and click on  ```ADD TASK``` button | Check if it is showing correctly in the ```Tasks``` tab below|
Fill in ```Comments``` input with some data and click on ```ADD COMMENT``` button | Check if it is showing correctly in ```Comments``` tab below|
Close second edit window||
In first edit window fill in all input fields and click on ```Submit```||
After submit, enter in edit mode again to check if changes are saved||
On that edited list item, click again on the button in the right corner of that list item and select ```Delete``` option to delete it| Item should be deleted|
Click on ```Third parties``` tab, then click on ```Add new``` button||
In newly formed list item, click on the button in the right corner of that list item and select ```Edit``` option||
In the edit window click on ```ADD TASK OR COMMENT``` button||
In the next edit window fill in ```description``` filed, select ```owner```,  pick```DueDate``` and click on  ```ADD TASK``` button | Check if it is showing correctly in the ```Tasks``` tab below|
Fill in ```Comments``` input with some data and click on ```ADD COMMENT``` button | Check if it is showing correctly in ```Comments``` tab below|
Close second edit window||
In first edit window fill in all input fields and click on ```Submit```||
After submit, enter in edit mode again to check if changes are saved||
On that edited list item, click again on the button in the right corner of that list item and select ```Delete``` option to delete it||
Click on ```Security control``` tab||
Click on ```Data Subject controls``` tab||
Click on ```Risks```||


### `/admin` route
Steps to reproduce | Expected | 
--- | --- | ---
In the left menu, click on ```Admin```|After which system redirects you to ```http://localhost:3000/admin``` route|
In the ```Configuration``` tab, click on ```Add new``` button||
Give the name to the configuration, and click on ```Save``` button|`You successfully saved the cofiguration` message should be displayed|
Change the configuration from default to previously saved by selecting it in a ```Default configuration``` input| |
Click on ```Users``` tab and then click on ```Add new``` button|`Add new account` window should be shown|
In the `Add new account` window select ```Role``` and then fill in ```First name```, ```Last name```, ```Email``` and ```Phone``` inputs and click ```Submit```| New user should be added|
Select checkbox of the previously saved user from the table of users||
Click on ```EDIT``` and change users data, then click on ```Submit```|data should be updated|
select checkbox of the previously saved user from the table of users, then click on ```INVITE```| Check inbox of the email of the user you created. It should contain `Invitation for Pencil application` |
select checkbox of the previously saved user from the table of users, then click on ```DELETE```||

### logout from `Pencil application`
Steps to reproduce | Expected | 
--- | --- | ---
click on the account name in the upper right corner of the aplication and select Logout|system should redirect you to ```http://localhost:3000/login```|
 


