# *Cago*

## Requirements and Specification Document

### Document Revision History

| **Version** | **MM-DD-YYYY** | **Comment** |
| --- | --- | --- |
| 1.0 | 10-14-2022 | initial version |

### Team Information

| **Name** | **Student ID** | **Github username** |
| --- | --- | --- |
| Choi Joonwoo | 2020-17316 | askrid |
| Jeon Hyeongmin | 2020-12228 | jhm1313 |
| Oh Jinho | 2017-18444 | ozeeeno |
| Park Jihyeong | 2017-11393 | ImPJH |

---

## Project Abstract

*Cago* helps people to decide which cafe to go by providing customers' reviews such as 'cafes with a nice mood' or 'cafes with tasty coffee beans'. The customers can leave a review for each menu which enables the other visitors to get more detailed information about the cafe.

*Cago* provides highly useful information to people who want to visit cafes. *Cago* will inform the crowdedness of each cafe and reviews of menu by menu, serve as a window to connect between people, and finally provide a new experience in using cafes.

*Cago Admin* is a client built for the cafe managers. One can provide useful information on *Cago Admin* dashboard, or post articles on the board and check the responses from the customers. Hence, *Cago* can be used as a 2-way communication window between a cafe and the customers, which was traditionally achieved through social media services e.g. *Instagram*.

## Customer

- Cafe managers who want to provide customers with useful information about the cafe and make them want to visit more. Also, one can directly communicate with its customers through *Cago Admin*.

- Cafe customers who want to take full advantage of the information provided by *Cago*, so that one can figure out which cafe nearby is truly worth it to visit.

## Competitive Landscape

### *Yelp*

*Yelp* provides a local platform for consumers to connect and transact with local businesses by requesting a quote or making a reservation and viewing reviews of restaurants. *Yelp* also acts as an SNS for people who are interested in exploring a famous restaurant.

However, *Yelp* is not specialized for cafes, and recommendations are mainly dependent on advertisements of the restaurants. Furthermore, *Yelp* does not provide information such as crowdedness.

### *Review Duck*

*Review Duck* is a cafe recommendation application which recommends cafes based on 5 elements: taste, mood, service quality, environment, and price. It also provides reviews written by the customers, and has interesting features such as cafe recommendations by user's MBTI.

However, *Review Duck* mainly focuses on customer experience, which means that there's virtually no way to communicate between a cafe and the customers.

## User Stories

### 1. *Cago*

#### 1. 1. Sign In

**Actor**

- Registered users who want to use *Cago*

**Scenario**

- When the user accesses *Cago*, 'Sign in' page shows up. 'Sign In' box, and 'Sign Up' button appear.
- 'Sign In' box includes an email field, password field, and 'Sign In' button.
- When the user types in all the fields in the box correctly and clicks the 'Sign In' button, the user can sign in. After signing in, the user is redirected to the 'Main' page.
- The valid form of email, and password is as follows:
    - email: Refer to [RFC 5322](https://datatracker.ietf.org/doc/html/rfc5322)
    - password: A string of 10 to 20 characters including uppercase and lowercase letters, numbers, special characters.
    - If an user wants to sign up for *Cago*, the user can click the 'Sign Up' button.

**Acceptance Tests**

1.  - Given the user has filled out the fields with valid email and password
    - Given the given credentials matches the user database
    - When the user clicks the 'Sign In' button
    - The user is redirected to the 'Main' page

2.  - Given the user has filled out the fields with valid email and password
    - Given the given credentials do not match the user database
    - When the user clicks the 'Sign In' button
    - The user should see the following alert message 'Incorrect email or password'
    - Then the user should remain on 'Sign in' page

3.  - Given the user has filled out the fields with an invalid email
    - Then the user shouldn't be able to click 'Sign In' button

4.  - When the user clicks the 'Sign Up' button
    - The user is redirected to 'Sign up' page


#### 1. 2. Sign Up

**Actor**

- Unregistered users who want to use *Cago*

**Scenario**

- When the user accesses the 'Sign up' page, 'Sign up' box appears.
- 'Sign up' box includes an email field, password field, confirm password field and 'Sign Up' button.
- When the user fills in all the fields in the box correctly and clicks the 'Sign Up' button, the user is signed up and will be immediately signed in. Then the user is redirected to 'Main' page
- The valid form of email, and password is as follows:
    - email: Refer to [RFC 5322](https://datatracker.ietf.org/doc/html/rfc5322)
    - password: A string of 10 to 20 characters including uppercase and lowercase letters, numbers, and special characters.

**Acceptance Tests**

1.  - Given the user has filled out the fields with valid email, password, and confirm password field
    - When the user clicks the 'Sign Up' button
    - Then the user is signed up and redirected to 'Main' page

2.  - Given the user has filled out the fields with an invalid email
    - Then the user should see 'Invalid email' near the email field

3.  - Given the user has filled out the fields with an invalid password
    - Then the user should see 'Password should be 10 to 20 characters including uppercase and lowercase letters, numbers, and special characters' near the password field

4.  - Given the user has filled out the fields with valid email and password
    - But, the confirm password field does not match the password field
    - Then the user should see 'Password doesn't match' near the confirm password field

5.  - Given the user has filled out the fields with valid email and password
    - When the email already exists in the database.
    - When the user clicks the 'Sign Up' button
    - The user should see the following alert message: 'Email already exists'
    - Then the user should remain on 'Sign up' page

#### 1. 3. Suggested Cafe on a map and the Suggestion Criteria Wheel

**Actor**

- Users who want to see the suggested cafe based on their location

**Scenario**

- When the user accesses 'Main' page, the user's surroundings map and the icons of nearby cafes appear.
- If the user wants to change the criterion of suggestion, turn the 'suggestion criteria wheel'.
- Suggest criteria are based on the congestion level which is automatically measured or the reviews' type of each cafe. Reviews' types would be defined as 'Good tastes', 'Good service', 'Good mood', 'Crowdedness', etc. chosen by customers who actually have visited the cafe.
 

**Acceptance Tests**

1.  - Given a signed in user is on the 'Main' page
    - The user should see a map which shows one's surroundings and the icons of nearby cafes
    - Cafe icons are highlighted if suggested by the criterion chosen by 'suggestion criteria wheel'.

2.  - When the user clicks the folded 'suggestion criteria wheel' button
    - The wheel should be unfolded and the user should see some criteria which can be chosen by the user
    - When the user turns the unfolded wheel
    - The highlighted icons change according to the changed criterion


#### 1. 4. Cafe Detail View

**Actor**

- Users who want to see the cafe information

**Scenario**

- When the user clicks the cafe icon, a brief summary of cafe pops up. This brief information should include the name of cafe, address, phone number, and the congestion level, etc.
- If the user wants to know more detailed information, click the 'more' button to be redirected to the 'Cafe home' page.

**Acceptance Tests**

1.  - When the user clicks the cafe icon
    - The brief detail should pop up, and the user should see a summary about the cafe and 'more' button.
    - When the user clicks the 'more' button
    - The user is redirected to corresponding 'Cafe home' page

2.  - When the user clicks the cafe icon
    - The brief detail should pop up, and the user should see a summary about the cafe and 'more' button.
    - When the user clicks the outside of pop-up window (maybe the map)
    - The pop-up window is closed, and the user should see the map.


#### 1. 5. Cafe Information Tab

**Actor**

- Users who want to check the cafe information in detail

**Scenario**

-  When the user accesses the 'Cafe home' page, following tabs would appear: 'Cafe information', 'Cafe review', 'Cafe menu', and 'Cafe board'. For default, 'Cafe menu' is shown.
- In the 'Cafe information' tab, users can get information about the cafe, such as cafe introduction, business information, crowdedness, and statistics.
- 'Statistics' box shows the number of entire orders, the number of entire reviews, and the number of likes.

**Acceptance Tests**

1.  - Given the user is on 'Cafe information' tab
    - The user should see the cafe introduction, business information, crowdedness, and statistics

#### 1. 6. Cafe Review Tab

**Actor**

- Users who want to read or write reviews

**Scenario**

- When the user accesses the 'Cafe review' tab, "I like this point: " box, average ratings and a list of reviews appear.
- Users can write reviews by clicking 'Write a Review' button.
- The users should certify by taking a picture of the receipt.
- Users can select a certain preference in “I like this point: “ such as 'Good tastes', 'Good service', 'Good mood', etc. These preferences will constitute the cafe suggestion. 

**Acceptance Tests**

1.  - Given the user is on 'Cafe review' tab
    - The user should see the ranking table of “I like this point: “, average ratings of the cafe, reviews, and 'Write a Review' button

    2.
    - When the user clicks 'Write a Review' button
    - A certification window pops up, and the user should upload a picture of receipt
    - After certification, the user can write a new review
    - If the user clicks the confirm button, the user should see the new review.
    - If the user clicks the cancel button, review is not added
    - If the user clicks the cancel button after entering some contents, the user should be asked to confirm the discard of contents
    - If the user does not confirm, the user should be able to resume writing the review


#### 1. 7. Cafe Menu Tab

**Actor**

- Users who want to see menus of the cafe

**Scenario**

- There are categorized menu which are set by the cafe manager using *Cago Admin*.

**Acceptance Tests**

1.  - Given the user is on 'Cafe menu' tab
    - The user should see categorized menus which are set by the cafe owner using *Cago Admin*


#### 1. 8. Cafe Board Tab

**Actor**

- Users who want to see the announcements and leave comments of each post

**Scenario**
    
- There are announcements written by the cafe manager using the *Cago Admin* and 'comments' button.
- When the user clicks the 'comments' button, the user can see the comments left by other *Cago* users and can leave a comment.

**Acceptance Tests**

1.  - Given the user is on 'Cafe board' tab
    - The user should see the announcements written by the cafe manager and 'comment' buttons.

2.  - When the user clicks the 'comments' button of an announcement
    - The user should see comments of the announcement

3.  - After filling up the comment content textarea
    - When the user clicks the 'Confirm' button
    - The user should see the new comment

4.  - If the comment content textarea is empty, the 'Confirm' button should be disabled


### 2. *Cago Admin*

#### 2. 1. Sign In

**Actor**

- Registered users who want to use *Cago Admin*

**Scenario**

- When the user accesses *Cago Admin*, 'Sign in' page shows up. 'Sign In' box, and 'Sign Up' button appear.
- 'Sign In' box includes an email field, password field, and 'Sign In' button.
- When the user types in all the fields in the box correctly and clicks the 'Sign In' button, the user can sign in. After signing in, the user is redirected to the 'Cafe home' page.
- The valid form of email, and password is as follows:
    - email: Refer to [RFC 5322](https://datatracker.ietf.org/doc/html/rfc5322)
    - password: A string of 10 to 20 characters including uppercase and lowercase letters, numbers, and special characters.
    - If a user wants to sign up for *Cago Admin*, user can click the 'Sign Up' button

**Acceptance Tests**

1.  - Given the user has filled out the fields with valid email and password
    - Given the given credentials matches the user database
    - When the user clicks the 'Sign In' button
    - The user is redirected to 'Cafe home' page

2.  - Given the user has filled out the fields with valid email and password
    - Given the given credentials does not match the user database
    - When the user clicks the 'Sign In' button
    - The user should see the following alert message 'Incorrect email or password'
    - Then the user should remain in 'Sign in' page
    
3.  - Given the user has filled out the fields with an invalid email
    - Then the user shouldn't be able to click "Sign In" button

4.  - When the user clicks the 'Sign Up' button
    - The user is redirected to 'Sign up' page
    

#### 2. 2. Sign Up

**Actor**

- Unregistered users who want to use the *Cago Admin*

**Scenario**

- When the user accesses the 'Sign up' page, 'Sign up' box appears.
- 'Sign up' box includes email field, password field, confirm password field, business registration number(사업자등록번호) field, name of cafe(상호명) field, name of representative(대표자 성명) field, resident/corporation registration number(주민/법인 등록번호) field, date of business commencement(개업연월일) field, business adress(사업장 소재지) field and 'Sign Up' button.
- When the user types in all the fields in the box correctly and clicks the 'Sign Up' button, the user can sign up and immediately sign in. After signing up, the user is redirected to 'Cafe home' page
- The valid form of email, and password is as follows:
    - email: Refer to [RFC 5322](https://datatracker.ietf.org/doc/html/rfc5322)
    - password: A string of 10 to 20 characters including uppercase and lowercase letters, numbers and special characters.
    - business registration number: 3 numbers - 2 numbers - 5 numbers
    - name of cafe: A string of 1 to 20 characters including uppercase and lowercase alphabets or Korean letters, numbers, '~', '!', '@', '#', '$', '%', '^', '&', '[', ']', '(', ')', '/', '+', '-', '=' and '*'.
    -name of representative: A string of 2 to 4 Korean letters or 2 to 10 uppercase and lowercase alphabets including blank space(\s)
    - resident/corporation registration number: 6 numbers - 7 numbers
    - date of business commencement: 8 digit numbers form of yyyy-mm-dd
    - business adress: input as string type
        
**Acceptance Tests**

1.  - Given the user has filled out all fields properly
    - When the user clicks the 'Sign Up' button
    - The user should see the following alert message: 'Successfully create the account'
    - Then the user is signed up and redirected to 'Cafe home' page

2.  - Given the user has filled out any fields imporperly
    - When the user clicks the 'Sign Up' button
    - The user should see the following alert message: 'You can't sign up. There are invalid filed'
    - Then the user should remain in 'Sign up' page

3.  - Given the user has filled out all fields properly
    - But, the password field and the confirm password field do not match.
    - When the user clicks the 'Sign Up' button
    - The user should see the following alert message: 'You can't sign up. Passwords do not match.'
    - Then the user should remain in 'Sign up' page
    
4.  - Given the user has filled out all fields properly
    - When the (email, business registration number) already exists in the database.
    - When the user clicks the 'Sign Up' button
    - The user should see the following alert message: 'Email already exists!'
    - Then the user should remain in 'Sign up' page


#### 2. 3. Cafe Open/Closed Toggle Switch

**Actor**

- Users who want to close the cafe temporarily or resume business

**Scenario**

- Default value is 'off', which means the cafe is open.
- If the user wants to close the cafe temporarily, toggle the switch to 'on'.
- If the user wants to re-open the cafe, just toggle the switch to 'off'.

**Acceptance Tests**

1.  - When the user toggle the switch to 'on'
    - The cafe is closed and the user should see the 'closed' mark

2.  - When the user toggle the switch to 'off'
    - The cafe is open and the user should not see the 'closed' mark


#### 2. 4. Cafe Management Dashboard

**Actor**

- Users who want to manage the cafe information, reviews, board, and menus

**Scenario**

- There are 4 links in dashboard: cafe information, reviews, board, menu.
- When the user clicks each link, the user is redirected to the corresponding page.

**Acceptance Tests**

1.  - When the user click the 'cafe information' button
    - The user is redirected to 'Cafe information' page

2.  - When the user click the 'cafe reviews' button
    - The user is redirected to 'Cafe reviews' page

3.  - When the user click the 'cafe board' button
    - The user is redirected to 'Cafe board' page

4.  - When the user click the 'cafe menu' button
    - The user is redirected to 'Cafe menu' page


#### 2. 5. Show the Preview of Cafe Information

**Actor**

- Users who want to check the preview of cafe information
    
**Scenario**

- When the user accesses the 'Cafe information' page, 'Cafe introduction' box, 'Business information' box, and 'Cafe statistics' box appear.
- If the user wants to write or edit the cafe introduction or business information, click the 'edit' button.
- 'Cafe statistics' box shows the number of entire orders, the number of entire reviews, and the number of likes. These are not modified by the users.


#### 2. 6. Edit Cafe Introduction

**Actor**

- Users who want to write or edit the cafe introduction

**Scenario**

- When the user clicks the 'edit' button of the 'Cafe introduction' box, the textarea pops and the user can write or edit the introduction.
- After writing the introduction, click the 'confirm' button to save the change or 'cancel' button to cancel the change.
     
**Acceptance Tests**

1.  - When the user clicks the button to modify the cafe introduction
    - And the user writes a new introduction
    - If the user clicks confirm button, then the user should see the new introduction
    - If the user clicks cancel button, then the user should see the previous introduction
    - If the user clicks cancel button after modifying the introduction, then the user should be asked to confirm the discard of changes before the user see the previous introduction
        - If the user does not confirm, the user should be able to resume modifying the introduction


#### 2. 7. Edit business information

**Actor**

- Users who want to edit the business information

**Scenario**

- There are some parts showing the name of the cafe, business hours, day-off, phone number, business address, name of representative, business registration number.
- Users can edit business hours, day-off and phone number by clicking the edit button of each part.

**Acceptance Tests**

1.  - When the user clicks the button to modify the business hours
    - And the user set the new business hours
    - If the user clicks confirm button, then the user should see the new business hours
    - If the user clicks cancel button, then the user should see the previous business hours
    - If the user clicks cancel button after modifying the business hours, then the user should be asked to confirm the discard of changes before the user see the previous business hours
        - If the user does not confirm, the user should be able to resume modifying the business hours

2.  - When the user clicks the button to modify the day-off
    - And the user set the new day-off
    - If the user clicks confirm button, then the user should see the new day-off
    - If the user clicks cancel button, then the user should see the previous day-off
    - If the user clicks cancel button after modifying the day-off, then the user should be asked to confirm the discard of changes before the user see the previous day-off
        - If the user does not confirm, the user should be able to resume modifying the day-off

3.  - When the user clicks the button to modify the phone number
    - And the user set the new phone number
    - If the user clicks confirm button, then the user should see the new phone number
    - If the user clicks cancel button, then the user should see the previous phone number
    - If the user clicks cancel button after modifying the phone number, then the user should be asked to confirm the discard of changes before the user see the previous phone number
        - If the user does not confirm, the user should be able to resume modifying the phone number


#### 2. 8. Show the Entire Reviews 

**Actor**

- Users who want to check the reviews

**Scenario**

- When the user accesses the 'Cafe review' page, 'I like this point:' box, average ratings and review list box appear.

#### 2. 9. Show Cafe Board Page and Edit Cafe Announcements

**Actor**

- Users who want to check the announcements or write/edit the cafe announcement.

**Scenario**

- When the user accesses the 'Cafe notice board' page, 'Cafe announcement' box appears.
- Similar to **2. 6**, users can write or edit the cafe announcement by clicking the 'post' button and 'edit' button respectively.
- When the user clicks each button, the textarea pops up and the user can write or edit the announcement. User can input some pictures for more information.
- After writing the announcement, click the 'confirm' button to save the change or 'cancel' button to cancel the change.

**Acceptance Tests**

1.  - When the user clicks the button to post or modify the cafe announcements
    - And the user writes a new announcement
    - If the user clicks confirm button, then the user should see the new announcement
    - If the user clicks cancel button, then the user should see the previous announcement
    - If the user clicks cancel button after modifying the announcement, then the user should be asked to confirm the discard of changes before the user see the previous announcement
        - If the user does not confirm, the user should be able to resume modifying the announcement


#### 2. 10. Leave a Comment to Announcements

**Actor**

- Users who want to leave comments of each post

**Scenario**
    
- There are 'comment' button on each announcement.
- When the user clicks the 'comment' button, the user can see the comment left by other *Cago* users and can leave comments as he or she wishes.

**Acceptance Tests**

1.  - When the user clicks the 'write review' button of an announcement
    - The user should see comments of the announcement

2.  - After the filling up the comment content textarea
    - When the user clicks the 'add a comment' button
    - The user should see the new comment

3.  - If the comment content textarea is empty, the 'add a comment' button should be disabled


#### 2. 11. Display Entire Menu & Sold-out Toggle Switch

**Actor**

- Users who want to check the menu or make some menu sold out

**Scenario**

- When the user accesses the 'Cafe menu' page, 'Cafe menu' box appears.
- If some menu are out of stock, user can toggle the switch to block the reservation.

**Acceptance Tests**

1.  - When the user toggle the switch to 'on'
    - The user should see the 'sold out' mark on the menu

2.  - When the user toggle the switch to 'off'
    - The user should not see the 'sold out' mark on the menu


#### 2. 12. Add a Menu

**Actor**

- Users who want to add a menu.

**Scenario**

- When the user clicks the 'add' button of the cafe menu box, a pop-up page is shown.
- Users can input the name of the menu and picture of the menu, and select the category.

**Acceptance Tests**

1.  - When the user clicks the button to add a menu
    - And the user sets a menu information
    - If the user clicks confirm button, then the user should see the new menu
    - If the user clicks cancel button, then the user should see the previous menu
    - If the user clicks cancel button after modifying the menu, then the user should be asked to confirm the discard of changes before the user see the previous menu
        - If the user does not confirm, the user should be able to resume modifying the menu

### Sprint Plan

| **Sprint** | **Feature** |
| --- | --- |
| Sprint 2 | [1.1. Sign In](#1-1-sign-in) <br> [1.2. Sign Up](#1-2-sign-up) <br> [1.3. Suggested Cafe on a map and the Suggestion Criteria Wheel](#1-3-suggested-cafe-on-a-map-and-the-suggestion-criteria-wheel) <br> [2.1. Sign In (*Cago Admin*)](#2-1-sign-in)<br> [2.2. Sign Up (*Cago Admin*)](#2-2-sign-up) <br> [2.3. Cafe Open/Closed Toggle Switch](#2-3-cafe-openclosed-toggle-switch) |
| Sprint 3 | [1.4. Cafe Detail View](#1-4-cafe-detail-view) <br> [1.5. Cafe Information Tab](#1-5-cafe-information-tab) <br> [2.4. Cafe Management Dashboard](#2-4-cafe-management-dashboard) <br> [2.5. Show the Preview of Cafe Information](#2-5-show-the-preview-of-cafe-information) <br> [2.6. Edit Cafe Introduction](#2-6-edit-cafe-introduction) <br> [2.7. Edit Business Information](#2-7-edit-business-information) | 
| Sprint 4 | [1.6. Cafe Review Tab](#1-6-cafe-review-tab) <br> [1.7. Cafe Menu Tab](#1-7-cafe-menu-tab) <br> [2.8. Show the Entire Reviews](#2-8-show-the-entire-reviews) <br> [2.11. Display Entire Menu & Sold-out Toggle Switch](#2-11-display-entire-menu--sold-out-toggle-switch) <br> [2.12. Add a Menu](#2-12-add-a-menu)| 
| Sprint 5 | [1.8. Cafe Board Tab](#1-8-cafe-board-tab) <br> [2.9. Show Cafe Board Page and Edit Cafe Announcements](#2-9-show-cafe-board-page-and-edit-cafe-announcements) <br> [2.10. Leave a Comment to Announcements](#2-10-Leave-a-Comment-to-Announcements)|

## User Interface Requirements

### *Cago*

<img width="4698" alt="rs-ui-cago" src="https://user-images.githubusercontent.com/50629718/195967243-572cd231-bf8c-4dad-b4b8-098254523104.png">

### *Cago Admin*

<img width="3762" alt="rs-ui-cago-admin" src="https://user-images.githubusercontent.com/50629718/195967534-3988d5f8-7b0d-4a22-af2e-3de74aaa0d3a.png">