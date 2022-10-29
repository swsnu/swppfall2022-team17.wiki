# *Cago*

## Design and Planning Document

### Document Revision History
| **Version** | **MM-DD-YYYY** | **Comment** |
| --- | --- | --- |
| 1.0 | 10-29-2022 | initial version |

## System Architecture

### Cloud Network Architecture

![Cloud Network Architecture drawio](https://user-images.githubusercontent.com/99789966/198813261-8bd10d9c-2a28-42d0-b376-13af9a7afaf6.png)
*Cago* is deployed on the cloud service AWS. We separate public subnets and private subnets so the web services placed in the private subnets cannot be directly accessed by the Internet. Instead we set up a load balancer on the public subnets, where Internet gateway is located, so it can route each services i.e. React and Django applications by specific path or subdomain. The deployment is just simply upstreaming a new Docker image to ECR (Elastic Container Registry), then our ECS (Elastic Container Service) cluster initializes Fargate services which runs our applications by running the Docker image as a container.

### Application Architecture

![Cago System Architecture drawio](https://user-images.githubusercontent.com/99789966/198813287-48358c7a-b9b0-4153-9af4-a5660d1caac2.png)  

The web server runs open-source React web framework Next.js, and the web application server runs Django application, which is served by Nginx HTTP server and Gunicorn WSGI. The database server (which is deployed by AWS RDS) runs PostgreSQL database. Here the frontend application isn't just a static file bundles, so API request to the web application server can be directly performed by the browser or the Next.js server.

## Design Details

### Frontend Pages and Components

#### *Cago*

![Cago-overview](https://user-images.githubusercontent.com/50629718/198822996-8e67d169-b99a-4007-9225-383f034c77da.png)

#### *Cago Admin*

![Admin-overview](https://user-images.githubusercontent.com/50629718/198822999-b090033d-dd41-422f-8939-f3ece9cf2b23.png)

### Entity Relationship Diagram
![Untitled](https://user-images.githubusercontent.com/50629718/198823007-2da2603a-19e3-43fb-937b-9e293294e1b3.png)



### Backend API

| **Model** | **Method** | **Endpoint** | **Description** |
| --- | --- | --- | --- |
| User | POST | /auth/signin/ | Sign in |
|  | POST | /auth/signup/ | Sign up |
|  | GET | /auth/logout/ | Log out |
| CustomerProfile | GET | /customer-profile/:profile_id | Retrieve customer profile |
|  | GET | /customer-profile/?user_id | Retrieve customer profile of user |
|  | POST | /customer-profile/ | Create customer profile |
| ManagerProfile | GET | /manager-profiles/?cafe_id?user_id | List manager profiles by cafe or user |
|  | GET | /manager-profiles/:profile_id/ | Retrieve manager profile|
|  | POST | /manager-profiles/ | Create manager profile
|  | DELETE | /manager-profiles/:profile_id/ | Delete manager profile
| Cafe | GET | /cafes/?location?manager | List cafes filtered by location or manager |
|  | GET | /cafes/:cafe_id/ | Retrieve cafe details |
|  | POST | /cafes/ | Create cafe |
|  | PUT | /cafes/:cafe_id/ | Update cafe |
|  | PATCH | /cafes/:cafe_id/ | Partial update cafe |
| CafeImage | GET | /cafe-images/?cafe_id | List cafe images of cafe |
|  | POST | /cafe-images/ | Create cafe image |
|  | PUT | /cafe-images/:image_id/ | Update cafe image |
|  | PATCH | /cafe-images/:image_id/ | Partial update cafe image |
|  | DELETE | /cafe-images/:image_id/ | Delete cafe image |
| Like | GET | /like/?user_id?cafe_id | Retrieve if the user liked the cafe |
|  | POST | /like/ | Like cafe |
|  | DELETE | /like/ | Cancel liked cafe |
| Menu | GET | /menus/?cafe_id | List cafe menus |
|  | GET | /menus/:menu_id | Retrieve cafe menu |
|  | POST | /menus/ | Create cafe menu |
|  | PUT | /menus/:menu_id | Update cafe menu |
|  | PATCH | /menus/:menu_id | Partial update cafe menu |
|  | DELETE | /menus/:menu_id | Delete cafe menu |
| Review | GET | /reviews/?cafe_id | List cafe review |
|  | GET | /reviews/:review_id | Get cafe review |
|  | POST | /reviews/ | Add cafe review |
|  | DELETE | /reviews/:review_id | Delete cafe review |
| BoardArticle | GET | /board/?cafe_id | List cafe board articles |
|  | GET | /board/:article_id/ | Retrieve cafe board article |
|  | POST | /board/ | Post cafe board article |
|  | PUT | /board/:article_id/ | Update cafe board article |
|  | PATCH | /board/:article_id/ | Partial update cafe board article |
|  | DELETE | /board/:article_id/ | Delete cafe board article |
| BoardComment | GET | /comments/?article_id | List comments on article |
|  | GET | /comments/:comment_id/ | Retreive comment |
|  | POST | /comments/ | Create comment |
|  | PUT | /comments/:comment_id/ | Update comment  |
|  | PATCH | /comments/:comment_id/ | Partial update comment |
|  | DELETE | /comments/:comment_id/ | Delete comment |

## Implementation Plan

Designing User Interface for mobile and web with Figma based on design diagrams will be also conducted during sprint 3. 

| **Page** | **Feature** | **Difficulty** | **Sprint** | **Lead Assignee** | **Done** |
| --- | --- | --- | --- | --- | --- |
| Sign In | signin | 1 | 3 | Park Jihyeong | X | 
| Sign In(Admin) | signin(admin) | 1 | 3 | Park Jihyeong | X | 
| Sign Up | signup | 1 | 3 | Park Jihyeong | X | 
| Sign Up(Admin) | signup(admin) | 1 | 3 | Park Jihyeong | X | 
| - | header | 1 | 3 | Oh Jinho | X | 
| - | header(admin) | 1 | 3 | Oh Jinho | X | 
| Create Profile | create customer profile | 1 | 3 | Park Jihyeong | X | 
| Business Info | create cafe and manager profile with business information | 2 | 3 | Park Jihyeong | X | 
| Dashboard | get managing cafe list | 2 | 3 | Oh Jinho | X | 
| | cafe dashboard for managers | 3 | 3 | Oh Jinho | X | 
| Cafe Image | edit cafe images | 4 | 4 | Jeon Hyeongmin | X | 
| Cafes | get cafe list | 4 | 4 | Jeon Hyeongmin | X | 
|  | get cafe detail | 3 | 4 | Jeon Hyeongmin | X | 
| Cafe Info | get cafe information | 2 | 3 | Oh Jinho | X | 
|  | edit cafe information | 2 | 3 | Oh Jinho | X | 
| Cafe Menu | get cafe menu | 2 | 4 | Choi Joonwoo | X | 
|  | add cafe menu | 2 | 4 | Choi Joonwoo | X | 
|  | edit cafe menu | 2 | 4 | Choi Joonwoo | X | 
| Cafe Review | get cafe reviews | 2 | 4 | Jeon Hyeongmin | X | 
|  | add cafe reviews | 3 | 4 | Jeon Hyeongmin | X | 
|  | delete cafe reviews | 3 | 4 | Jeon Hyeongmin | X | 
| Cafe Board | get cafe articles | 2 | 5 | Choi Joonwoo | X | 
|  | get article details & comments | 2 | 5 | Choi Joonwoo | X | 
|  | post cafe articles | 2 | 5 | Choi Joonwoo | X | 
|  | delete cafe articles | 2 | 5 | Choi Joonwoo | X | 

## Testing Plan

### Unit Testing
*Cago* will use React Testing Library with Jest for Frontend testing, and unit test provided by Django Rest Framework for Backend testing. Each component or function would be tested with a corresponding test script, class, or function. For checking external dependencies, mocking would be used as main.

### Functional Testing
Using React Testing Library and Jest to test whether it accepts the user stories, per page. All the implemented API on Django application is tested with Django Rest Framework unit testing class.

### Integration Testing
Using Travis CI and Sonarcloud for static analysis. 
