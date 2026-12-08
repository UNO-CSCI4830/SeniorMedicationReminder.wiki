# October
## 10/27/26
- Format: Team Meeting (Zoom)
### Features worked on / status report
- Andrew Webster set up GitHub, flask, initial webpage.
- Jacob Hamon set up pill reminder form's logic and presentation
- Ah Kaw Kuh Wah worked on the Account Setting of the website. Made the pages for the profile and setting which   included important personal information, emergency contact, and the ability to change any of the user details.
- Dor Rin worked Login page(html, css, js). The page has a login and create account for user. Plans to add forgot password page in case user forgets their password and phone number info in the create account page to send them authentication for future logins and reminder. 
- Kevin Hoang – Reorganize the structure of flask project and routed html/css/js files. 
- Beau Beattie worked on improving Andrew’s initial webpage with a dashboard and linked Jacob’s medication form to the dashboard.

### Things to work on
- Work on the styling for the profile and setting pages using CSS
- Create a Readme in GitHub with a wiki and license. Will do work towards the email and text message. 
- will do preliminary work into calendar

# November
## 11/03/2026
- Format: Team Meeting (Zoom)
### Features worked on / status report
Polished front-end logic.
Completed email notification logic.
### Things to work on
- Complete large chunk of readme/wiki
- Find someplace to send text messages

## 11/10/2026
- Format: Team Meeting (Zoom)
### Features worked on / status report
1. Database implementation (Kevin Hoang) 
- Store log-in credentials (Andrew Webster)  
  - Completed user registration 
    - Prevents duplicate email registration 
  - Password Security 
    - Implemented Werkzeug password hashing 
    - Passwords are not stored as readable plain text 
    - Login verifies passwords against their stored hashes 
  - User login 
    - Users sign in with email and password, the user’s ID and first name are stored in the session 
  - User logout 
    - Added a Flask logout route 
    - Connected the dashboard’s Log Out button 
    - Logging out clears the session and redirects to login 
  - Protected pages 
    - Prevents unauthorized users from accessing protected dashboard features 
  - User database 
    - Created a users table 
    - Stores account information and password hashes 
    - Enforces unique email addresses 
  - Medication ownership 
    - Added a user_id column to the medications table 
    - Connected medication records to individual accounts 
    - Updated medication queries to restrict access by user ID 
- More in-depth account creation (Dor Rin) 
- email system (Jacob)
- SMS text system (Jacob)
- We made to decision to have the users input their drugs themselves.
### Things to work on
- Try to move over to using nodemailer for SMS.
- Account deletion, add phone number, and caregiver email information to main user for reminders
- login stylings to sync with the rest of the program.
## 11/17/26

- Format: Team Meeting (Zoom)
### Features worked on / status report
Andrew 
- improved secure password updates 
- improved password validation 
- reorganized the validation checks to follow a more logical order 

Beau 
- Finished calendar system
- simplified medication creation system. 

Jacob 
- polished SMS and NodeMailer, added multiple emails at one time. 

Kevin 
– Finished account deletion 
- log out option 
- password change option in the account settings page.
- added phone number change in account settings
- added option to add caretaker/guardian email in account settings

### Things to work on 

- Connect email to reminder system 
- Connect text message to reminder system 
- Wiki for this meeting. 
- Enter phone number during account creation 
- Medication history 
- Improve layout for iPhone interface 
## 11/24/26
- Format: Team Meeting (Zoom)
Meeting consisted on dividing the project into parts where we can use Pytest to fulfill our individual assignments.

What we are testing 

Kevin- tested/will test database for Tested signup form submitted into database/Tested SignUp form for missing fields/Tested existing email notification 

Jacob completed tests:
1. Changing/adding Guardian email 
2. Changing phone number 
3. Changing password 
4. Deleting account 

- Andrew - Entering passwords 
- Dor - Html routes  
- Kuh - Html routes

Beau Completed Tests: 
1. Correct due timestamp based on creation time 
2. Displaying correct “overdue” text 
3. Saving medication dose history details 
4. Upcoming doses aren’t saved to history 

It was brought up that there was no way for the .js scripts that send emails and text messages to read the sqlite3 file. 
### Things to work on 
- Further work on nodemailer and twillio 
- Styling on account settings page to match main page 

# December
## 12/1/26
- Format: Team Meeting (Zoom)
### Features worked on / status report
- Nodemailer and SMStext now get data from sqlite3.

Meeting was about the final steps needed to meeting dateline. 

### Things to work on 
- Sprint 2 will be added to the wiki along with meeting notes.
- .js files will be integrated with the project.
- Jacob Will work on updating the wiki.
- Everyone will contribute as much as they can to the final document.
- Meeting on Monday with professor.