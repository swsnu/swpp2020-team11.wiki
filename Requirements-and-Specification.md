# ASAP GO (Team11)

## Document Revision History
<code>Rev. 1.0 2020-10-17 - initial version</code>

## Project Abstraction
What is trip? It is an exit from our daily routine. And If you just click a button, you can do that. ASAP GO is a Travel Recommendation service. It will Find a best plan based on a customer's personality and features of locations or activities. customer can get very limited information like pictures, keywords and total price. if customer wants to go, every preparation will be done automatically. And customer can start a trip right that moment

## Customer
ASAP GO is a service for these people: workers with an unplanned day off, students who had just taken their exam, couples who only need a new place to pay time with, and ANY people who want to escape from here ASAP. They don't have enough time to make a choice and don't know what they like or what makes them happy. We will give them a reasonable plan immediately.

## Competitive Analysis
### EarthRoulette
EarthRoulette is a site that randomly suggest city for trip and show photos of tourist attractions. The site gives some information about package trips and user can make a reservation.
### Triple
Triple is a app that suggest tourist attractions and restaurants in the city which the users select. In addition, users can see other's trip plans and the cheapest accommodations for the trip. And, the user can make a group for going on a trip together and share the plans made by group members! If users add places in their plan, they can see locations of each place and distance between places. In short, Triple help us to make effective trips that save money and time.

The users using these services should compare between many options and select some of them. It is a waste of time for people with their unplanned short spare time. But, ASAP GO is specialized in the function of a Custom plan. An algorithm calculate and predict preference and find a best plan for a customer. And, the most important feature is that if user just click a button, system automatically reserve every thing and user can start trip right now!

## User Stories

### <code>Story 1: Sign up</code> - Sprint 2

Actor: Those who want to use the main features of ‘ASAP GO’ service but not signed up yet.

Precondition: 
1. User does not have an account yet 
2. User is in the Login/Sign up screen 
3. User clicks one of the red, green, yellow, login, sign up button.

Scenario:
1. User clicks the ‘Sign up’ button at the bottom of log-in page.
2. The user is redirected to the sign up page.
3. The user is redirected to a sign-up form page and asked to fill in a form with necessary login credentials.
4. The user clicks ‘create account’ to create a new account.
5. If the given input is valid, redirects the user to the login page, and creates a new account.

Exceptions:
1. User exits without finishing the process
    - Don't save information in DB
2. Input nickname, birthday, email, phone number is not valid
    - Show invalid message for each item

Acceptance Test:
1. Given that the user has provided satisfactory login credentials (i.e. proper id and password)
2. When the user clicks on create account button
3. Then the system should create a new user entry in the database associated with the login credentials provided

### <code>Story 2: Sign up by social media account</code>

Actor: Those who want to use the main features of ‘ASAP GO’ service but not signed up yet.

Precondition: 
1. User has one of social media account

Scenario:
1. User clicks the ‘sign up’ button at the bottom of log-in page.
2. User is redirected to the sign up page.
3. User clicks on one of the social media icons (Facebook, Twitter, Instagram).
4. System delivers agreement form of providing necessary information.
5. User agrees the form.
6. System redirects user to the login page, and creates a new account.

Exceptions:
1. The provided social login credentials are already linked to another account
    - Show alert message "Already occupied account"
2. User exits without finishing the process
    - Don't save information in DB

Acceptance Test:
1. Given that the user has provided satisfactory social media account
2. When the user clicks on social media icon
3. Then the system should create a new user entry in the database associated with the login credentials provided
4. Then the system should create a new user entry in the database associated with the login credentials provided

### <code>Story 3: Log in</code>

Actor: Those who want to use the main features of 'ASAP GO' service

Precondition: 
1. User has signed up before, but has not logged in yet 
2. is in the Login/Sign up screen

Scenario:
1. When user enters website and redirects to the log in page.
2. User inputs id and password
3. System checks inputs for validation.
4. If either id or password is wrong, error message pops up and user returns to log-in page.
5. If id and password are both correct, the user is redirected to the main page.

Exceptions:
1. User id and password is not valid
    - show invalid message for each item

2. User exits without finishing the log in process
    - redirect home page

3. User causes errors several times
    - blocks corresponding IP to access the server for few minutes

Acceptance Test:
1. The user has provided valid id and password.
2. Then the system should show appropriate signed in pages for users.

### <code>Story 4: Check/Modify personal information</code>

Actor: Those who want to check and modify wrong personal information

Precondition: 
1. User had logged in

Scenario:
1. User presses Config button at the right upper end of page.
2. System redirects user to Config page.
3. User presses Personal Information section on header.
4. System requires user to re-input password on password input page.
5. User types in password, and system checks its validity.
6. System calls stored personal information and prints each of it as default in input section.
7. User checks it, and modifies email information typo, then presses Save button.
8. System stores and update new information.
9. Alert message "Save Changes"

Exception:
1. User types wrong password
    - Show alert message "Password incorrect: try again."
2. User exits without finishing the process
    - Don't save changes in DB.

Acceptance Test:
1. Checks whether checking user's modified personal information is valid works well.
2. Checks whether system calls exact selected user's information only.
3. Checks whether system updates information only when user pressed Save button.
4. Checks whether system blocks inappropriate access to Personal Information section.


### <code>Story 5: See Suggested places</code>
Actor: Those who want to see their Suggested places.

Precondition: 
1. User had logged in 
2. is in the Main Page

Scenario:
1. User presses Config button on right upper end of page.
2. System redirects user to Config page.
3. User presses Suggested Places section on header.
4. System calls stored Suggested places & memos and shows it as list.

Exception:
 1. There is no suggested place.
-show message "empty suggested place"

Acceptance Test:
1. Checks whether systems lists every stored places & memo.

### <code>Story 6: Create Suggested places</code>

Actor: Those who want to create their suggested places.

precondition:  
1. User had logged in
2. is in a page shows list of suggested place

Scenario:
1. User presses + button at the bottom of the list.
2. System renders Map API and place searcher on the pop-up page.
3. User searches desired place.
4. Map API shows map of this place, and user can control the scale of map and pick one spot.
5. System shows memo section on the right.
6. Memo section has current date as default input, and user can modify it or just keep it.
7. User presses Save button at the bottom of the pop-up page.
8. System saves location & memo as a tuple, and terminates pop-up page.
9. Redirect to Suggested Places section shows added place. 

Exception:
1. User exits without finishing the process
    - Don't save information in DB

Acceptance Test:
1. Checks whether called Map API works well, including searching location and scale control.
2. Checks whether memo section shows up only when user picked one spot.
3. Checks whether system updates information only when user pressed Save button.
4. Checks whether system blocks inappropriate access to Suggested Places section.

### <code>Story 7: Modify Suggested Place </code>

Actor: Those who want to modify suggested place 

Precondition: 
1. User had logged in
2. is in a page check list of suggested place
3. User had suggested place not approved yet

Scenario:
1. User click activated Modify Button
2. System redirected to Place Suggestion edit page
3. System calls stored place information and prints each of it as default in input section. 
(fields are picture, address, title, tag and brief explanation about place )
4. if user modify address, user can choose place in a map API 
5. if user modify pictures, user will select in a new window to select picture in local storage 
6. if user want to modify, User can modify title, tag and brief explanation about place
7. user click save button on the bottom. modified information is saved and redirect to suggested place list page
8. system shows suggested place list including modified place 

Exceptions:
1. User exits without clicking the save button
    - don't save changes in DB.
2. Map API is temporarily unavailable
    - alert message "API is unavailable".

Acceptance Test:
1. check buttons are activated only for not accepted place.
2. Can see information of the recommendation
3. Changes are stored in DB.

### <code>Story 8: Travel Recommendation</code>

Actor: A person who wants to get recommendation for a travel destination

Precondition: 
1. User is logged in.

Scenario :
1. User clicks on one of the red, yellow, and green buttons on the Main Page.
2. System redirects the user to the page containing the recommendation information.
3. The system renders photographs, tags, expected cost and expected return date of the destination.

Exceptions: 
1. If the user is not logged in.
    - give a warning that you are not logged in and redirect him or her to the log in page.
2. If the user come out of the setting page without pressing the confirmation button.
    - the reservation is not made and do not save the recommendation route.
3. If there is no recommendation available.
    - warn that there is no possible recommendation and redirects to Main Page.
4. User exits without clicking any button
    - Do nothing, but suggested plan is already saved 

Acceptance Test:
1. check recommendation is valid
(check location is right, time consumption is right, and price is right).
2. Can show information of the specific trip.

### <code>Story 9: Accept Recommendation </code>

Actor: A person who likes recommended plan 

Precondition: 
1. The user in Recommendation Page

Scenario :
1. User checks the result and click the confirmation button.
2. Reservations of Activity, restaurants, and transportation are made.
3. User is connected to the page in which he or she can confirm the reserved history.

Exceptions: 
1. Reservation is not available.
    - alert "You are late", redirect to main page

Acceptance Test:
1. Check Every Reservations are succeeded


### <code>Story 10: Deny Recommendation</code>

Actor: A person who dislikes recommended plan

Precondition: 
1. The user in Recommendation Page

Scenario:
1. User checks the result and click the deny button.
2. Redirect to the page asking reason for denying the recommendation.
3. The user write the reason for the deny and click the submit button.

Acceptance Test:
1. Check Reason for deny is stored in DB.
2. Check Recommended plan is stored in DB.

Exceptions:
1. There is no reason.
    -alert "please write the reason for denying"

### <code>Story 11: See the user’s trip history</code>

Actor: User who want to see their trip histories.

Precondition: 
1. The user is logged in.

Scenario:
1. Click “trip history” button in the Config page
2. System calls stored information about histories and render as a list
3. The user selects one in the list.
4. System redirect to Detail history page
5. System calls stored detail history information and render

Exception:
1. The user doesn’t have the trip history.
    - Show message “empty history” 

Acceptance test:
1. Compare the list and the backend data for the history.
2. System shows only for confirmed history.
3. The list is sorted by date of the trip.
4. Can see places and information of the specific trip.

### <code>Story 12: Review each place after trip</code>

Actor: People who want to inform managers of their satisfaction about their recommendations.

Precondition: 
1. The user has trip recommendation histories.

Scenario
1. User clicks the specific place in one of the trip history page.
2. System shows pop-up page with five-star rating table and comment input box.
3. The user estimates each place by five-star rating and write a simple comment.
4. After filling in the form, user clicks the submit button to confirm the review.
5. System shows alert "Review submitted".

Exception:
1. The user doesn't answer the five-star rate form.
    - System shows alert message “Please fill in the form”.
2. User exits without finishing the process
    - Don't save changes in DB.

Acceptance test:
1. After submit, the user can see the review by clicking the specific place.
2. The managers can see the user’s review in their management page.

## User Interface Specification
![KakaoTalk_20201016_204808716](https://user-images.githubusercontent.com/49562343/96255205-79cdd680-0ff1-11eb-900e-a4e23a4cfd75.jpg)

