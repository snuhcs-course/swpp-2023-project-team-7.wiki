## Document Revision History

| version | date | message |
|---|---|---|
| 1.0 | 2023-10-08 | initial |
| 1.1 | 2023-10-12 | update API scheme |
| 1.2 | 2023-11-01 | update project name |
| 1.3 | 2023-11-01 | update DB diagram |
| 1.4 | 2023-11-24 | update frontend class diagram |
| 1.5 | 2023-12-03 | update system architecture, frontend class diagram |
| 1.6 | 2023-12-010 | update backend class diagram, DB scheme |

## System Design

### System Architecture

![system_architecture](https://github.com/snuhcs-course/swpp-2023-project-team-7/assets/21020604/0e1b5053-3653-43e4-a104-73ab29c66a26)

- Frontend
    - Jetpack Compose with Retrofit, Room and Hilt
- Backend
    - FastAPI and MySQL
- AI Server
    - OpenAPI GPT API

#### Functionality and Requirements

1. Basic Viewer
    - works like a standard e-book reader with page animation
    - saves reading progress in server
    - users can upload their own txt file
2. Summary Page
    - utilize LLM
    - shows summary about the past story
3. Quiz Page
    - to test the comprehension of the reader
    - provides the correct answer
4. Personal Pages
    - Sign in, Sign out
    - Setting: Font, Line weight, etc.

### Class Diagrams and Data Models

#### Frontend

![frontend_class_diagram](https://github.com/snuhcs-course/swpp-2023-project-team-7/assets/21020604/76b84fae-98ed-45f4-9e94-235f462c71c8)

#### Backend

![Backend_Class_Diagram drawio_(1)](https://github.com/snuhcs-course/swpp-2023-project-team-7/assets/66914992/3add6cb5-d587-4014-a2df-75862cf0b6bf)

#### DB Scheme

![SHA-Reader DB Diadata_image_svg+xml;base64,PHN2ZyB3aWR0aD0iMjgiIGhlaWdodD0iMjgiIHZpZXdCb3g9IjAgMCAxNTUgMTU1IiBmaWxsPSJub25lIiB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHhtbG5zOnhsaW5rPSJodHRwOi8vd3d3LnczLm9 (1)](https://github.com/snuhcs-course/swpp-2023-project-team-7/assets/21020604/7d5db163-0c19-49b1-a5ca-94b9fed0852b)


### Implementation Details

#### Frontend

- Book List Page (main page)
    - Navigate to book viewer
    - Add new book
- Book Viewer Page
    - Page control
    - Overlay: Book Title, Progress, AI Buttons
- Summary Page
    - Summary streaming
- Quiz Page
    - Taking Quiz
    - Swipeable blind for answer
    - button to navigate next / prev quiz
- Settings
    - Account Managing
    - Viewer Settings
- Onboarding Page
    - Description of our app

#### Backend & AI Server

[API Docs](https://swpp.scripter36.com/docs)

- User
    - /signin
        - Endpoint for sign in
        - Method: POST
        - Request:
            
            ```javascript
            {
                "email": "user email",
                "password": "user password",
            }
            ```
            
        - Response:
            - Success:
                
                ```javascript
                // 200 OK
                {}
                ```
                
            - Failure:
                
                ```javascript
                // 400 Bad Request
                {
                    "reason": "Fail reason"
                }
                ```
                
    - /signup
        - Endpoint for sign up
        - Method: POST
        - Request:
            
            ```javascript
            {
                "email": "user email",
                "username": "user name",
                "password": "user password",
            }
            ```
            
        - Response:
            - Success:
                
                ```javascript
                // 201 Created
                {}
                ```
                
            - Failure:
                
                ```javascript
                // 400 Bad Request
                {
                    "reason": "Fail reason"
                }
                ```
                
    - /verify
        - Endpoint to do email verification
        - Method: POST
        - Request:
            
            ```javascript
            {
                "email": "user email",
                "code": "verification code",
            }
            ```
            
        - Response:
            - Success:
                
                ```javascript
                // 200 OK
                {}
                ```
                
            - Failure:
                
                ```javascript
                // 400 Bad Request
                {
                    "reason": "Fail reason"
                }
                ```
                
    - /resetpassword
        - Endpoint to request password reset in forgot password page
        - Method: POST
        - Request:
            
            ```javascript
            {
                "email": "user email"
            }
            ```
            
        - Response:
            - Success:
                
                ```javascript
                // 200 OK
                {}
                ```
                
            - Failure:
                
                ```javascript
                // 400 Bad Request
                {
                    "reason": "Fail reason"
                }
                ```
                
    - /password
        - Endpoint to re-verify password
        - Method: POST
        - Request:
            
            ```javascript
            {
                "password": "user password",
            }
            ```
            
        - Response:
            - Success:
                
                ```javascript
                // 200 OK
                {}
                ```
                
            - Failure:
                
                ```javascript
                // 400 Bad Request
                {
                    "reason": "Fail reason"
                }
                ```
                
    - /password
        - Endpoint to change password
        - Method: PUT
        - Request:
            
            ```javascript
            {
                "password": "new password",
            }
            ```
            
        - Response:
            - Success:
                
                ```javascript
                // 200 OK
                {}
                ```
                
            - Failure:
                
                ```javascript
                // 400 Bad Request
                {
                    "reason": "Fail reason"
                }
                ```
                
    - /info
        - Endpoint to fetch user info
        - Method: GET
        - Request:
            
            ```javascript
            {}
            ```
            
        - Response:
            - Success:
                
                ```javascript
                // 200 OK
                {
                    "email": "user email",
                    "username": "user name",
                    "profile_image": "user profile image url"
                }
                ```
                
            - Failure:
                
                ```javascript
                // 400 Bad Request
                {
                    "reason": "Fail reason"
                }
                ```
                
- Book
    - /book/{book_id}
        - Endpoint to load a book
        - Method: GET
        - Request:
            
            ```javascript
            {}
            ```
            
        - Response:
            - Success:
                
                ```javascript
                // 200 OK
                {
                    "title": "book title",
                    "author": "book author",
                    "cover_image": "book cover image url (optional)",
                    "content": "..."
                }
                ```
                
            - Failure:
                
                ```javascript
                // 404 Not Found
                // or 401 Unauthorized
                ```
                
    - /books
        - Endpoint to load list of books
        - Method: GET
        - Request:
            
            ```javascript
            {}
            ```
            
        - Response:
            - Success:
                
                ```javascript
                // 200 OK
                [{
                    "title": "book title",
                    "author": "book author",
                    "cover_image": "book cover image url (optional)"
                }]
                ```
                
            - Failure:
                
                ```javascript
                // 401 Unauthorized
                ```

    - /book/{book_id}/progress
        - Endpoint to update book progress (on Activity `onPaused`, or viewer closed)
        - Method: POST
        - Request:
            
            ```javascript
            {
                "book_id": "book id",
                "progress": 0.85 // progress in 0~1
            }
            ```
            
        - Response:
            - Success:
                
                ```javascript
                // 200 OK
                {}
                ```
                
            - Failure:
                
                ```javascript
                // 404 Not Found
                // or 401 Unauthorized
                ```

    - /book/add
        - Endpoint to add a new book
        - Method: POST
        - Request:
            
            ```javascript
            {
                "id": "book id",
                "title": "book title",
                "author": "book author",
                "cover_image": "book cover image url (optional)"
            }
            ```
            
        - Response:
            - Success:
                
                ```javascript
                // 200 OK
                {}
                ```
                
            - Failure:
                
                ```javascript
                // 404 Not Found
                // or 401 Unauthorized
                ```

    - /book/image/upload
        - Endpoint to upload book cover image
        - Method: POST
        - Request: `file = [image_file]` (multipart/form-data)
            
        - Response:
            - Success:
                
                ```javascript
                // 200 OK
                {
                    "url": "uploaded image url"
                }
                ```
                
            - Failure:
                
                ```javascript
                // 400 Bad Request
                // 401 Unauthorized
                ```
                
    - /book/image/{image_id}
        - Endpoint to load book image
        - Method: GET
        - Request:
            
            ```javascript
            {}
            ```
            
        - Response:
            - Success: image file
                
            - Failure:
                
                ```javascript
                // 404 Not Found
                // 401 Unauthorized
                ```
                
- AI
    - /summary
        - Endpoint to generate a summary
        - Method: GET
        - Request:
            
            ```javascript
            {
                "book_id": "book id",
                "progress": 0.85 // progress in 0~1
            }
            ```
            
        - Response:
            - Success:
                
                ```javascript
                // 200 OK
                {
                    "summary_content": "Summary of depicted range",
                }
                ```
                
            - Failure:
                
                ```javascript
                // 400 Bad Request: book id not found, progress invalid
                // or 401 Unauthorized: not signed in
                ```
                
    - /quiz
        - Endpoint to generate a quiz
        - Method: GET
        - Request:
            
            ```javascript
            {
                "book_id": "book id",
                "progress": 0.85 // progress in 0~1
            }
            ```
            
        - Response:
            - Success:
                
                ```javascript
                // 200 OK
                {
                    "quiz_list": [{"id": "quiz id", "question": "question 1", "answer": "answer 1"}, ...]
                }
                ```
                
            - Failure:
                
                ```javascript
                // 400 Bad Request: book id not found, progress invalid
                // or 401 Unauthorized: not signed in
                ```
                
    - /quiz/report
        - Endpoint to report a quiz
        - Method: POST
        - Request:
            
            ```javascript
            {
                "quiz_id": "quiz id",
                "reason": "report reason"
            }
            ```
            
        - Response:
            - Success:
                
                ```javascript
                // 200 OK
                {}
                ```
                
            - Failure:
                
                ```javascript
                // 400 Bad Request: quiz id not found
                // or 401 Unauthorized: not signed in
                ```
                

## Testing Plan

### Unit Testing & Integration Testing

- Test Driven Development w/ Unit Tests.
    - Coverage Goal: 80%
- Framework:
    - Android: JUnit, Espresso
    - Backend + AI: Pytest

### Acceptance Testing

1. As an infrequent reader, I want to read a summary of the content in the book up to the part I read, so that I can recall what I read last time.
    - User Acceptance Criteria
        - (Given) The user already logged-in, have some books in “My Library”, and have read some parts of the book.
        - (When) the user asks for the summary of the book.
        - (Then) the summary is generated for the user.
2. As a user trying to learn English, I want to take a quiz on what I've read, so that I can check if I remember the content in the book and make sure I’ve read it correctly.
    - User Acceptance Criteria
        - (Given) The user already logged-in, have some books in “My Library”, and have read some parts of the book.
        - (When) the user asks for the quiz.
        - (Then) the quiz is generated for the user.
3. As an e-book owner, I want to upload my e-book to the application, so that I can read it with the application.
    - User Acceptance Criteria
        - (Given) The user already logged-in and have an e-book(.txt file) in the mobile phone.
        - (When) the user uploads the txt file.
        - (Then) application shows his or her own e-book on the “My Library” page.
4. As a reader with poor vision, I want to dynamically change the font size, so that I can make it easier to read.
    - User Acceptance Criteria
        - (Given) a reader with bad eyesight that wishes to read their text file in a certain font with a larger text size,
        - (When) the user clicks setting button and changes the font size
        - (Then) the book is shown with larger font
5. As a reader on public transport, I want to read an e-book on an application, so that I can read books on the go.
    - User Acceptance Criteria
        - (Given) The user already logged-in, have some books in “My Library”
        - (When) the user opens a book
        - (Then) book is shown without missing pages or rendering issues.