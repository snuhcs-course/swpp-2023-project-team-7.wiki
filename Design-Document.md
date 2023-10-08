# Design Document

## Design&Planning

### System Architecture

![‎SysArch.‎001.jpeg](Design%20Document%201767f0aa0e734ac3b9f1b3b2ac840ff6/SysArch.001.jpeg)

- Frontend
    - Android(kotlin)
- Backend
    - FastAPI
- AI Server
    - GPT API / Meta LLaMA
    - Transformer

### Functionality and Requirements

1. Basic Viewer
    - work like a standard e-book
    - with page animation
    - saves reading progress
2. Summary Page
    - utilize LLM
    - shows summary about the past story
3. Quiz Page
    - to test the comprehension of the reader
    - provides the correct answer
4. Personal Pages
    - Login, Register
    - Setting: Font, Line weight, etc.

## Class Diagrams and Data Models

### Frontend

![Frontend Class Diagram.drawio.png](Design%20Document%201767f0aa0e734ac3b9f1b3b2ac840ff6/Frontend_Class_Diagram.drawio.png)

### Backend

![Backend Class Diagram.drawio (1).png](Design%20Document%201767f0aa0e734ac3b9f1b3b2ac840ff6/Backend_Class_Diagram.drawio_(1).png)

### DB Scheme

![Untitled](Design%20Document%201767f0aa0e734ac3b9f1b3b2ac840ff6/Untitled.png)

## Implementation Details

### Frontend

- Book List Page (main page)
    - Navigate to book viewer
    - Add new book
- Book Viewer Page
    - Page control
    - Overlay: Book Title, Progress
- Summary Page
    - Button for summary generation
- Quiz Page
    - Button for quiz generation
    - Taking Quiz
    - Button for answer
- My Page
    - Account Managing
- Onboarding Page
    - Description of our app

### Backend & AI Server

- User
    - /signin
        - Endpoint for sign in
        - Method: POST
        - Request:
            
            ```json
            {
            	"email": "user email",
            	"password": "user password",
            }
            ```
            
        - Response:
            - Success:
                
                ```json
                // 200 OK
                {}
                ```
                
            - Failure:
                
                ```json
                // 400 Bad Request
                {
                	"reason": "Fail reason"
                }
                ```
                
    - /signup
        - Endpoint for sign up
        - Method: POST
        - Request:
            
            ```json
            {
            	"email": "user email",
            	"username": "user name",
            	"password": "user password",
            }
            ```
            
        - Response:
            - Success:
                
                ```json
                // 201 Created
                {}
                ```
                
            - Failure:
                
                ```json
                // 400 Bad Request
                {
                	"reason": "Fail reason"
                }
                ```
                
    - /verify
        - Endpoint to do email verification
        - Method: POST
        - Request:
            
            ```json
            {
            	"email": "user email",
            	"code": "verification code",
            }
            ```
            
        - Response:
            - Success:
                
                ```json
                // 200 OK
                {}
                ```
                
            - Failure:
                
                ```json
                // 400 Bad Request
                {
                	"reason": "Fail reason"
                }
                ```
                
    - /resetpassword
        - Endpoint to request password reset in forgot password page
        - Method: POST
        - Request:
            
            ```json
            {
            	"email": "user email"
            }
            ```
            
        - Response:
            - Success:
                
                ```json
                // 200 OK
                {}
                ```
                
            - Failure:
                
                ```json
                // 400 Bad Request
                {
                	"reason": "Fail reason"
                }
                ```
                
    - /password
        - Endpoint to re-verify password
        - Method: POST
        - Request:
            
            ```json
            {
            	"password": "user password",
            }
            ```
            
        - Response:
            - Success:
                
                ```json
                // 200 OK
                {}
                ```
                
            - Failure:
                
                ```json
                // 400 Bad Request
                {
                	"reason": "Fail reason"
                }
                ```
                
    - /password
        - Endpoint to change password
        - Method: PUT
        - Request:
            
            ```json
            {
            	"password": "new password",
            }
            ```
            
        - Response:
            - Success:
                
                ```json
                // 200 OK
                {}
                ```
                
            - Failure:
                
                ```json
                // 400 Bad Request
                {
                	"reason": "Fail reason"
                }
                ```
                
    - /info
        - Endpoint to fetch user info
        - Method: GET
        - Request:
            
            ```json
            {}
            ```
            
        - Response:
            - Success:
                
                ```json
                // 200 OK
                {
                	"email": "user email",
                	"username": "user name",
                	"profile_image": "user profile image url"
                }
                ```
                
            - Failure:
                
                ```json
                // 400 Bad Request
                {
                	"reason": "Fail reason"
                }
                ```
                
- Book
    - /book
        - Endpoint to load a book
        - Method: GET
        - Request:
            
            ```json
            {
            	"book_id": "book id"
            }
            ```
            
        - Response:
            - Success:
                
                ```json
                // 200 OK
                {
                	"title": "book title",
                	"author": "book author",
                	"cover_image": "book cover image url (optional)",
                	"content": "..."
                }
                ```
                
            - Failure:
                
                ```json
                // 404 Not Found
                // or 401 Unauthorized
                ```
                
    - /books
        - Endpoint to load list of books
        - Method: GET
        - Request:
            
            ```json
            {
            	"user_id": "user_id"
            }
            ```
            
        - Response:
            - Success:
                
                ```json
                // 200 OK
                [{
                	"title": "book title",
                	"author": "book author",
                	"cover_image": "book cover image url (optional)"
                }]
                ```
                
            - Failure:
                
                ```json
                // 401 Unauthorized
                ```
                
- AI
    - /summary
        - Endpoint to generate a summary
        - Method: GET
        - Request:
            
            ```json
            {
            	"book_id": "book id",
            	"progress": 0.85 // progress in 0~1
            }
            ```
            
        - Response:
            - Success:
                
                ```jsx
                // 200 OK
                {
                	"summary_content": "Summary of depicted range",
                }
                ```
                
            - Failure:
                
                ```jsx
                // 400 Bad Request: book id not found, progress invalid
                // or 401 Unauthorized: not signed in
                ```
                
    - /quiz
        - Endpoint to generate a quiz
        - Method: GET
        - Request:
            
            ```json
            {
            	"book_id": "book id",
            	"progress": 0.85 // progress in 0~1
            }
            ```
            
        - Response:
            - Success:
                
                ```jsx
                // 200 OK
                {
                	"quiz_list": [{"id": "quiz id", "question": "question 1", "answer": "answer 1"}, ...]
                }
                ```
                
            - Failure:
                
                ```jsx
                // 400 Bad Request: book id not found, progress invalid
                // or 401 Unauthorized: not signed in
                ```
                
    - /quiz/report
        - Endpoint to report a quiz
        - Method: POST
        - Request:
            
            ```json
            {
            	"quiz_id": "quiz id",
            	"reason": "report reason"
            }
            ```
            
        - Response:
            - Success:
                
                ```json
                // 200 OK
                {}
                ```
                
            - Failure:
                
                ```json
                // 400 Bad Request: quiz id not found
                // or 401 Unauthorized: not signed in
                ```
                

## Testing Plan

- Test Driven Development w/ Unit Tests.
    - Coverage Goal: 80%
- Functional Test
- Acceptance & Integration Testing
    - List the 5 user stories.
