# *Cago*

## Requirements and Specification Document

### Document Revision History

| **Version** | **MM-DD-YYYY** | **Comment**                                  |
| ----------- | -------------- | -------------------------------------------- |
| 1.0         | 10-14-2022     | initial version                              |
| 1.1         | 10-29-2022     | modify&add some spec <br> modify sprint plan |
| 1.2         | 11-12-2022     | modify sprint plan & edit features           |
| 1.3         | 11-26-2022     | edit features (cafes page)                   |

## Changelog

### Sprint 4
- Added the 'renew' button and its explanation to the 'Cafes' page.

### Sprint 3
- Deleted sign up and sign in features for *Cago Admin* and integrated them into *Cago* sign up and sign in feature. Redirection from query parameter will handle between two.
- Deleted ManagerProfile model for *Cago Admin*, therefore only customer profile exists.
- Updated functional implementation plan.
- Updated 'Register Cafe' page's requiring information and changed accessing process.
- Added dditing/updating/deleting function on 'Menu', 'Comment' and 'Article'.
- Enabled managing of cafe image.
- Updated User Interface Requirements with changes reflected above.
- Fixed few typos and expressions. 

### Team Information

| **Name**       | **Student ID** | **Github username** |
| -------------- | -------------- | ------------------- |
| Choi Joonwoo   | 2020-17316     | askrid              |
| Jeon Hyeongmin | 2020-12228     | jhm1313             |
| Oh Jinho       | 2017-18444     | ozeeeno             |
| Park Jihyeong  | 2017-11393     | ImPJH               |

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

### 1. User Authorization

#### 1. 1. Sign Up

**Actor**

- Unregistered users who want to use *Cago* or *Cago Admin*

**Scenario**

- When the user accesses the 'Sign up' page, 'Sign up' box appears.
- 'Sign up' box includes an email field and 'Continue' button.
- When the user fills in email field with existing email and click the 'Continue' button, the user cannot continue signing up.
- When the user fills in email field correctly but with not existing email and click the 'Continue' button, 'Sign up' box changes.
- The changed 'Sign up' box includes an password field, confirm password field and 'Sign Up' button.
- When the user fills in all fields correctly and click the 'Sign Up' button, the user is signed up and will be immediately signed in. A user who desires to use *Cago* service is redirected to 'Create profile' page and the one who desires for *Cago Admin* is redirected to 'Admin dashboard' page.
- The valid form of email, and password is as follows:
    - email: Refer to [RFC 5322](https://datatracker.ietf.org/doc/html/rfc5322)
    - password: A string of 10 to 20 characters including uppercase and lowercase letters, numbers, and special characters.

**Acceptance Tests**

1.  - Given the user has filled out email field with valid email which exists in user database.
    - When the user clicks the 'Continue' button.
    - Then the user should see the following alert message: 'This email already exists'.

2.  - Given the user has filled out email field with valid email which don't exist in user database.
    - When the user clicks the 'Continue' button.
    - Then 'Sign up' page changes.

3.  - Given the user has filled out email field with invalid email.
    - When the user clicks the 'Continue' button.
    - Then the user should see 'Invalid email' near the email field.

4.  - After the 'Sign up' page changes.
    - Given the user who desires to use *Cago* service has filled out the fields with valid password and confirm password field.
    - When the user clicks the 'Sign Up' button.
    - Then the user is signed up and immediately signed in redirected to 'Create profile' page.

5.  - After the 'Sign up' page changes.
    - Given the user who desires to use *Cago Admin* service has filled out the fields with valid password and confirm password field.
    - When the user clicks the 'Sign Up' button.
    - Then the user is signed up and immediately signed in redirected to 'Admin dashboard' page.

6.  - After the 'Sign up' page changes.
    - Given the user has filled out the fields with invalid password.
    - When the user clicks the 'Sign Up' button.
    - Then the user should see 'Password should be 10 to 20 characters including uppercase and lowercase letters, numbers, and special characters' near the password field.

7.  - After the 'Sign up' page changes.
    - Given the user has filled out the fields with valid password and different password on confirm password field.
    - When the user clicks the 'Sign Up' button.
    - Then the user should see 'Password is not same each other' near the confirm password field.

#### 1. 2. Sign In

**Actor**

- Registered user who wants to use *Cago* or *Cago Admin*

**Scenario**

- When the user accesses the 'Sign in' page, 'Sign in' box, and 'Sign Up' button appear.
- 'Sign In' box includes an email field, password field, and 'Sign In' button.
- When the user types in all the fields in the box correctly and clicks the 'Sign In' button, the user can sign in. 
- After signing in, if the *Cago* user doesn't have a profile, the user is redirected to the 'Create profile' page.
- Otherwise, the *Cago* user is redirected to the 'Cafes' page and *Cago Admin* user is redirected to 'Admin dashboard' page. 
- When the user click 'Sign Up' button, the user is redirected to 'Sign up' page.
- The valid form of email, and password is as follows:
    - email: Refer to [RFC 5322](https://datatracker.ietf.org/doc/html/rfc5322)
    - password: A string of 10 to 20 characters including uppercase and lowercase letters, numbers, special characters.

**Acceptance Tests**

1.  - Given the user has filled out the fields with valid email and password.
    - Given the given credentials matches the user database.
    - Given the given credentials matches the profile database.
    - When the user clicks the 'Sign In' button.
    - The user is redirected to the 'Cafes' page.

2.  - Given the *Cago* user has filled out the fields with valid email and password .
    - Given the given credentials matches the user database.
    - Given the given credentials do not match the profile database.
    - When the user clicks the 'Sign In' button.
    - The user is redirected to the 'Create profile' page.

3.  - Given the *Cago Admin* user has filled out the fields with valid email and password.
    - Given the given credentials matches the user database.
    - Given the given credentials do not match the profile database.
    - When the user clicks the 'Sign In' button.
    - The user is redirected to the 'Admin dashboard' page.


4.  - Given the user has filled out the fields with valid email and password.
    - Given the given credentials do not match the user database.
    - When the user clicks the 'Sign In' button.
    - The user should see the following alert message: 'Incorrect email or password'.
    - Then the user should remain on 'Sign in' page.

5.  - Given the user has filled out the fields with an invalid email.
    - Then the user shouldn't be able to click 'Sign In' button.

6.  - When the user clicks the 'Sign Up' button.
    - The user is redirected to 'Sign up' page.

### 2. *Cago*

#### 2. 1. Create Profile

**Actor**

- *Cago* User who signs up for the first time or signs in without profile in *Cago* 

**Scenario**

- When the user accesses the 'Create profile' page, 'Create profile' box appears.
- 'Create profile' box includes display name field and 'Upload Profile Image' button, 'Create' button with the default profile image.
- Before the user uploads profile image, 'Upload Profile Image' button shows basic image.
- When the user click 'Upload Profile Image' button, the user can choose images to upload.
- After the user upload image, 'Upload Profile Image' button shows uploaded image.
- When the user fills in display name field correctly and click 'Create' button, the user is redirected to 'Cafes' page.
- When the logged in user accesses 'Create profile' page, he or she is able to update own profile. 

**Acceptance Tests**

1.  - Given the user is at the 'Create profile' page.
    - When the user inputs his/her name.
    - And the user clicks 'create' button.
    - Then The profile is created.
    - And the user is redirected to 'Cafes' page.

2.  - Given the user is at the 'Create profile' page.
    - And the user has not uploaded profile image.
    - Then the default image is shown.

3.  - Given the user is at the 'Create profile' page.
    - When the user uploads profile image.
    - Then the new image is shown.

#### 2. 2. Suggested Cafe on a map and the Suggestion Criteria List

**Actor**

- User who wants to see the suggested cafe based on their location

**Scenario**

- When the user accesses 'Cafes' page, the user's surroundings map and the markers of nearby cafes appear.
- If the user wants to change the criterion of suggestion, click another option the 'suggestion criteria list'.
- Suggest criteria are based on the congestion level which is automatically measured or the reviews' type of each cafe. Reviews' types would be defined as 'Good tastes', 'Good service', 'Good mood', 'Crowdedness', etc. chosen by customers who actually have visited the cafe.
- Users can renew the list of cafes by clicking 'renew' button on the map. If users click the button after changing the center of the map by dragging, the location of the user is changed to the center of the map.

**Acceptance Tests**

1.  - Given the signed in user is at the 'Cafes' page.
    - Then the user should see a map which shows his/her surroundings and the markers of nearby cafes.
    - And the markers are highlighted if suggested by the criterion chosen by 'suggestion criteria list'.

2.  - Given the signed in user is at the 'Cafes' page.
    - When the user clicks any button in 'suggestion criteria list'.
    - Then the highlighted markers change according to the changed criterion.

3.  - Given the signed in user is at the 'Cafes' page.
    - When the user drags the map.
    - Then the user can change the location.
    - When the user clicks the 'renew' button.
    - Then the cafe list changes according to the changed location.
    
#### 2. 3. Cafe Detail Overlay 

**Actor**

- User who wants to know about certain cafe's detail in quick by overlay. 

**Scenario**

- When the user clicks the cafe marker, an overlay is shown. This overlay includes brief summary of the cafe, such as the cafe name, images, address and phone number, etc.
- If the user wants to know more detailed information, click the 'more' button to be redirected to the 'Cafe information' page.

**Acceptance Tests**

1.  - Given the signed in user is at the 'Cafes' page.
    - When the user clicks the cafe marker.
    - Then an overlay is visible.
    - And the brief detail should be included on the overlay
    - And the user should see a 'more' button.

2.  - Given the overlay is visible.
    - When the user clicks the 'more' button.
    - The user is redirected to corresponding 'Cafe' page

3.  - Given the overlay is visible.
    - When the user clicks the outside of the ovrlay.
    - The overlay is closed.

#### 2. 4. Cafe Information Page

**Actor**

- User who wants to check the cafe information in detail

**Scenario**

-  When the user accesses the 'Cafe information' page, the user can get information about the cafe consists of cafe introduction, business information, crowdedness, and statistics.
- 'Statistics' box shows the number of entire orders, the number of reviews, and the number of likes.

**Acceptance Tests**

1.  - Given the user is at the 'Cafe information' page.
    - Then the user should see the cafe images,  introduction, business information, crowdedness, and statistics.

#### 2. 5. Cafe Review Page

**Actor**

- User who wants to read or write reviews

**Scenario**

- When the user accesses the 'Cafe review' page, "I like this point: " box, average ratings and a list of reviews appear.
- The user can write reviews by clicking 'Write a Review' button.
- The user should certify by taking a picture of the receipt.
- The User can select a certain preference in “I like this point: “ such as 'Good tastes', 'Good service', 'Good mood', etc. These preferences will constitute the cafe suggestion. 

**Acceptance Tests**

1.  - Given the user is at the 'Cafe review' page.
    - Then the user should see the ranking table of “I like this point: “, average ratings of the cafe, reviews, and 'Write a Review' button

2.  - When the user clicks 'Write a Review' button
    - A certification window pops up, and the user should upload a picture of receipt
    - After certification, the user can write a new review
    - If the user clicks the confirm button, the user should see the new review.
    - If the user clicks the cancel button, review is not added.
    - If the user clicks the cancel button after entering some contents, the user should be asked to confirm the discard of contents.
    - If the user clicks the 'like' button once already clicked, 'like' is deactivated.
    - If the user does not confirm, the user should be able to resume writing the review

#### 2. 6. Cafe Menu Page

**Actor**

- User who wants to see menu of the cafe

**Scenario**

- When the user accesses the 'Cafe menu' page, categorized menu which is set by the cafe manager using *Cago Admin* will appear.

**Acceptance Tests**

1.  - Given the user is at the 'Cafe menu' page.
    - Then the user should see categorized menu which are set by the cafe owner using *Cago Admin*.

#### 2. 7. Cafe Board Page

**Actor**

- User who wants to see the announcements and leave comments of each post

**Scenario**

- Articles written by the cafe manager using the *Cago Admin* and 'comments' button will appear.
- When the user clicks the 'comments' button, the user can see the comments left by other *Cago* users and can leave a comment.

**Acceptance Tests**

1.  - Given the user is at the 'Cafe board' page.
    - Then the user should see the articles written by the cafe manager and 'comment' buttons.

2.  - Given the user is at the 'Cafe board' page.
    - When the user clicks the 'comments' button of an article.
    - Then the user should see comments of the article through the modal.

3.  - Given the comment modal is shown.
    - And the comment content textarea is empty.
    - Then the 'Confirm' button should be disabled.

4.  - Given the comment modal is shown.
    - And the user fills up the comment content in the textarea.
    - When the user clicks the 'Confirm' button.
    - Then the user should see the new comment.

### 3. *Cago Admin*

#### 3. 1. Register Cafe

**Actor**

- *Cago Admin* user who wants to register cafe as a cafe owner

**Scenario**

- When *Cago Admin* user clicks the 'register cafe' button in admin dashboard, user is redirected to 'register cafe' page. 
- User can select one's cafe on the map with an address search box.
- 'Business information' box requires a set of information as below.
-  Cafe name, phone number, address, business registration number.

**Acceptance Tests**

1.  - Given the user has filled out all fields properly
    - When the user clicks the 'Submit' button
    - The user should be redireted to 'Dashboard' page

2.  - Given the user has filled out any fields improperly
    - When the user clicks the 'Submit' button
    - The user should see the following alert message: 'You can't add this business. Some information looks wrong.'
    - Then the user should remain in 'Add Business Information' page

#### 3. 2. Cafe Open/Closed Toggle Switch

**Actor**

- *Cago Admin* user who want to close the cafe temporarily or resume business

**Scenario**

- Default value is 'off', which means the cafe is open.
- If the user wants to close the cafe temporarily, toggle the switch to 'on'.
- If the user wants to re-open the cafe, just toggle the switch to 'off'.

**Acceptance Tests**

1.  - When the user toggle the switch to 'on'.
    - Then the cafe is closed and the user should see the 'closed' mark.

2.  - When the user toggle the switch to 'off'.
    - Then the cafe is open and the user should not see the 'closed' mark.

#### 3. 3. Cafe Management Dashboard

**Actor**

- *Cago Admin* user who wants to manage the cafe information, reviews, board, and menu.

**Scenario**

- There are 5 links in dashboard: cafe information, reviews, board, menu,pictures.
- When the user clicks each link, the user is redirected to the corresponding page.

**Acceptance Tests**

1.  - When the user click the 'cafe information' button.
    - Then the user is redirected to the 'Admin cafe information' page.

2.  - When the user click the 'cafe reviews' button.
    - Then the user is redirected to the 'Admin cafe reviews' page.

3.  - When the user click the 'cafe board' button.
    - Then the user is redirected to the 'Admin cafe board' page.

4.  - When the user click the 'cafe menu' button.
    - Then the user is redirected to the 'Admin cafe menu' page.

5.  - When the user click the 'cafe images' button.
    - Then the user is redirected to 'Admin cafe images' page.

#### 3. 4. Show the Preview of Cafe Information

**Actor**

- *Cago Admin* user who wants to check the preview of cafe information
    
**Scenario**

- When the user accesses the 'Admin cafe information' page, 'Cafe introduction' box, 'Business information' box, and 'Cafe statistics' box appear.
- If the user wants to write or edit the cafe introduction or business information, click the 'edit' button.
- 'Cafe statistics' box shows the number of entire orders, the number of entire reviews, and the number of likes. These are not modified by the users.

#### 3. 5. Edit Cafe Introduction

**Actor**

- *Cago Admin* user who wants to write or edit the cafe introduction

**Scenario**

- When the user clicks the 'edit' button of the 'Cafe introduction' box, the textarea pops and the user can write or edit the introduction.
- After writing the introduction, click the 'confirm' button to save the change or 'cancel' button to cancel the change.
     
**Acceptance Tests**

1.  - Given the user is at the 'Admin cafe information' page.
    - When the user clicks the button to modify the cafe introduction.
    - And the user writes a new introduction.
    - And the user clicks confirm button. 
    - Then the introduction should be modified and the user should see the new one.

2.  - Given the user is at the 'Admin cafe information' page.
    - When the user clicks the button to modify the cafe introduction.
    - And the user writes a new introduction.
    - And the user clicks cancel button. 
    - Then the introduction should not be modified.

#### 3. 6. Edit Business Information

**Actor**

- *Cago Admin* user who wants to edit the business information

**Scenario**

- There are some parts showing the name of the cafe, business hours, day-off, phone number, business address, name of representative, business registration number.
- Users can edit business hours, day-off and phone number by clicking the edit button of each part.

**Acceptance Tests**

1.  - Given the user is at the 'Admin cafe information' page.
    - When the user clicks the button to modify the business hours.
    - And the user set the new business hours.
    - And the user clicks confirm button. 
    - Then the business hours should be modified and the user should see the new one.

2.  - Given the user is at the 'Admin cafe information' page.
    - When the user clicks the button to modify the business hours.
    - And the user set the new business hours.
    - And the user clicks cancel button. 
    - Then the business hours should not be modified.

3.  - Given the user is at the 'Admin cafe information' page.
    - When the user clicks the button to modify the day-off.
    - And the user set the new day-off.
    - And the user clicks confirm button. 
    - Then the day-off should be modified and the user should see the new one.

4.  - Given the user is at the 'Admin cafe information' page.
    - When the user clicks the button to modify the day-off.
    - And the user set the new day-off.
    - And the user clicks cancel button. 
    - Then the day-off should not be modified.

5.  - Given the user is at the 'Admin cafe information' page.
    - When the user clicks the button to modify the phone number.
    - And the user set the new phone number.
    - And the user clicks confirm button. 
    - Then the phone number should be modified and the user should see the new one.

6.  - Given the user is at the 'Admin cafe information' page.
    - When the user clicks the button to modify the phone number.
    - And the user set the new phone number.
    - And the user clicks cancel button. 
    - Then the phone number should not be modified.

#### 3. 7. Edit Menu

**Actor**

- *Cago Admin* user who wants to edit the menu.

**Scenario**

- When the user accesses the 'Admin cafe menu' page, 'Cafe menu' box for each item appears.
- User can get to 'configure' stage by clicking the 'configure' button.
- User can update the name, image and category of the item.
- User can delete certain items.

**Acceptance Tests**

1.  - Given the current page is in 'configure' stage.
    - When the user clicks the 'add' button.
    - When the user fill in the form to add a menu and submit.
    - Then the menu is added to the cafe.
2.  - Given the current page is in 'configure' stage.
    - Given there is a menu displayed in the current page.
    - When the user click the 'delete' button.
    - Then the item disappears from the menu.
3.  - Given the current page is in 'configure' stage.
    - Given there is a menu displayed in the current page.
    - When the user fill in the form to edit a menu and submit.
    - Then the menu is updated.

#### 3. 8. Show Entire Reviews 

**Actor**

- *Cago Admin* user who wants to check the reviews

**Scenario**

- When the user accesses the 'Admin cafe reviews' page, 'I like this point:' box, average ratings and review list box appear.

#### 3. 9. Show Admin Cafe Board Page and Post/Edit/Delete Cafe Articles

**Actor**

- *Cago Admin* user who wants to post/edit/delete the cafe board articles.

**Scenario**

- When the user accesses the 'Admin cafe board' page, 'Cafe article' box appears.
- Users can write, edit or delete the cafe article by clicking the 'post' button,'edit' button and 'delete' button respectively.
- When the user clicks 'post' or edit' button, the user is redirected to the post/edit page and can write or edit the article. User can also input some images for more information.
- When the user clicks 'delete' button, the article disappears.

**Acceptance Tests**

1.  - When the user clicks the button to post or modify the cafe articles
    - And the user writes a new article.
    - If the user clicks confirm button, then the user should see the new article.
    - If the user clicks cancel button, then the user should see the previous article.
    - If the user clicks cancel button after modifying the article, then the user .should be asked to confirm the discard of changes before the user see the previous article.
    - If the user does not confirm, the user should be able to resume modifying the article.
    
2.  - Given the user accesses to the existing article's textarea and edit.
    - When the user clicks 'edit' button.
    - Then changed article should be displayed.

3.  - Given the user is at the 'Admin cafe board' page.
    - When the user clicks 'delete' button of an article.
    - Then the arcicle should be disappeared. 

#### 3. 10. Leave Comments to Articles

**Actor**

- *Cago Admin* user who wants to leave comments of each article

**Scenario**
    
- There are 'comment' button on each article.
- When the user clicks the 'comment' button, the user can see the comments and can leave a comment.

**Acceptance Tests**

1.  - Given the user is at the 'Admin cafe board' page.
    - When the user clicks the 'comments' button of an article.
    - Then the user should see comments of the article through the modal.

2.  - Given the comment modal is shown.
    - And the comment content textarea is empty.
    - Then the 'Confirm' button should be disabled.

3.  - Given the comment modal is shown.
    - And the user fills up the comment content in the textarea.
    - When the user clicks the 'Confirm' button.
    - Then the user should see the new comment.

#### 3. 11. Managing cafe Images.

**Actor**

*Cago Admin* user who wants to upload and update cafe images.

**Scenario**
- The user can accesses to picture uploading modal from admin management dashboard page.
- The user can add images of cafe by 'add' button.
- The user can update or delete existing images.
- The user can select main image by clicking 'choose as a main image' button.

1.  - Given the user is at the managing cafe images page.
    - When the user clicks 'add' button.
    - Then user should be able to upload an image.

2.  - Given the images already displayed in the current page.
    - When the user clicks 'delete' button.
    - Then the image disappears from the page. 

3.  - Given the images already displayed in the current page.
    - When the user clicks 'choose as a main image' button.
    - Then the image would be the main image of the cafe.

### Sprint Plan

| **Sprint** | **Feature**                                                  |
| ---------- | ------------------------------------------------------------ |
| Sprint 2   | Create Project App, Deployment, Initial Setting              |
| Sprint 3   | [1.1. Sign Up](#1-1-sign-up)<br>[1.2. Sign In](#1-2-sign-in)<br>[2.1. Create Profile](#2-1-create-profile) |
| Sprint 4   | [2.2. Suggested Cafe on a map and the Suggestion Criteria List](#2-2-suggested-cafe-on-a-map-and-the-suggestion-criteria-list)<br>[2.3. Cafe Detail Overlay](#2-3-cafe-detail-overlay)<br>[2.4. Cafe Information Page](#2-4-cafe-information-page)<br>[3.1. Register Cafe](#3-1-register-cafe)<br>[3.2. Cafe Open/Closed Toggle Switch](#3-2-cafe-openclosed-toggle-switch) <br>[3.3. Cafe Management Dashboard](#3-3-cafe-management-dashboard)<br>[3.4. Show the Preview of Cafe Information](#3-4-show-the-preview-of-cafe-information)<br>[2.5. Edit Cafe Introduction](#3-5-edit-cafe-introduction)<br>[3.6. Edit Business Information](#3-6-edit-business-information) |
| Sprint 5   | [2.5. Cafe Review Page](#2-5-cafe-review-page)<br>[2.6. Cafe Menu Page](#2-6-cafe-menu-page)<br>[2.7. Cafe Board Page](#2-7-cafe-board-page)<br>[3.7. Edit Menu](#3-7-edit-menu)<br>[3.8. Show Entire Reviews](#3-8-show-entire-reviews)<br>[3.9. Show Admin Cafe Board Page and Post/Edit/Delete Cafe Articles](#3-9-show-admin-cafe-board-page-and-post/edit/delete-cafe-articles)<br>[3.10. Leave Comments to Articles](#3-10-leave-comments-to-articles)<br>[3.11. Managing Cafe Images](#3-11-managing-cafe-images) |


## User Interface Requirements
#### User Authorization

![frontend_auth](https://user-images.githubusercontent.com/50629718/201416191-519a2daa-d96b-422b-bc22-fff20c6fa951.png)

#### *Cago*

![frontend_cago](https://user-images.githubusercontent.com/50629718/201416089-21be6e4a-9a23-4a34-9eb0-e7dddb121080.png)

#### *Cago Admin*

![frontend_cago_admin](https://user-images.githubusercontent.com/50629718/201416109-c093838c-030b-433b-9c39-c26d07120a90.png)