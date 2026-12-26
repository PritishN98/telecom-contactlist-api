# Telecom Contact List API Automation

Automated REST API test suite for the [Thinking Tester Contact List](https://thinking-tester-contact-list.herokuapp.com/) application. It covers user authentication and contact CRUD workflows using RestAssured and TestNG, alongside a Postman collection with Chai assertions.

## Tech Stack

- Java 17
- RestAssured 5 and Jackson Databind
- TestNG and Maven
- ExtentReports 5
- Postman / Newman (Chai assertions)

## Project Structure

- [pom.xml](pom.xml) - Maven dependencies and Surefire configuration
- [testng.xml](testng.xml) - TestNG suite configuration
- [src/main/java/com/telecom/api/endpoints/](src/main/java/com/telecom/api/endpoints) - `Routes`, `UserEndpoints`, and `ContactEndpoints`
- [src/main/java/com/telecom/api/payload/](src/main/java/com/telecom/api/payload) - `User` and `Contact` POJOs
- [src/main/java/com/telecom/api/utilities/](src/main/java/com/telecom/api/utilities) - `ConfigReader` and `ExtentManager`
- [src/test/java/com/telecom/api/tests/EndToEndWorkflowTest.java](src/test/java/com/telecom/api/tests/EndToEndWorkflowTest.java) - 10-step sequential lifecycle flow
- [src/test/java/com/telecom/api/tests/UserTests.java](src/test/java/com/telecom/api/tests/UserTests.java) - User endpoint and negative tests
- [src/test/java/com/telecom/api/tests/ContactTests.java](src/test/java/com/telecom/api/tests/ContactTests.java) - Contact CRUD and validation tests
- [src/test/java/com/telecom/api/listeners/TestListener.java](src/test/java/com/telecom/api/listeners/TestListener.java) - ExtentReports listener
- [src/test/resources/config.properties](src/test/resources/config.properties) - Base URL configuration
- [postman/](postman) - [Collection](postman/Telecom_Contact_List_API.postman_collection.json) and [Environment](postman/Telecom_API_Environment.postman_environment.json)

## Scenarios Covered

1. Create a user (`POST /users`) and capture the auth token
2. Fetch and update user profile (`GET /users/me`, `PATCH /users/me`)
3. Log in with updated credentials (`POST /users/login`) and negative auth checks
4. Add, list, and fetch contacts (`POST /contacts`, `GET /contacts`, `GET /contacts/{id}`)
5. Full and partial contact updates (`PUT /contacts/{id}`, `PATCH /contacts/{id}`)
6. Log out and verify token invalidation (`POST /users/logout`)

## Running the Tests

```bash
git clone https://github.com/PritishN98/telecom-contactlist-api.git
cd telecom-contactlist-api
mvn test
```

Reports are generated in `TestReport/` (ExtentReports HTML) and `test-output/` (TestNG).

To run the Postman suite via Newman:

```bash
newman run postman/Telecom_Contact_List_API.postman_collection.json -e postman/Telecom_API_Environment.postman_environment.json
```
