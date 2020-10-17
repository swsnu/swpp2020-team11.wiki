# ASAP GO (Team11)

## Document Revision History
<code>Rev. 1.0 2020-10-17 - initial version</code>

## Project Abstraction
What is a trip? It is an exit from our daily routine. And If you just click a button, you can do that. ASAP GO is a Travel Recommendation service. It will find the best plan based on a customer's personality and features of locations or activities. Customers can get very limited information like pictures, keywords, and total price. if the customer wants to go, every preparation will be done automatically. And the customer can start a trip right that moment

## Customer
ASAP GO is a service for these people: workers with an unplanned day off, students who had just taken their exam, couples who only need a new place to pay time with, and ANY people who want to escape from here ASAP. They don't have enough time to make a choice and don't know what they like or what makes them happy. We will give them a reasonable plan immediately.

## Competitive Analysis
### EarthRoulette
EarthRoulette is a site that randomly suggests a city for the trip and shows photos of tourist attractions. The site gives some information about package trips and users can make a reservation.
### Triple
Triple is an app that suggests tourist attractions and restaurants in the city which the users select. In addition, users can see other's trip plans and the cheapest accommodations for the trip. And, the user can make a group for going on a trip together and share the plans made by group members! If users add places in their plan, they can see the locations of each place and the distance between places. In short, Triple help us to make effective trips that save money and time.

The users using these services should compare many options and select some of them. It is a waste of time for people with their unplanned short spare time. But, ASAP GO is specialized in the function of a Custom plan. An algorithm calculates and predict preference and find the best plan for a customer. And, the most important feature is that if the user just clicks a button, the system automatically reserves everything and the user can start the trip right now!

## User Stories

### <code>Story 1: Sign up</code> - Sprint 2

Actor: Those who want to use the main features of ‘ASAP GO’ service but not signed up yet.

Precondition: 
1. User does not have an account yet 
2. User is in the Login/Sign up screen 
3. User clicks one of the red, green, yellow, logins, sign up button.

Scenario:
1. User clicks the ‘Sign up’ button at the bottom of the log-in page.
2. The user is redirected to a sign-up form page and asked to fill in a form with necessary login credentials.
3. The user clicks ‘create account’ to create a new account.
4. If the given input is valid, redirects the user to the login page, and creates a new account.

Exceptions:
1. User exits without finishing the process
    - Don't save information in DB
2. Input nickname, birthday, email, the phone number is not valid
    - Show invalid message for each item

Acceptance Test:
1. Checks if the input is invalid, not be stored, and send an alert.
2. Checks if the input is valid, stored correctly.

### <code>Story 2: Log in</code> - Sprint2

Actor: Those who want to use the main features of 'ASAP GO' service

Precondition: 
1. User has signed up before but has not logged in yet 
2. is in the Login/Sign up screen

Scenario:
1. When the user enters the website and redirects to the login page.
2. User inputs id and password
3. System checks inputs for validation.
4. If either id or password is wrong, an error message pops up and the user returns to the log-in page.
5. If id and password are both correct, the user is redirected to the main page.

Exceptions:
1. User id and password is not valid
    - show an invalid message for each item

2. User exits without finishing the login process
    - redirect home page

3. User causes errors several times
    - blocks the corresponding IP to access the server for a few minutes

Acceptance Test:
1. The user has provided a valid id and password.
2. Then the system should show appropriate signed in pages for users.

### <code>Story 3: Check/Modify personal information</code> - Sprint 4

Actor: Those who want to check and modify wrong personal information

Precondition: 
1. User had logged in

Scenario:
1. User presses the Config button at the right upper end of the page.
2. System redirects the user to the Config page.
3. User presses Personal Information section on the header.
4. System requires user to re-input the password on password input page.
5. User types in password, and system checks its validity.
6. System calls stored personal information and prints each of it as default in the input section.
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
2. Checks whether the system calls exact selected user's information only.
3. Checks whether system updates information only when the user pressed Save button.
4. Checks whether the system blocks inappropriate access to Personal Information section.


### <code>Story 4: See Suggested places</code> - Sprint 3
Actor: Those who want to see their Suggested places.

Precondition: 
1. User had logged in 
2. is in the Main Page

Scenario:
1. User presses Config button on the right upper end of the page.
2. System redirects the user to Config page.
3. User presses Suggested Places section on the header.
4. System calls stored Suggested places & memos and shows it as a list.

Exception:
 1. There is no suggested place.
-show a message "empty suggested place"

Acceptance Test:
1. Checks whether systems lists every stored place & memo.

### <code>Story 5: Create Suggested places</code> - Sprint 3

Actor: Those who want to create their suggested places.

Precondition:  
1. User had logged in
2. is in a page shows a list of suggested place

Scenario:
1. User presses + button at the bottom of the list.
2. System renders Map API and places searchers on the pop-up page.
3. User searches desired place.
4. Map API shows a map of this place, and the user can control the scale of the map and pick one spot.
5. System shows a memo section on the right.
6. Memo section has the current date as default input, and the user can modify it or just keep it.
7. User presses Save button at the bottom of the pop-up page.
8. System saves location & memo as a tuple and terminates pop-up page.
9. Redirect to Suggested Places section shows added place. 

Exception:
1. User exits without finishing the process
    - Don't save information in DB

Acceptance Test:
1. Checks whether called Map API works well, including searching location and scale control.
2. Checks whether the memo section shows up only when the user picked one spot.
3. Checks whether system updates information only when the user pressed Save button.
4. Checks whether the system blocks inappropriate access to Suggested Places section.

### <code>Story 6: Modify Suggested Place </code> - Sprint 4

Actor: Those who want to modify suggested place 

Precondition: 
1. User had logged in
2. Is in a page checklist of suggested place
3. User had suggested place not approved yet

Scenario:
1. User click activated Modify Button
2. System redirected to Place Suggestion edit page
3. System calls stored place information and prints each of it as default in the input section. 
(fields are picture, address, title, tag, and a brief explanation about the place )
4. If the user modifies the address, the user can choose a place in a map API 
5. If the user modify pictures, the user will select in a new window to select a picture in local storage 
6. If the user wants to modify, the User can modify the title, tag, and brief explanation about the place
7. User click save button on the bottom. modified information is saved and redirects to suggested place list page
8. System shows suggested place list including modified place 

Exceptions:
1. User exits without clicking the save button
    - don't save changes in DB.
2. Map API is temporarily unavailable
    - alert message "API is unavailable".

Acceptance Test:
1. Check buttons are activated only for not accepted places.
2. Can see the information on the recommendation
3. Changes are stored in DB.

### <code>Story 7: Travel Recommendation</code> - Sprint 3

Actor: A person who wants to get a recommendation for a travel destination

Precondition: 
1. User is logged in.

Scenario :
1. User clicks on one of the red, yellow, and green buttons on the Main Page.
2. System redirects the user to the page containing the recommendation information.
3. The system renders photographs, tags, expected cost, and expected return date of the destination.

Exceptions: 
1. If the user is not logged in.
    - give a warning that you are not logged in and redirect him or her to the login page.
2. If the user comes out of the setting page without pressing the confirmation button.
    - the reservation is not made and do not save the recommendation route.
3. If there is no recommendation available.
    - warn that there is no possible recommendation and redirects to Main Page.
4. User exits without clicking any button
    - Do nothing, but suggested plan is already saved 

Acceptance Test:
1. Check recommendation is valid
(check location is right, time consumption is right, and the price is right).
2. Can show information on the specific trip.

### <code>Story 8: Accept Recommendation </code> - Sprint 3

Actor: A person who likes the recommended plan 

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
1. Check Every Reservation are succeeded


### <code>Story 9: Deny Recommendation</code> - Sprint 4

Actor: A person who dislikes the recommended plan

Precondition: 
1. The user in Recommendation Page

Scenario:
1. User checks the result and click the deny button.
2. Redirect to the page asking for reason for denying the recommendation.
3. The user writes the reason for the deny and click the submit button.

Exceptions:
1. There is no reason.
    -alert "please write the reason for denying"

Acceptance Test:
1. Check the Reason for denying is stored in DB.
2. Check the Recommended plan is stored in DB.

### <code>Story 10: See the user’s trip history</code> - Sprint 2

Actor: Users who want to see their trip histories.

Precondition: 
1. The user is logged in.

Scenario:
1. Click “trip history” button on the Config page
2. System calls stored information about histories and renders as a list
3. The user selects one on the list.
4. System redirects to Detail history page
5. System calls stored detail history information and render

Exception:
1. The user doesn’t have the trip history.
    - Show message “empty history” 

Acceptance test:
1. Compare the list and the backend data for history.
2. System shows only for confirmed history.
3. The list is sorted by the date of the trip.
4. Can see places and information on a specific trip.

### <code>Story 11: Review each place after trip</code> - Sprint 2

Actor: People who want to inform managers of their satisfaction with their recommendations.

Precondition: 
1. The user has trip recommendation histories.

Scenario
1. User clicks the specific place in one of the trip history page.
2. System shows a pop-up page with a five-star rating table and comments input box.
3. The user estimates each place by five-star rating and write a simple comment.
4. After filling in the form, the user clicks the submit button to confirm the review.
5. System shows alert "Review submitted".

Exception:
1. The user doesn't answer the five-star rate form.
    - System shows an alert message “Please fill in the form”.
2. User exits without finishing the process
    - Don't save changes in DB.

Acceptance test:
1. After submit, the user can see the review by clicking the specific place.
2. The managers can see the user’s review on their management page.

## User Interface Specification
![KakaoTalk_20201016_204808716](https://user-images.githubusercontent.com/49562343/96255205-79cdd680-0ff1-11eb-900e-a4e23a4cfd75.jpg)

