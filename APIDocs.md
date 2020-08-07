# API Documentation

## APIs for both students and instructors

### GET /api/course

Get the course information, the list of slides of the course and list of instructors

Request query:

-   id: object ID of a course

Response JSON:

-   name: course name
-   instructors
-   slides: array of slides
    -   id: id of a slide
    -   filename

### GET /api/slideInfo

Get information of a slide, e.g. total number of pages, filename, title, etc.

Request query:

-   slideID: object ID of a slide

Response JSON:

-   filename
-   pageTotal: number of pages
-   title: a short description
-   anonymity: anonymity level of a slide
-   loginUser: the user ID who requested this API, undefined if not logged in
-   username: if logged in, return a short name of the user given by the login system
-   isInstructor: if the user who requested this API is an instructor who teaches this course
-   drawable: if this slide allows drawing when asking an question

### GET /api/slideImg

Get the image of one page of a slide.
Login required if the anonymity level is not "anyone".

Request query:

-   slideID: object ID of a slide
-   pageNum: integer range from from 1 to pageTotal (inclusive)

Response: an image file

### GET /api/slideAudio

Get audio of one page of slide.
Login required if the anonymity level is not "anyone".

Request query:

-   slideID: object ID of a slide
-   pageNum: integer range from from 1 to pageTotal (inclusive)

Response: an audio file

### GET /api/hasAudio

Get if the page has an audio attached

Request query:

-   slideID: object ID of a slide
-   pageNum: integer range from from 1 to pageTotal (inclusive)

Response JSON:

-   audio: true if there is, otherwise false

### GET /api/downloadPdf

Download a PDF file.
Login required if the anonymity level is not "anyone".

Request query:

-   slideID: object ID of a slide

Response: a PDF file

### GET /api/questions

Get the question list of a page of a slide.
Login required if the anonymity level is not "anyone".

Request query:

-   slideID: object ID of a slide
-   pageNum: integer range from from 1 to pageTotal (inclusive)

Response JSON:

-   Array of question objects, sorted in creation order, for each question object:
    -   status: 'solved' or 'unsolved'
    -   time: time when the question is last update, in milliseconds since the epoch
    -   title: title of a question
    -   user: user who created this question
    -   id: id of the question
    -   create: time when the question is first created, in milliseconds since the epoch

### GET /api/chat

Get chats under a question.
Login required if the anonymity level is not "anyone".

Request query:

-   slideID: object ID of a slide
-   pageNum: integer range from from 1 to pageTotal (inclusive)
-   qid: question index, integer range from from 0 to questions.length (exclusive)

Response JSON:

-   title: the title of the question
-   drawing: the drawing attached to the question
-   chats: an array of chat object, sorted in time order, for each object:
    -   time: time when the chat is posted, in milliseconds since the epoch
    -   body: chat message
    -   user
    -   likes: an array of user who liked this message
    -   endorsement: if an instructor endorsed this message

### POST /api/addQuestion

Post a new question.
Login required if the anonymity level is not "anyone".

Request body:

-   sid: slide id
-   pageNum: page number
-   title: question title, cannot be an empty string
-   body(optional): question body
-   user: userID
-   drawing(optional): the drawing for the question

Response: status code only

### POST /api/addChat

Post a new response to a question.
Login required if the anonymity level is not "anyone".

Request body:

-   sid: slide id
-   qid: question index, integer range from from 0 to questions.length (exclusive)
-   pageNum: page number
-   body: message body
-   user: userID

Response: status code only

### POST /api/like

Like a response of a question.
Login required if the anonymity level is not "anyone".
If anonymity level is "anyone", users can like a chat an arbitrary number of times; otherwise, if an user already liked a chat, the next request will unlike it.

Request body:

-   sid: slide id
-   qid: question index
-   cid: chat index
-   pageNum: page number
-   user: userID

Response: status code only
