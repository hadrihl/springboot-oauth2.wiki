Welcome to the springboot-oauth2 wiki!

## 1. Create New Spring Boot project

Create a new Spring Boot project: To create a new Spring Boot project, go to start.spring.io and generate a new project using your preferred build system and dependencies. Make sure to include the following dependencies: Spring Web, Spring Security OAuth2 Client, and Thymeleaf (optional).

## 2. Configure Google Oauth Credentiais

Configure Google OAuth credentials: Go to the Google Cloud Console ("console.developers.google.com") and create a new project. Then, navigate to the Credentials page and create a new OAuth 2.0 client ID. Select "Web Application" as the application type, add the authorized redirect URIs (e.g., "http://localhost:8080/login/oauth2/code/google"), and download the client ID and client secret.
