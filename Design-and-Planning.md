# *Cago*

## Design and Planning Document

### Document Revision History
| **Version** | **MM-DD-YYYY** | **Comment**          |
| ----------- | -------------- | -------------------- |
| 1.0         | 10-29-2022     | Initial version      |
| 1.1         | 11-12-2022     | Updated for sprint 3 |
| 1.2         | 11-26-2022     | Updated for sprint 4 |

## Changelog

### Sprint 3

- Slightly modified "Frontend Pages" diagram.
- Added "Frontend Details" section.
- Updated "Database Schema" section - added `ManagedCafe` model and modified the fields of `Cafe` model.
- Deleted unnecessary methods in "API List" section.
- Added "API Details" section.
- Added "Subteams" section in "Implementation Plan" section.
- Updated "Plan Table" and added "Dependencies" column.

### Sprint 4

- "Frontend Details" is extended.
    - "/cafes"
    - "/admin/dashboard"
    - "/admin/register-cafe"
    - "/admin/register-dashboard/[cafe_id]"
- Implementation Plan
    - "Cago admin header" is changed from 'partial' to completed.
    - "/cafes", "admin/register-cafe", and "/admin/dashboard" are completed.
    - "/admin/dashboard/:id" is partialy completed.
    - "/cafes/:id/info" and "/admin/dashboard/:id/info" are delayed to sprint 5.

## System Architecture

### Cloud Network Architecture

![Cloud Network Architecture drawio](https://user-images.githubusercontent.com/99789966/198813261-8bd10d9c-2a28-42d0-b376-13af9a7afaf6.png)
*Cago* is deployed on the cloud service AWS. We separate public subnets and private subnets so the web services placed in the private subnets cannot be directly accessed by the Internet. Instead we set up a load balancer on the public subnets, where Internet gateway is located, so it can route each services i.e. React and Django applications by specific path or subdomain. The deployment is just simply upstreaming a new Docker image to ECR (Elastic Container Registry), then our ECS (Elastic Container Service) cluster initializes Fargate services which runs our applications by running the Docker image as a container.

### Application Architecture

![Cago System Architecture drawio](https://user-images.githubusercontent.com/99789966/198813287-48358c7a-b9b0-4153-9af4-a5660d1caac2.png)  

The web server runs open-source React web framework Next.js, and the web application server runs Django application, which is served by Nginx HTTP server and Gunicorn WSGI. The database server (which is deployed by AWS RDS) runs PostgreSQL database. Here the frontend application isn't just a static file bundles, so API request to the web application server can be directly performed by the browser or the Next.js server.

## Design Details

### Frontend Pages

#### User Authorization

![frontend_auth](https://user-images.githubusercontent.com/50629718/201416191-519a2daa-d96b-422b-bc22-fff20c6fa951.png)

#### *Cago*

![frontend_cago](https://user-images.githubusercontent.com/50629718/201416089-21be6e4a-9a23-4a34-9eb0-e7dddb121080.png)

#### *Cago Admin*

![frontend_cago_admin](https://user-images.githubusercontent.com/50629718/201416109-c093838c-030b-433b-9c39-c26d07120a90.png)

### Frontend Details

#### /auth/signup

- `RequireLogout`: Render only if the user is logged out, else redirect to the page in `redirect` query parameter.
- `SignUpForm`: Form which has two stages: "email" and "password". On "email" stage, `email` field appears. When the user submit the form then the stage is changed to "password". Email uniqueness validation is conducted by checking the error response of `POST /auth/signup/`. On "password" stage, `password` and `password_confirm` fields appear. Submit to `POST /auth/signup/`. After that, call `POST /auth/login` to log in the user.


#### /auth/login

- `RequireLogout`
- `LoginForm`: Form which has two fields: `email` and `password`. Submit to `POST /auth/login/`.
- A link to /auth/signup, preserving the query parameters.

#### /create-profile

- `RequireLogin`: Render only if the user is logged in, else redirect to /auth/login with  `redirect` query parameter set to the current page.
- `CreateProfileForm`: Can upload avatar image, and set a display name. Submit to `POST /customer-profile/`.
- Redirect to the page in `redirect` query parameter if the user already has a customer profile.

#### /cafes

- `RequireProfile`: Render only if the user is logged out, or has a profile. If not redirect to /create-profile with `redirect` query paramter set to the current page.
- CafeMaps
    - KakaoMap : Dynamically load Kakao maps script, then create 'Map' object to represent the map displayed on the browser. Using the browser's Geolocation API, get the devices' location and set it as an initially the map is centered at the current location. Also provides various callbacks: onClick, onCenterChange, onCreate,
onCurrentLocationChange. When displayCurrentLocation is set, the red marker is displayed at the current location on the map.
    - CafeOverlay : Overlay to show when the marker of a cafe is selected. Displays address and phone number for unmanaged cafes, and for managed cafes its representative image, crowdedness, and '자세히' button is displayed additionaly. Crowdedness is represeneted in progress bar with 3 discrete steps. '자세히' button redirects to "/cafes/[cafe_id]/info" page.
    - 'GET /cafes/?location' is called here.The cafe listing is based on 'cafeSearchCenter'. Initially it is set to the current location, and if the user clicks "다시 검색하기" button it is set to the current center of the map. Then refetch the cafes list, and display its marker on the map. Red marker and gray marker respectively represent managed cafe and unmanaged cafe. If the marker is clicked, the center of the map is moved to properly position the corresponding CafeOverlay.

#### /cafes/[cafe_id]/info

- `RequireProfile`

#### /cafes/[cafe_id]/menu

- `RequireProfile`

#### /cafes/[cafe_id]/reviews

- `RequireProfile`

#### /cafes/[cafe_id]/reviews/create

- `RequireProfile`

#### /cafes/[cafe_id]/board

- `RequireProfile`

#### /cafes/[cafe_id]/board/[article_id]

- `RequireProfile`

#### /admin/dashboard

- `RequireLogin`
- `CafeSummary` : Displays name, phone number, and address of the cafe. Also includes
- `CafeToggleSwitch` which is a button that mutates the current cafe's 'force_closed' state. 
- 'GET /cafes/?manager' is used here. For each cafe in the list, displays corresponding `CafeSummary` row-wise.

#### /admin/register-cafe

- `RequireLogin`
- `KakaoMap`
- `RegisterCafeForm` : There are address, registration number, name, and phone number field. User can search cafes by the address. Using Kakao maps API's geocoding and place search (by category), a list of cafes near the address is fetched and the center of the map is moved to the first cafe found. The black markers are displayed for the searched cafes. Initially a cafe is selected after a search, and user can select other cafes by clicking the markers. On select, the name and phone number fields are automatically filled. Submission is sent to 'POST /cafes/'.


#### /admin/dashboard/[cafe_id]

- `RequireLogin`
- Cafe images and introduction are fetched from 'GET /cafes/:cafe_id'. Board articles, reviews, and menu are fetched respectively from 'GET /board/?cafe_id', 'GET /reviews/?cafe_id', and 'GET /menus/?cafe_id'. Information boxes are placed in grid, and the number of the columns are responsive to the screen.


#### /admin/dashboard/[cafe_id]/info

- `RequireLogin`

#### /admin/dashboard/[cafe_id]/images

- `RequireLogin`

#### /admin/dashboard/[cafe_id]/menu

- `RequireLogin`

#### /admin/dashboard/[cafe_id]/reviews

- `RequireLogin`

#### /admin/dashboard/[cafe_id]/board

- `RequireLogin`

#### /admin/dashboard/[cafe_id]/board/create

- `RequireLogin`

#### /admin/dashboard/[cafe_id]/board/[article_id]

- `RequireLogin`

### Database Schema

![model](https://user-images.githubusercontent.com/50629718/201411451-de02f266-b5aa-4e57-b19d-ba96036d10ac.png)

### API List

| **Model**       | **Method** | **Endpoint**                   | **Description**                            |
| --------------- | ---------- | ------------------------------ | ------------------------------------------ |
| User            | POST       | /auth/login/                   | Login                                      |
|                 | POST       | /auth/refresh/                 | Refresh Token                              |
|                 | POST       | /auth/signup/                  | Sign up                                    |
|                 | GET        | /auth/logout/                  | Logout                                     |
| CustomerProfile | GET        | /customer-profile/me/          | Retrieve my customer profile               |
|                 | POST       | /customer-profile/             | Create customer profile                    |
|                 | PUT/PATCH  | /customer-profile/:profile_id/ | Update customer profile                    |
| Cafe            | GET        | /cafes/?location&?manager      | List cafes filtered by location or manager |
|                 | GET        | /cafes/:cafe_id/               | Retrieve cafe details                      |
|                 | POST       | /cafes/                        | Create cafe                                |
|                 | PUT/PATCH  | /cafes/:cafe_id/               | Update cafe                                |
| CafeImage       | GET        | /cafe-images/?cafe_id          | List cafe images of cafe                   |
|                 | POST       | /cafe-images/                  | Create cafe image                          |
|                 | PUT/PATCH  | /cafe-images/:image_id/        | Update cafe image                          |
|                 | DELETE     | /cafe-images/:image_id/        | Delete cafe image                          |
| Like            | POST       | /like/                         | Like cafe                                  |
|                 | DELETE     | /like/                         | Cancel liked cafe                          |
| CafeMenu        | GET        | /menus/?cafe_id                | List cafe menus                            |
|                 | POST       | /menus/                        | Create cafe menu                           |
|                 | PUT/PATCH  | /menus/:menu_id/               | Update cafe menu                           |
|                 | DELETE     | /menus/:menu_id/               | Delete cafe menu                           |
| Review          | GET        | /reviews/?cafe_id              | List cafe reviews                          |
|                 | POST       | /reviews/                      | Add cafe review                            |
|                 | DELETE     | /reviews/:review_id/           | Delete cafe review                         |
| BoardArticle    | GET        | /board/?cafe_id                | List cafe board articles                   |
|                 | GET        | /board/:article_id/            | Retrieve cafe board article                |
|                 | POST       | /board/                        | Post cafe board article                    |
|                 | PUT/PATCH  | /board/:article_id/            | Update cafe board article          |
|                 | DELETE     | /board/:article_id/            | Delete cafe board article                  |
| BoardComment    | GET        | /comments/?article_id          | List comments on article                   |
|                 | POST       | /comments/                     | Create comment                             |
|                 | PUT/PATCH  | /comments/:comment_id/         | Update comment                     |
|                 | DELETE     | /comments/:comment_id/         | Delete comment                             |

### API Details

If authorization is required for a request, a JWT access token should be placed in the authorization header in the following format: `Authorization: Bearer <access_token>`. Below is URL to the API document.

https://api.cago.fun/schema/swagger-ui/

## Implementation Plan

Designing User Interface with Figma based on design diagrams will be also conducted. For each feature, corresponding pages, components, models, and APIs would be implemented together.

### Subteams

1. **Choi Joonwoo** and  **Park Jihyeong**
2. **Jeon Hyeongmin** and **Oh Jinho**

### Plan Table

| **#** | **Page**                                       | **Feature**                                | **Difficulty** | **Sprint** | **Subteam** | **Dependencies** |  **Done**   |
| :---: | :--------------------------------------------- | ------------------------------------------ | :------------: | :--------: | :---------: | :--------------: | :---------: |
|   1   | /auth/login                                    | Sign in                                    |       4        |     3      |      1      |        -         |      O      |
|   2   | /auth/signup                                   | Signup                                     |       4        |     3      |      1      |        -         |      O      |
|   3   | /cafes/\*                                      | Cago header                                |       1        |     3      |      2      |        5         | O (partial) |
|   4   | /admin/dashboard/\*                            | Cago admin header                          |       1        |     3      |      2      |        -         |      O      |
|   5   | /create-profile                                | Create customer profile                    |       1        |     3      |      1      |       1, 2       |      O      |
|   6   | /cafes                                         | Get cafes and each details on a map        |       4        |     4      |      1      |        -         |      O      |
|   7   | /admin/register-cafe                           | Register cafe                              |       4        |     4      |      1      |     1, 2, 6      |      O      |
|   8   | /admin/dashboard                               | Get managing cafes                         |       2        |     4      |      2      |     1, 2, 6      |      O      |
|   9   | /admin/dashboard/:id                           | Get overall summary of a cafe              |       2        |     4      |      2      |     1, 2, 6      | O (partial) |
|  10   | /cafes/:id/info, /admin/dashboard/:id/info     | Get/edit cafe information                  |       2        |     5      |      2      |     1, 2, 6      | X (delayed) |
|  11   | /admin/dashboard/:id/ images                   | Add cafe images and choose a main image    |       3        |     5      |      1      |     1, 2, 6      |      X      |
|  12   | /cafes/:id/menu, /admin/dashboard/:id/menu     | Get/add/edit cafe menu                     |       2        |     5      |      2      |     1, 2, 6      |      X      |
|  13   | /cafes/:id/review, /admin/dashboard/:id/review | Get/add/delete cafe reviews                |       3        |     5      |      1      |     1, 2, 6      |      X      |
|  14   | /cafes/:id/board, /admin/dashboard/:id/board   | Get/post/delete cafe articles and comments |       2        |     5      |      2      |     1, 2, 6      |      X      |

## Testing Plan

### Unit Testing
*Cago* will use React Testing Library with Jest for Frontend testing, and unit test provided by Django Rest Framework for Backend testing. Each component or function would be tested with a corresponding test script, class, or function. For checking external dependencies, mocking would be used as main.

### Functional Testing
Using React Testing Library and Jest to test whether it accepts the user stories, per page. All the implemented API on Django application is tested with Django Rest Framework unit testing class.

### Integration Testing
Using Travis and Sonarcloud for continuous integration with static analysis. We are also considering to use Cucumber for end-to-end acceptance testing.