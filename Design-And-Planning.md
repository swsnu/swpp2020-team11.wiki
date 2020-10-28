# Document Revision History
- Rev 1.0 2020-10-30 - Initial submission
# System Architecture
![Untitled Diagram (1)](https://user-images.githubusercontent.com/26518231/96995758-a772cc80-1569-11eb-9fcd-d93cc8abde58.jpg)

Above architecture shows generalization of the entire system. 

Server gets requests from client. Nginx manages load balance to improve scalability and stability. Gunicorn will run django server with multi worker. Although python is a single thread language, we can use CPU resource as much as possible. 

Algorithm module to find a best plan will be written in C and deployed to AWS Lambda(serverless service) for improvement of performance. 

We will use three kinds of external service: TourAPI, Instagram, and Google Map. We will get place candidates from TourAPI and Instagram. TourAPI offers tourist destination and is managed by government. Also, we will crawl Instagram feed with hash tag and location and process. Since Instagram doesn't offer API, we will crawl Instagram data directly from web by alternative method. Lastly, we use Google Map API to use latitude and longitude from map image.

There are limits to get Instagram feed per day. We will run crawling and process them every day using Airflow(workflow management tool).

# E-R Diagram
![E-R Diagram](https://user-images.githubusercontent.com/26518231/97132594-cc925580-178a-11eb-99ad-f4a670aed406.jpg)

Rectangle with title stands for entity set. Attributes are listed inside rectangles. Attribute wrapped by brace means multi value attribute and indented attribute means constitute attribute.

Rhombus stands for relationship set. Rectangle without title and connected with relationship set means additional attribute expressed for that relationship set. 

Triangle with ISA text means "is a" relation. (e.g. Half Day Off table inherits plan table)

ASAP GO is basically a plan recommendation service, so mainly it has User, Plan, Place, Taxi entity. To find a best plan for customer we use information about customer's personality and features of place. We will get place data from Instagram, so we additionally need Instagram and Hash tag information. Although we offer only one type of trip, half day off, but we chose "is a" relation for scalability. If we want to add more type of trip we just need to add one more entity related with plan entity. rhombuses express every relationship between entities.

# Table Schema
![model_relations](https://user-images.githubusercontent.com/26518231/97114611-e43eef00-1734-11eb-9531-8f859f60fd88.jpg)

Rectangle stands for table schema. Attribute wrapped by brace means many-to-many relationship, connected by two direction edges with corresponding attribute. One direction edge represents a foreign key. 

# Front End Components
![frontend-components](https://user-images.githubusercontent.com/26518231/97084673-b46bea80-1653-11eb-82fa-12142c75f839.jpg)
## Front End Algorithms
### Container
- Header
  - onClickLogo(): Redirect to Main page.
  - onClickLogin(): Redirect to SignIn page.
  - onClickUserPage(): Show/Close UserMenu.
- Main
  - onClickNormalPlan(): Call backend Plan API and redirect to SuggestPlan page.
  - onClickSpecialPlan(): Call backend Plan API and redirect to SuggestPlan page.
  - onClickManicPlan(): Call backend Plan API and redirect to SuggestPlan page.
- CreateSuggest
  - onClickCreate(): Make new Suggestion and redirect to SuggestList page.
- PersonalityCheck
  - onClickPrev(): Show previous test questions.
  - onClickNext(): Show next test questions.
  - onClickSubmit(): Call popup SubmitPopup.
- SignIn
  - onClickLogin(username: string, password: string): Call backend signin API. If successful, redirect to Main page. Else, alert user for login failure.  
  - onClickSignUp(): Redirect to SignUp page.
- ModifySuggest
  - onClickModify(suggestionID: number): Modify Suggestion of suggestionID and redirect to SuggestList page.
- Review
  - onClickPlace(order)(): Change order state. Review page shows changed place.
  - onClickSave(): Make new Review and redirect to HistoryList page.
- SuggestList
  - onClickCreate(): Redirect to CreateSuggest page.
  - onClickPrev(): Show previous Suggestion list.
  - onClickNext(): Show next Suggestion list.
- SuggestPlan
  - onClickReservation(): Call backend reserve API and redirect to ReservationInfo page.
- ReservationInfo
  - onClickMainPage(): Redirect to Main page.
- SignUp
  - onClickSignUp(username: string, password: string, phoneNumber: string, dayOfBirth: string): Make a new user. If username is already used, alert user for signup failure. Else, call popup PersonalityCheckPopup.
- HistoryCheck
  - onClickPrev(): Show previous Plan list.
  - onClickNext(): Show next Plan list.
### Components
- UserMenu
  - onClickHistory(): Redirect to HistoryList page.
  - onClickPersonality(): Redirect to PersonalityCheck page.
  - onClickSuggestion(): Redirect to SuggestList page.
  - onClickLogOut(): Call backend logout API, and redirect to Main page.
- NotLoggedIn
  - onClickSignIn(): Redirect to SignIn page.
  - onClickSignUp(): Redirect to SignUp page.
  - onClickClose(): Remain in Main page. Main page calls popup NotLoggedIn again.
- SubmitPopup
  - onClickYes(): Call backend personality analyze API and save personality type to user. Redirect to Main page.
  - onClickNo(): Remain in PersonalityCheck page.
  - onClickClose(): Remain in PersonalityCheck page.
- QuestionItem
  - onClickScore(score)(): Save score in state.
- HistoryItem
  - onClickReview(planID: number): Redirect to Review page. 
- SuggestionItem
  - onClickModify(suggestionID: number): Redirect to ModifySuggest page of selected Suggestion.
- SuggestFormat
  - onClickModify(): EXISTS?
  - onClickAddressInput(): Call backend map API.
  - onClickUploadImage(): Call backend image upload API.
- PersonalityCheckPopup
  - onClickYes(): Redirect to PersonalityCheck Page.
  - onClickNo(): Redirect to Main page.
  - onClickClose(): Redirect to Main page.
# Front End Components Relation
![frontend-components-relation](https://user-images.githubusercontent.com/26518231/97085906-5cd17d00-165b-11eb-87c9-0bcc45a33dd8.jpg)
# Services
- reducer 에 대한 상세한 내용
- action

# API
 Model | API | GET | POST | PUT | DELETE 
 --- | --- | --- | --- | --- | ---
 **User** |user/login/ |X|Log in user|X|X
 &nbsp; | user/logout/ | Log out user|X|X|X
 &nbsp; | user/personality/ | X | Set item of personality | X | X
 &nbsp; | user/ | Get Logged-in state | Create new user|x|x
 **Plan** | plan/ | Get item of Suggested Plan|x|x|x
 &nbsp; | plan/reservation/ | Get item of information about taxi reservation|X|X|X
 &nbsp; | plan/history/ | Get item list of plan history |X|X|X
 **Review** | review/ | Get item list of review | Create New item for Review |X|X
 &nbsp; |review/:id/|Get item of Review|X|X|X
 **Suggestion** |suggest/|Get item list of suggestion history|Create New item of suggestion|X|X
 &nbsp; |suggest/:id/|Get item of Suggest|X|Update item of suggestion|X

# View
## Main Page ('/')
![main_page](https://user-images.githubusercontent.com/26518231/96968668-44267180-154c-11eb-889c-099edad771e5.jpg)
## Main Page Detail ('/')
![main_page_detail](https://user-images.githubusercontent.com/26518231/96969125-ee05fe00-154c-11eb-831b-0443059ef1d7.jpg)
## Sign Up Page ('/sign_up')
![sign_up_page](https://user-images.githubusercontent.com/26518231/96969330-4dfca480-154d-11eb-9aa0-b1efcdbd00d8.jpg)
## Personality Check ('/personality_check')
![personality_check](https://user-images.githubusercontent.com/26518231/96969479-8a300500-154d-11eb-9781-90f4d418292f.jpg)
## Sign In Page('/sign_in')
![sign_in_page](https://user-images.githubusercontent.com/26518231/96969695-b186d200-154d-11eb-84cd-81b44e5129d6.jpg)
## Suggested Plan Page ('/plan')
![do_you_want_to_go_view](https://user-images.githubusercontent.com/26518231/96970256-5acdc800-154e-11eb-9ef4-e12cb6f1935f.jpg)
## Reservation Information Page ('/plan/reservation')
![taxi_information_view](https://user-images.githubusercontent.com/26518231/96970351-851f8580-154e-11eb-88be-553ccd86688c.jpg)
## History List Page ('/plan/history')
![history_page](https://user-images.githubusercontent.com/26518231/96970241-56a1aa80-154e-11eb-8352-56336ca2c395.jpg)
## Review Page ('/review')
![review_page](https://user-images.githubusercontent.com/26518231/96970233-53a6ba00-154e-11eb-89fd-811623682c9f.jpg)
## Suggestion List Page ('/suggest')
![suggestion_list_page](https://user-images.githubusercontent.com/26518231/96970245-57d2d780-154e-11eb-98d9-9a7a0d4734a6.jpg)
## Create Suggestion Page ('/suggest/create')
![create_suggestion_page](https://user-images.githubusercontent.com/26518231/96970246-586b6e00-154e-11eb-9514-057e5f59d638.jpg)
## Modify Suggestion Page ('/suggest/:id')
![suggestion_modify_view](https://user-images.githubusercontent.com/26518231/96970338-7df87780-154e-11eb-86fa-b61599b96220.jpg)

# Planning
## Implementation Plan
![Implementation_plan_overview](https://user-images.githubusercontent.com/26518231/97113300-b6ee4300-172c-11eb-8490-f54d9883747c.jpg)

Divided based on the importance, dependency and difficulty of tasks. Important tasks are view related features and non-view related features (e.g. gunicorn, nginx, airflow) are additional features. Dependency of each partition is expressed through arrows. The level of difficulty varies between 1 to 5. 

 Field | Features | Difficulties(1-5) | Time(mins) | Sprints | Person | Challenge 
 --- | --- | --- | --- | --- | --- | ---
 **Main** | Go to suggested plan page with head count | 1 | 60 | 2 | &nbsp; | &nbsp;
 **Sign Up** | Sign up and go to main page | 1 | 60 | 2 | &nbsp; | &nbsp;
 **Sign In** | Sign in/out and go to main page | 1 | 60 | 2 | &nbsp; | &nbsp;
 **Personality Check** | Personality check and submit | 1 | 60 | 3 | &nbsp; | &nbsp;
 &nbsp; | Personality check using ML | 4 | 240 | 4 | &nbsp; | using ml api
 **Suggested Plan** | Calculate preference for place | 3 | 180 | 4 | &nbsp; | Set proper weight in rule base
&nbsp; | Find a best plan using algorithm | 5 | 240 | 5 | &nbsp; | Implement graph traverse algorithm in c, and deploy to lambda
&nbsp; | Show proper information | 1 | 60 | 2 | &nbsp; | &nbsp;
&nbsp; | Make an reservation | 1 | 60 | 3 | &nbsp; | &nbsp;
 **History** | Go to review page | 1 | 60 | 3 | &nbsp; | &nbsp;
 **Review** | Create review and go to history page | 1 | 60 | 3 | &nbsp; | Using google map api
 **Accumulate Place** | Create/modify suggestion and suggest list | 1 | 60 | 3 | &nbsp; | Using google map api
 &nbsp; | Data Crawling from instagram | 5 | 480 | 5 | &nbsp; | Using Airflow, Instagram crawling
 **Deployment** | Set Gunicorn and nginx | 3 | 120 | 5 | &nbsp; | Using gunicorn, nginx with aws

## Testing Plan
### Unit Testing
### Functional Testing
### Integration Testing

## Deployment Plan
