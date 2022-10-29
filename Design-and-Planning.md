# *Cago*

## Design and Planning Document

### Document Revision History
| **Version** | **MM-DD-YYYY** | **Comment** |
| --- | --- | --- |
| 1.0 | 10-28-2022 | initial version |

## System Architecture

### Cloud Network Architecture

![Cloud Network Architecture drawio](https://user-images.githubusercontent.com/99789966/198813261-8bd10d9c-2a28-42d0-b376-13af9a7afaf6.png)
*Cago* is deployed on the cloud service AWS. We separate public subnets and private subnets so the web services placed in the private subnets cannot be directly accessed by the Internet. Instead we set up a load balancer on the public subnets, where Internet gateway is located, so it can route each services i.e. React and Django applications by specific path or subdomain. The deployment is just simply upstreaming a new Docker image to ECR (Elastic Container Registry), then our ECS (Elastic Container Service) cluster initializes Fargate services which runs our applications by running the Docker image as a container.

### Application Architecture

![Cago System Architecture drawio](https://user-images.githubusercontent.com/99789966/198813287-48358c7a-b9b0-4153-9af4-a5660d1caac2.png)  

The web server runs open-source React web framework Next.js, and the web application server runs Django application, which is served by Nginx HTTP server and Gunicorn WSGI. The database server (which is deployed by AWS RDS) runs PostgreSQL database. Here the frontend application isn't just a static file bundles, so API request to the web application server can be directly performed by the browser or the Next.js server.

## Design Details

### Frontend Pages and Components

#### *1. Cago*  
*Cago* service for cafe visitors who will be implicit cafe customers
![cago-whole](https://user-images.githubusercontent.com/99789966/198814551-97f200fd-2395-4f8c-86be-12aa41d9b034.png)

# 


#####  Authentication and Profile Creation

![real-cago-auth](https://user-images.githubusercontent.com/99789966/198814013-a5d95734-f459-4754-952f-981bedd27764.png)

#



#####  *Cago* features overview  
Overview of *Cago* functions after authentication check. 
<img width="3751" alt="rs-ui-cago-cafe-overview" src="https://user-images.githubusercontent.com/99789966/198812545-3bba2b12-839b-4d79-a6da-2deb983700cc.png">


# 



#####  Cafes -  main
<img width="3751" alt="rs-ui-cago-cafes-main" src="https://user-images.githubusercontent.com/99789966/198812634-87b315ac-606a-4966-92b5-817513e869b9.png">

#  



#####  Cafes - info
<img width="2000" alt="rs-ui-cago-cafes-info" src="https://user-images.githubusercontent.com/99789966/198812700-122c9d9c-1083-43be-b6c5-6d0978021a08.png">

# 



#####  Cafes - menu
<img width="2000" alt="rs-ui-cago-cafes-menu" src="https://user-images.githubusercontent.com/99789966/198812721-15f816e5-e5d8-441b-b6f5-3f19923d9b17.png">

# 



#####  Cafes - reviews
<img width="3751" alt="rs-ui-cago-cafe-reviews" src="https://user-images.githubusercontent.com/99789966/198812749-98ec222d-4386-4813-8af5-c45d3a4a8951.png">



# 


##### Cafes - Notice board
<img width="3751" alt="rs-ui-cago-cafes-board" src="https://user-images.githubusercontent.com/99789966/198812769-9c54b580-aa2f-4ae2-834b-47653c7f7fe6.png">  

# 


#### *2. Cago Admin*
*Cago Admin* service for cafe managers.
![admin-whole](https://user-images.githubusercontent.com/99789966/198814541-8176c7b4-3f92-49f6-93a1-55516ba95044.png)

##### Cago Admin Authentication
![real-admin-auth](https://user-images.githubusercontent.com/99789966/198813986-1efc1870-982b-450b-89ab-64e355feb199.png)
#

##### Dashboard
![dashboard-info](https://user-images.githubusercontent.com/99789966/198813765-edbc35a7-8182-4839-a2f0-a3dfee8a1291.png)
#

##### Cago Admin features overview  
Overview of admin functions after authentication check.
![admin-feat-overview](https://user-images.githubusercontent.com/99789966/198814259-7729a52e-ac17-477c-b82e-3f9bc0adb678.png)

#

##### Admin - Pictures
![admin-pic](https://user-images.githubusercontent.com/99789966/198814213-1599faf0-5471-42ee-9e6a-03e1d31586f8.png)

#

##### Admin - Edit info
![admin-info](https://user-images.githubusercontent.com/99789966/198814224-f51804f9-af12-4cbc-8793-8ccbeecced0d.png)

#

##### Admin - Edit menu
![admin-menu](https://user-images.githubusercontent.com/99789966/198814226-17496fbc-3262-448b-9f02-92240d15de87.png)

#

##### Admin - Edit notice board
![admin-board](https://user-images.githubusercontent.com/99789966/198814222-47ba7139-a1d1-45e2-919f-74381dba4d7e.png)

#

##### Admin - Check reviews
![admin-review](https://user-images.githubusercontent.com/99789966/198814422-dc659fc8-606a-47aa-b42f-fe1b9d823ff1.png)

#

### Entity Relationship Diagram
![erdiagram](https://user-images.githubusercontent.com/99789966/198814375-4185a8d9-cb09-42bb-a34f-b00c0ea686c6.png)


### Backend API

| **Model** | **Method** | **Endpoint** | **Description** |
| --- | --- | --- | --- |
| User | POST | /signin/ | Sign in |
|  | POST | /signup/ | Sign up |
|  | GET | /logout/ | Log out |
| CustomerProfile | POST | /profile/ | Create customer profile |
| ManagerProfile | POST | /admin/manager/ | Create manager profile |
| Cafe | GET | /cafe/ | Get cafe list |
|  | GET | /cafe/:cafe_id/ | Get cafe details |
|  | GET | /cafe/:cafe_id/info/ | Get cafe information |
|  | POST | /admin/cafe/ | Create cafe |
|  | PATCH | /admin/cafe/:cafe_id/ | Toggle open/close |
|  | POST | /admin/picture/:cafe_id/ | Upload cafe pictures |
|  | DELETE | /admin/picture/:cafe_id/ | Delete cafe pictures |
|  | PATCH | /admin/info/:cafe_id/ | Edit cafe information |
| Like | POST | /cafe/:cafe_id/like/ | Like cafe |
|  | DELETE | /cafe/:cafe_id/like/ | Cancel like cafe |
| Menu | GET | /cafe/:cafe_id/menu/ | Get cafe menu |
|  | POST | /admin/menu/:cafe_id/ | Add cafe menu |
|  | DELETE | /admin/menu/:cafe_id/:menu_id | DELETE cafe menu |
|  | PATCH | /admin/menu/:cafe_id/:menu_id | Edit cafe menu |
|  | PATCH | /admin/menu/:cafe_id/ | Configure cafe menu category |
| Review | GET | /cafe/:cafe_id/review/ | Get cafe review |
|  | POST | /cafe/:cafe_id/review/ | Add cafe review |
|  | DELETE | /cafe/:cafe_id/review/:review_id | Delete cafe review |
| BoardArticle | GET | /cafe/:cafe_id/board/ | Get cafe board article |
|  | POST | /admin/board/:cafe_id/ | Post cafe board article |
|  | DELETE | /admin/board/:cafe_id/:article_id | Delete cafe board article |
|  | PATCH | /admin/board/:cafe_id/:article_id | Edit cafe board article |
|  | GET | /cafe/:cafe_id/board/:article_id/ | Get article details |
| BoardComment | POST | /cafe/:cafe_id/board/:article_id/ | Leave comment on article |
|  | DELETE | /cafe/:cafe_id/board/:article_id/:comment_id | Edit comment |
|  | PATCH | /cafe/:cafe_id/board/:article_id/:comment_id | Delete comment |  

## Implementation Plan

Designing service UI for mobile and web with Figma based on design diagrams will be conducted during sprint 3. 

| **Sprint** | **Feature** |
| --- | --- |
| Sprint 3 | [1.1. Sign In](#1-1-sign-in)<br>[1.2. Sign Up](#1-2-sign-up)<br>[1.3. Create Profile](#1-3-cafe-profile)<br>[1.6. Cafe Information Tab](#1-6-cafe-information-tab)<br>[2.1. Sign In (*Cago Admin*)](#2-1-sign-in)<br>[2.2. Sign Up (*Cago Admin*)](#2-2-sign-up)<br>[2.3. Add Business Information](#2-3-add-business-information)<br>[2.4. Cafe Open/Closed Toggle Switch](#2-4-cafe-openclosed-toggle-switch) <br>[2.5. Cafe Management Dashboard](#2-5-cafe-management-dashboard)<br>[2.6. Show the Preview of Cafe Information](#2-6-show-the-preview-of-cafe-information)<br>[2.7. Edit Cafe Introduction](#2-7-edit-cafe-introduction)<br>[2.8. Edit Business Information](#2-8-edit-business-information) | 
| Sprint 4 | [1.4. Suggested Cafe on a map and the Suggestion Criteria List](#1-4-suggested-cafe-on-a-map-and-the-suggestion-criteria-list)<br> [1.5. Cafe Detail View](#1-5-cafe-detail-view)<br>[1.7. Cafe Review Tab](#1-7-cafe-review-tab)<br>[1.8. Cafe Menu Tab](#1-8-cafe-menu-tab)<br>[2.9. Show the Entire Reviews](#2-9-show-the-entire-reviews)<br>[2.12. Display Entire Menu & Sold-out Toggle Switch](#2-12-display-entire-menu--sold-out-toggle-switch)<br>[2.13. Add a Menu](#2-13-add-a-menu)| 
| Sprint 5 | [1.9. Cafe Board Tab](#1-9-cafe-board-tab)<br>[2.10. Show Cafe Board Page and Edit Cafe Announcements](#2-10-show-cafe-board-page-and-edit-cafe-announcements)<br>[2.11. Leave a Comment to Announcements](#2-11-Leave-a-Comment-to-Announcements)|

## Testing Plan
Unit/functional tests would be conducted for all implemented functions during certain sprint. Once integration function is made, integration testing will be conducted. *Cago* will cover up code coverage over 80% for entire code.

### Unit Testing
*Cago* will use React-testing-library, Jest, Enzyme for Frontend test and python default unittest for Backend test. For checking external dependencies in unit, Mocking would be used as main. 

### Functional Testing
*Cago* will use React-testing-library, Jest and Django rest framework unittest to check whether it is mapped to API well or not. Mocking would be the main strategy.

### Integration Testing
*Cago* will use Travis CI and Sonarcloud for code statics and stability. 