## Document Revision History

| version | date | message |
|---|---|---|
| 1.0 | 2023-10-08 | initial |
| 1.1 | 2023-11-09 | update UI Wireframe |
| 1.2 | 2023-11-09 | update user stories |
| 1.3 | 2023-11-14 | update new application name |
| 1.4 | 2023-11-23 | update UI Wireframe |


## Project abstract

**Readability** is an eBook reader application that provide reading assistant services. It is not easy for people to read whole book at once or have perfect understanding on the book they read. Also non-native speakers may suffer from reading English books itself. Using Readability, the BookAssistant application, readers can enhance their understanding and easily recall the story they read. In addition to appealing viewer design for comfortable reading, Readability supports additional **personalized features** that help readers. **1) Summary** is generated up to the page where the reader stopped in their latest reading. It enables readers to read the story continuously and better understand the previous story. **2) Quizzes** are optional feature for those who want to check their understandings. It is generated based on the range the user already read and the answer is also provided. The goal of our service “Readability” is to support English book readers and make more convenient reading environments with these features.

## Customers

### General

Readability targets English book readers who have difficulties in reading or need assistances.

### Specific

Specifically in following cases

1. Non-native speakers who want to read English books more easily
2. People who want to recall the brief summary of contents they’ve been reading
3. People who want to check their understandings

## **Competitive Landscape**

### Competitors : Millie’s library

- Provide services for diverse reading formats
    - chatbook : shows the summary through dialogue with **pre-generated** contents
    - audiobook : sounded by the author or other people)
- Many new books and contents uploaded frequently

### Distinct points

1. Personalized Services
    
    Our services are personalized for each individual readers. The summary is generated not for the whole story but for each user customized range-from designated starting point to the latest page where the user stopped - so that user can recall the recent story easily without any risk for spoilers. Also the quizzes are made considering user’s reading status and the bookmarks they marked. Thus the user can enjoy the services exclusively made and provided for them.
    
2. Versatility
    
    Readability primarily works as an e-book reader, but the services of this application can be utilized in various ways. Basically the summary helps individual readers for enhancing their reading skills. Additionally our services can be used in educational purpose. Teachers or parents can use our application to check children’s understanding through quizzes and encourage learning by gradually increasing the difficulty. Moreover, our summary & quiz can be used in many other fields with less restriction. 
    
3. Easy , Fast Upload
    
    In Readability, it is easy for users to upload new contents they want to read through our viewer. Users can add new book by uploading files without any waiting or complex procedures and features for summary, quiz generation is immediately available since it is automatically generated via LLMs.  
    

---

## Functional Requirements

### **Use Cases**

| Goal | User wants to read an e-book. |
| --- | --- |
| Primary Actor | A person who wants to use an E-Reader from a book as a text file. |
| Scope | E-Book Viewer |
| Level | User |
| Precondition | The user has a book in a text file format and has a Readability account. |
| Success End | The user is able to read their book from start to finish without any missing pages, without font breaking, UI issues, etc. |
| Failure End | The user encounters issues with font and the viewer fails to display several pages. |
| Trigger | The user |
| Main Success Scenario | User can successfully upload their book.
2. The user is able to read the book from start to finish. |

[Use Case Diagram](https://drive.google.com/file/d/1b6CLKOyxtWq8jOwNEY-iPreskFYvwQyp/view?usp=sharing)
<img width="807" alt="Untitled" src="https://github.com/snuhcs-course/swpp-2023-project-team-7/assets/66914992/7326dbfa-601e-4b5a-bb4d-7d412c47f45d">


### **User Stories**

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
5. As a reader using public transport, I want to an application that is convenient to use while maintaining a similar experience to reading from paper.
    - User Acceptance Criteria
        - (Given) that the user has an account and is logged in, with books already uploaded to “My Library”.
        - (When) the reader reopens an unfinished book,
        - (Then) the book is opened from the page where the reader last left off. Through an intuitive overlay, they can quickly navigate through the pages just like with paper books.

---

## Nonfunctional Requirements

- Summary / Quiz Generation Latency:
    - When the user requests a summary / reuses the app after at least a single day, we must be able to provide a stream of the summary within 5 seconds.
- Accessibility:
    - Ease of single-handed use with smooth page transitions.
    - Increase legibility in the context of a typical, modern day  Android smartphone.
- Book access latency:
    - When the user requests to read a book, the book must be  rendered within 1 second.

---

## UI Wireframe

https://www.figma.com/file/VpLmcg6DSI7zAeUitXVikQ/SHA-Reader-UI-Design?type=design&node-id=54496%3A327&mode=design&t=TRKGhEf1leu67oG9-1
<img width="4094" alt="Wireframe" src="https://github.com/snuhcs-course/swpp-2023-project-team-7/assets/21020604/7ed72a4c-d81c-49e1-addd-8a89ac4ef00d">


