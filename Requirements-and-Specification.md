# *Cago*

## Requirements and Specification Document

### Document Revision History

| **Version** | **MM-DD-YYYY** | **Comment** |
| --- | --- | --- |
| 1.0 | 10-14-2022 | initial version |
| 1.1 | 10-29-2022 | modify&add some spec <br> modify sprint plan |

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

- When the user accesses the 'Sign ip' page, 'Sign In' box, and 'Sign Up' button appear.
- 'Sign In' box includes an email field, password field, and 'Sign In' button.
- When the user types in all the fields in the box correctly and clicks the 'Sign In' button, the user can sign in. 
- After sigining in, if the user doesn't have a customer profile, the user is redirected to the 'Create profile' page.
- Otherwise, the user is redirected to the 'Cafes' page.
- When the user click 'Sign Up' button, the user is redirected to 'Sign up' page.
- The valid form of email, and password is as follows:
    - email: Refer to [RFC 5322](https://datatracker.ietf.org/doc/html/rfc5322)
    - password: A string of 10 to 20 characters including uppercase and lowercase letters, numbers, special characters.

**Acceptance Tests**

1.  - Given the user has filled out the fields with valid email and password
    - Given the given credentials matches the user database
    - Given the given credentials matches the customer profile database
    - When the user clicks the 'Sign In' button
    - The user is redirected to the 'Cafes' page

2.  - Given the user has filled out the fields with valid email and password
    - Given the given credentials matches the user database
    - Given the given credentials do not match the customer profile database
    - When the user clicks the 'Sign In' button
    - The user is redirected to the 'Create profile' page

3.  - Given the user has filled out the fields with valid email and password
    - Given the given credentials do not match the user database
    - When the user clicks the 'Sign In' button
    - The user should see the following alert message 'Incorrect email or password'
    - Then the user should remain on 'Sign in' page

4.  - Given the user has filled out the fields with an invalid email
    - Then the user shouldn't be able to click 'Sign In' button

5.  - When the user clicks the 'Sign Up' button
    - The user is redirected to 'Sign up' page

#### 1. 2. Sign Up

**Actor**

- Unregistered users who want to use *Cago*

**Scenario**

- When the user accesses the 'Sign up' page, 'Sign up' box appears.
- 'Sign up' box includes an email field and 'Continue' button.
- When the user fills in email field with existing email and click the 'Continue' button, the user redirected to 'Sign in' page.
- When the user fills in email field correctly but with not existing email and click the 'Continue' button, 'Sign up' box changes.
- The changed 'Sign up' box includes an password field, confirm password field and 'Sign Up' button.
- When the user fills in all fields correctly and click the 'Sign Up' button, the user is signed up and will be immediately signed in. Then the user redirected to 'Create profile' page.
- The valid form of email, and password is as follows:
    - email: Refer to [RFC 5322](https://datatracker.ietf.org/doc/html/rfc5322)
    - password: A string of 10 to 20 characters including uppercase and lowercase letters, numbers, and special characters.

**Acceptance Tests**

1.  - Given the user has filled out email field with valid email which exists in user database.
    - When the user clicks the 'Continue' button
    - Then the user is redirected to 'Sign in' page

2.  - Given the user has filled out email field with valid email which don't exist in user database.
    - When the user clicks the 'Continue' button
    - Then 'Sign up' page changes.

3.  - Given the user has filled out email field with invalid email
    - When the user clicks the 'Continue' button
    - Then the user should see 'Invalid email' near the email field

4.  - After the 'Sign up' page changes
    - Given the user has filled out the fields with valid password and confirm password field
    - When the user clicks the 'Sign Up' button
    - Then the user is signed up and immediately signed in redirected to 'Create profile' page.

5.  - After the 'Sign up' page changes
    - Given the user has filled out the fields with invalid password
    - When the user clicks the 'Sign Up' button
    - Then the user should see 'Password should be 10 to 20 characters including uppercase and lowercase letters, numbers, and special characters' near the password field

6.  - After the 'Sign up' page changes
    - Given the user has filled out the fields with valid password and diffrent password on confirm password field
    - When the user clicks the 'Sign Up' button
    - Then the user should see 'Password is not same each other' near the confirm password field

#### 1. 3. Create Profile

**Actor**

- Users who sign up or sign in first on *Cago*

**Scenario**

- When the user accesses the 'Create profile' page, 'Create profile' box appears.
- 'Create profile' box includes display name field and 'Upload Profile Image' button, 'Create' button.
- Before the user uploads profile image, 'Upload Profile Image' button shows basic image.
- When the user click 'Upload Profile Image' button, the user can choose images to upload.
- After the user upload image, 'Upload Profile Image' button shows uploaded image.
- When the user fills in display name field correctly and click 'Create' button, the user is redirected to 'Cafes' page.

**Acceptance Tests**

1.  - Given name which doesn't exist in 'Customer profile' database and click 'Create' button.
    - The user is redirected to 'Cafes' page.

2.  - Given name which exists in 'Customer profile' database and click 'Create' button.
    - The user should see 'already existing name' near the display name field.
    - The user stay in 'Create profile' page.

#### 1. 4. Suggested Cafe on a map and the Suggestion Criteria List

**Actor**

- Users who want to see the suggested cafe based on their location

**Scenario**

- When the user accesses 'Main' page, the user's surroundings map and the icons of nearby cafes appear.
- If the user wants to change the criterion of suggestion, click another option the 'suggestion criteria list'.
- Suggest criteria are based on the congestion level which is automatically measured or the reviews' type of each cafe. Reviews' types would be defined as 'Good tastes', 'Good service', 'Good mood', 'Crowdedness', etc. chosen by customers who actually have visited the cafe.
 

**Acceptance Tests**

1.  - Given a signed in user is on the 'Main' page
    - The user should see a map which shows one's surroundings and the icons of nearby cafes
    - Cafe icons are highlighted if suggested by the criterion chosen by 'suggestion criteria list'.

2.  - When the user clicks any button in 'suggestion criteria list'
    - The highlighted icons change according to the changed criterion


#### 1. 5. Cafe Detail View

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


#### 1. 6. Cafe Information Tab

**Actor**

- Users who want to check the cafe information in detail

**Scenario**

-  When the user accesses the 'Cafe home' page, following tabs would appear: 'Cafe information', 'Cafe review', 'Cafe menu', and 'Cafe board'. For default, 'Cafe menu' is shown.
- In the 'Cafe information' tab, users can get information about the cafe, such as cafe introduction, business information, crowdedness, and statistics.
- 'Statistics' box shows the number of entire orders, the number of entire reviews, and the number of likes.

**Acceptance Tests**

1.  - Given the user is on 'Cafe information' tab
    - The user should see the cafe introduction, business information, crowdedness, and statistics

#### 1. 7. Cafe Review Tab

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


#### 1. 8. Cafe Menu Tab

**Actor**

- Users who want to see menus of the cafe

**Scenario**

- There are categorized menu which are set by the cafe manager using *Cago Admin*.

**Acceptance Tests**

1.  - Given the user is on 'Cafe menu' tab
    - The user should see categorized menus which are set by the cafe owner using *Cago Admin*


#### 1. 9. Cafe Board Tab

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

- When the user click 'Continue' button on 'Sign up' page with existed email, 'Sign in' page shows up.
- 'Sign in' page shows up, 'email' field, 'password' field, 'Sign In' button.
- When the user types in all the fields in the box correctly and clicks the 'Sign In' button, the user can sign in. After sigining in, the user is redirected to the 'Dashboard' page.
- The valid form of email, and password is as follows:
    - email: Refer to [RFC 5322](https://datatracker.ietf.org/doc/html/rfc5322)
    - password: A string of 10 to 20 characters including uppercase and lowercase letters, numbers, special characters.

**Acceptance Tests**

1.  - Given the user has filled out the fields with valid email and password
    - Given the given credentials matches the user database
    - When the user clicks the 'Sign In' button
    - The user is redirected to the 'Dashboard' page

2.  - Given the user has filled out the fields with valid email and password
    - Given the given credentials do not match the user database
    - When the user clicks the 'Sign In' button
    - The user should see the following alert message 'Incorrect email or password'
    - Then the user should remain on 'Sign in' page

3.  - Given the user has filled out the fields with an invalid email
    - Then the user shouldn't be able to click 'Sign In' button


#### 2. 2. Sign Up

**Actor**

- Unregistered users who want to use *Cago Admin*

**Scenario**

- When the user accesses *Cago Admin*, 'Sign up' page shows up.
- When the user accesses the 'Sign up' page, 'Sign up' box appears.
- 'Sign up' box includes an email field and 'Continue' button.
- When the user fills in email field with existing email and click the 'Continue' button, the user redirected to 'Sign in' page.
- When the user fills in email field correctly but with not existing email and click the 'Continue' button, 'Sign up' page changes.
- The changed 'Sign up' box includes an password field, confirm password field and 'Sign Up' button.
- When the user fills in all fields correctly and click the 'Sign Up' button, the user is signed up and will be immediately signed in. Then the user redirected to 'Dashboard' page.
- The valid form of email, and password is as follows:
    - email: Refer to [RFC 5322](https://datatracker.ietf.org/doc/html/rfc5322)
    - password: A string of 10 to 20 characters including uppercase and lowercase letters, numbers, and special characters.

**Acceptance Tests**

1.  - Given the user has filled out email field with valid email which exists in user database.
    - When the user clicks the 'Continue' button
    - Then the user is redirected to 'Sign in' page

2.  - Given the user has filled out email field with valid email which don't exist in user database.
    - When the user clicks the 'Continue' button
    - Then 'Sign up' page changes.

3.  - Given the user has filled out email field with invalid email
    - When the user clicks the 'Continue' button
    - Then the user should see 'Invalid email' near the email field

4.  - After the 'Sign up' page changes
    - Given the user has filled out the fields with valid password and confirm password field
    - When the user clicks the 'Sign Up' button
    - Then the user is signed up and immediately signed in, redirected to 'Dashboard' page.

5.  - After the 'Sign up' page changes
    - Given the user has filled out the fields with invalid password
    - When the user clicks the 'Sign Up' button
    - Then the user should see 'Password should be 10 to 20 characters including uppercase and lowercase letters, numbers, and special characters' near the password field

6.  - After the 'Sign up' page changes
    - Given the user has filled out the fields with valid password and diffrent password on confirm password field
    - When the user clicks the 'Sign Up' button
    - Then the user should see 'Password is not same each other' near the confirm password field

#### 2. 3. Add Business Information 

**Actor**

- Users who wants to add business information

**Scenario**

- 'Business information' box include business name field, representative's name field, business adress field, business phone number field and 'Submit' button.
- The valid form of business name, representative's name, business address and business phone number:
    - business name: A string of 1 to 20 characters including uppercase and lowercase alphabets or Korean letters, numbers, '~', '!', '@', '#', '$', '%', '^', '&', '[', ']', '(', ')', '/', '+', '-', '=' and '*'.
    - representative's name: A string of 2 to 4 Korean letters or 2 to 10 uppercase and lowercase alphabets including blank space(\s)
    - business adress: input as string type
    - business phone number: (2\~3numbers)-(3\~4numbers)-(4numbers)
        
**Acceptance Tests**

1.  - Given the user has filled out all fields properly
    - When the user clicks the 'Submit' button
    - The user should be redireted to 'Dashboard' page

2.  - Given the user has filled out any fields imporperly
    - When the user clicks the 'Submit' button
    - The user should see the following alert message: 'You can't add this business. Some information looks wrong.'
    - Then the user should remain in 'Add Business Information' page

#### 2. 4. Cafe Open/Closed Toggle Switch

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


#### 2. 5. Cafe Management Dashboard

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


#### 2. 6. Show the Preview of Cafe Information

**Actor**

- Users who want to check the preview of cafe information
    
**Scenario**

- When the user accesses the 'Cafe information' page, 'Cafe introduction' box, 'Business information' box, and 'Cafe statistics' box appear.
- If the user wants to write or edit the cafe introduction or business information, click the 'edit' button.
- 'Cafe statistics' box shows the number of entire orders, the number of entire reviews, and the number of likes. These are not modified by the users.


#### 2. 7. Edit Cafe Introduction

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


#### 2. 8. Edit business information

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


#### 2. 9. Show the Entire Reviews 

**Actor**

- Users who want to check the reviews

**Scenario**

- When the user accesses the 'Cafe review' page, 'I like this point:' box, average ratings and review list box appear.

#### 2. 10. Show Cafe Board Page and Edit Cafe Announcements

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


#### 2. 11. Leave a Comment to Announcements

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


#### 2. 12. Display Entire Menu & Sold-out Toggle Switch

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


#### 2. 13. Add a Menu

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
| Sprint 2 | Create Project App, Deployment, Initial Setting |
| Sprint 3 | [1.1. Sign In](#1-1-sign-in)<br>[1.2. Sign Up](#1-2-sign-up)<br>[1.3. Create Profile](#1-3-cafe-profile)<br>[1.6. Cafe Information Tab](#1-6-cafe-information-tab)<br>[2.1. Sign In (*Cago Admin*)](#2-1-sign-in)<br>[2.2. Sign Up (*Cago Admin*)](#2-2-sign-up)<br>[2.3. Add Business Information](#2-3-add-business-information)<br>[2.4. Cafe Open/Closed Toggle Switch](#2-4-cafe-openclosed-toggle-switch) <br>[2.5. Cafe Management Dashboard](#2-5-cafe-management-dashboard)<br>[2.6. Show the Preview of Cafe Information](#2-6-show-the-preview-of-cafe-information)<br>[2.7. Edit Cafe Introduction](#2-7-edit-cafe-introduction)<br>[2.8. Edit Business Information](#2-8-edit-business-information) | 
| Sprint 4 | [1.4. Suggested Cafe on a map and the Suggestion Criteria List](#1-4-suggested-cafe-on-a-map-and-the-suggestion-criteria-list)<br> [1.5. Cafe Detail View](#1-5-cafe-detail-view)<br>[1.7. Cafe Review Tab](#1-7-cafe-review-tab)<br>[1.8. Cafe Menu Tab](#1-8-cafe-menu-tab)<br>[2.9. Show the Entire Reviews](#2-9-show-the-entire-reviews)<br>[2.12. Display Entire Menu & Sold-out Toggle Switch](#2-12-display-entire-menu--sold-out-toggle-switch)<br>[2.13. Add a Menu](#2-13-add-a-menu)| 
| Sprint 5 | [1.9. Cafe Board Tab](#1-9-cafe-board-tab)<br>[2.10. Show Cafe Board Page and Edit Cafe Announcements](#2-10-show-cafe-board-page-and-edit-cafe-announcements)<br>[2.11. Leave a Comment to Announcements](#2-11-Leave-a-Comment-to-Announcements)|

## User Interface Requirements

### *Cago*

<img width="4695" alt="rs-ui-cago" src="https://user-images.githubusercontent.com/99789966/198812314-a3d8d1fa-7007-482c-8d5f-6272de94e0f8.png">


### *Cago Admin*

<img width="3751" alt="rs-ui-cago-admin" src="https://user-images.githubusercontent.com/99789966/198812176-59e021e7-ee8f-4e84-bb50-e3251e5da596.png">