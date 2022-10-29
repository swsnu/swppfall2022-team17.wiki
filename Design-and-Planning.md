# *Cago*

## Design and Planning Document

### Document Revision History
| **Version** | **MM-DD-YYYY** | **Comment** |
| --- | --- | --- |
| 1.0 | 10-28-2022 | initial version |

## System Architecture

### Cloud Network Architecture

<!-- <사진> -->

*Cago* is deployed on the cloud service AWS. We separate public subnets and private subnets so the web services placed in the private subnets cannot be directly accessed by the Internet. Instead we set up a load balancer on the public subnets, where Internet gateway is located, so it can route each services i.e. React and Django applic   ations by specific path or subdomain. The deployment is just simply upstreaming a new Docker image to ECR (Elastic Container Registry), then our ECS (Elastic Contaiener Service) cluster instantiates Fargate services wich run our applications by running the Docker image as a container.

### Application Architecture

<!-- <사진> -->

The web server runs open-source React web framework Next.js, and the web application server runs Djagno application, which is served by Nginx HTTP server and Gunicorn WSGI. The database server (which is deployed by AWS RDS) runs PostgreSQL database. Here the frontend application isn't just a static file bundles, so API request to the web application server can be directly performed by the browser or the Next.js server.

## Design Details

### Frontend Pages and Components

#### *Cago*

#####  Authentication and Profile Creation
sign in sign up profile 생성 jpg 넣기 
<!-- 사진 -->

#####  Cafe features overview
지도 있는 main, info, menu, review, board 5개 페이지의 overview 캡처 화면

#####  Cafes - main
The page which 
If the user clicks certain cafe marker on the map, 

#####  Cafes - info

#####  Cafes - menu

#####  Cafes - review

#####  Cafes - board

#### *Cago Admin*

##### Authentication

<!-- 사진 -->

### Entity Relationship Diagram

<!-- <사진> (조교님이 추천해주신 dbdiagram.io 좋아보입니다) -->

### Backend API

| **Model** | **Method** | **Endpoint** | **Description** |
| --- | --- | --- | --- |
| User | POST | /signin/ | Sign in |
|  | POST | /signup/ | Sign up |
|  | GET | /logout/ | Log out |
| Profile | POST | /profile/ | Create customer profile |
| Cafe | GET | /cafe/ | Get cafe list |
|  | GET | /cafe/:cafe_id/info/ | Get cafe information |
| Cafe, Menu | GET | /cafe/:cafe_id/ | Get cafe details |
| Menu | GET | /cafe/:cafe_id/menu/ | Get cafe menu |


| Cafe | GET | /cafes/?location={location} | List cafes placed near the location. |
| CafeBoardArticle | GET | /cafes/{cafe_id}/board-articles/ | List board articles posted on the cafe |


## Implementation Plan

## Testing Plan
Unit/functional tests would be conducted for all implemented functions during certain sprint. Once integration function is made, integration testing will be conducted. *Cago* will cover up code coverage over 80%.

### Unit Testing
*Cago* will use React-testing-library, Jest, Enzyme for Frontend test and python default unittest for Backend test. For checking external dependencies in unit, Mocking would be used as main. 

### Functional Testing
*Cago* will use React-testing-library, Jest and Django rest framework unittest to check whether it is mapped to API well or not. Mocking would be the main strategy.

### Integration Testing
*Cago* will use Travis CI and Sonarcloud for code statics and stability. 