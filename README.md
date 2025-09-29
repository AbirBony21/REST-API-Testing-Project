# REST API Testing  

## 📌 Overview  
This project focuses on manual and automated testing of multiple public REST APIs using **Postman** and **Newman CLI**. The goal was to validate endpoints, perform response assertions, ensure dynamic data handling, and generate automated test execution reports.  

## 🔗 Public APIs Covered  
- [FakeREST API](https://fakerestapi.azurewebsites.net/)  
- [Reqres API](https://reqres.in/)  
- [Swagger Petstore API](https://petstore.swagger.io/)  
- [GitHub REST API](https://docs.github.com/en/rest) 

## 🛠️ Tools & Technologies  
- **Postman** – for creating, organizing, and running API test collections  
- **Newman CLI** – for executing collections from the command line  
- **HTML Reporter** – for generating visually structured test reports  
- **JavaScript (Pre-request & Test Scripts)** – for dynamic data handling  

## ✅ Testing Approach  
- Performed **manual API testing** to validate CRUD operations, authentication, and error handling.  
- Designed and executed **automated test collections** in Postman with Newman.  
- Implemented **response validations** (status codes, schema validation, response time).  
- Used **dynamic variables** and **scripts** for realistic data-driven testing.  
- Integrated **OAuth2 authentication** and **Bearer tokens** for secure API testing.  
- Generated **HTML reports** to share execution results and track failures.  

## 📊 Test Execution Summary (via Newman)  
- **Collection**: `REST_API_Testing_Project`  
- **Environment**: `Production`
- **Total Requests**: 35  
- **Total Assertions**: 160 (✔ Passed: 142, ❌ Failed: 18)  
- **Iterations**: 1  
- **Average Response Time**: ~511 ms  
- **Total Run Duration**: 21s  
- **Data Received**: 169 KB  

## 📂 Postman Collection Structure  
```
├── REST_API_Testing_Project
│   ├── FakeREST
│   │   ├── Activities
│   │   │   ├── GET listActivities
│   │   │   ├── POST createActivity
│   │   │   ├── GET seePostedActivity
│   │   │   ├── PUT updateActivityWhole
│   │   │   ├── DEL removeActivity
│   │   ├── Authors
│   │   │   ├── GET listAuthors
│   │   │   ├── POST createAuthor
│   │   │   ├── GET searchByIdBook
│   │   │   ├── GET searchByAuthorId
│   │   │   ├── PUT updateAuthorById
│   │   │   ├── DEL removeAuthorById
│   ├── Reqres
│   │   ├── Users
│   │   │   ├── GET listUsers
│   │   │   ├── GET singleUser
│   │   │   ├── GET singleUserNotFound
│   │   │   ├── POST createUser
│   │   │   ├── PUT updateUserPut
│   │   │   ├── PATCH updateUserPartially
│   │   │   ├── DEL deleteUser
│   │   │   ├── GET delayedResponse
│   │   ├── Resources
│   │   │   ├── GET listResource
│   │   │   ├── GET listSingleResource
│   │   │   ├── GET listSingleResourceNotFound
│   │   ├── Login_Register
│   │   │   ├── POST registerSuccessful
│   │   │   ├── POST registerUnsuccessful
│   │   │   ├── POST loginSuccessful
│   │   │   ├── POST loginUnsuccessful
│   ├── PetStore
│   │   ├── Pet
│   │   │   ├── POST addNewPet
│   │   │   ├── GET getPetByID
│   │   │   ├── PUT updateExistingPet
│   │   │   ├── POST updateWithFormData
│   │   │   ├── POST uploadImage
│   │   │   ├── GET findPetByStatus
│   │   │   ├── DEL deletePet
│   ├── GithubREST_PAT
│   │   ├── GET usingBearerToken
│   │   ├── GET usingOAuth2.0
```

## 🚀 How to Run Tests 

### 1. Clone the repository
```bash
git clone https://github.com/AbirBony21/REST-API-Testing.git
cd trytestingthis-cypress-automation
```
### 2. Import the following collection and environment files in Postman and run requests
`REST_API_Testing_Project.postman_collection.json`
`Production.postman_environment.json`

### OR
### Install Newman and HTML Reporter
```bash
npm install -g newman
npm install -g newman-reporter-htmlextra
```
### Generate HTML Report
```bash
newman run REST_API_Testing_Project.postman_collection.json -e Production.postman_environment.json -r htmlextra --reporter-htmlextra-export report.html
```

## 📋 Sample Test Coverage  
- **CRUD Operations** (GET, POST, PUT, PATCH, DELETE)  
- **Negative Testing** (invalid inputs, missing IDs, invalid tokens)  
- **Response Time Validations** (< 500ms, < 1000ms etc.)  
- **Authentication** (OAuth2 & Bearer Token handling)  
- **Data-driven Tests** (randomized request payloads, dynamic environment variables)  

## 🏆 Key Outcomes  
- Successfully performed both **manual and automated REST API testing**.  
- Validated multiple public APIs across diverse scenarios.  
- Automated execution pipeline using **Postman + Newman + HTML reports**.  


# HAPPY TESTING !!! 🔍🐞

