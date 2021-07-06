# Links

* [Summary](#summary)
* [QuestionsBankController](#QuestionsBankController)
  * [Endpoints](#endpoints)
  * [Methods](#methods)
* [QuizController](#QuizController)
  * [Endpoints](#endpoints-1)
  * [Methods](#methods-1)
* [SubjectController](#SubjectController)
  * [Endpoints](#endpoints-2)
  * [Methods](#methods-2)
* [UserQuizScoreController](#UserQuizScoreController)
  * [Endpoints](#endpoints-2)
  * [Methods](#methods-2)
* [Entity Relational Diagram](#entity-relational-diagram)

## Summary

The evaluation microservice handles:
- question creation
- question deletion
- insertion of questions into quiz
- point calculation
- retrieval of questions by id
- retrieval of questions by admin
- quiz creation
- retrieval of quiz by id
- retrieval of quizzes by subject id
- retrieval of all quizzes
- retrieval of all subjects
- subject creation
- retrieval of list of quizzes taken
- updates of quiz attempts by quiz id

These requests are handled by four controllers: `QuestionsBankController`, `QuizController`, `SubjectController`, and `UserQuizScoreController`

Endpoints and methods are mapped out below.

[Back to top](#links)

# QuestionsBankController

## Endpoints
VERB | URL | USE
--- | --- | ---
POST | /question/admin/add | inserting a question
POST | /question/admin/delete | delete a question
POST | /question/admin/addall | inserting all questions into a quiz
POST | /question/forward | calculating correct points
POST | /question/questions | finding questions by the quiz id
POST | /question/admin/questions | (admin is) finding questions by quiz id

## Methods

### Add question to quiz (admin-only)

```java
public QuestionsBank insertQuestion (@RequestBody QuestionsBank qb)
```

(admin) saves a question to a quiz in the database

### Delete question from quiz (admin-only)

```java
public List<StringdeleteQuestion (@RequestBody QuestionsBank qb)
```

(admin) removes a question from a quiz in the database

### Add multiple questions to one or more quizzes (admin-only)

```java
public List<QuestionsBankinsertAllQuestions (@RequestBody List<QuestionsBankqbList)
```

(admin) saves multiple questions to one or more quizzes in the database

### Calculate score

``` java
public Result calculatePoints (@RequestBody List<QuestionqList)
```

calculates score based on number of correct answers

### Find all questions by quiz ID

```java
public List<QuestiongetQuestionsByQuizId (@RequestBody QuestionsBank qb)
```

retrieves questions based on their ID

### Find all questions by quiz ID (admin-only)

```java
public List<QuestionsBankgetQuestionsByQuizIdAdmin (@RequestBody QuestionsBank qb)
```

(admin) retrieves questions based on ID provided in the frontend.

[Back to top](#links)

# QuizController

## Endpoints
VERB | URL | USE
--- | --- | ---
POST | /quiz/admin/add | inserting a quiz
POST | /quiz/obtain/id | finding a quiz by the quiz id
POST | /quiz/obtain/subject | finding a list of quizzes by subject id
GET | /quiz/obtain/all | getting a list of all quizzes

## Methods

### Add new quiz

```java
public Quiz insertQuiz (@RequestBody Quiz q)
```

saves a quiz to the database

### Find quiz by ID

``` java
public Quiz findQuizById (@RequestBody Quiz q)
```

retrieves quiz based on its ID number

### Find quiz by subject ID

``` java
public List<QuizfindQuizBySubjectId (@RequestBody Quiz q)
```

retrieves quiz based on its subject ID

### Find all quizzes

``` java
public List<QuizgetAllQuizzes()
```

retrieves all quizzes

[Back to top](#links)

# SubjectController

## Endpoints

VERB | URL | USE
--- | --- | ---
GET | /subject/obtain/all | getting a list of all subjects
POST | /subject/admin/add | inserting a subject


## Methods

### Find all subjects

``` java
public List<SubjectgetAllSubjects()
```

retrieves all subjects from the database

### Add new subject

``` java
public String insertSubject (@RequestBody Subject s)
```

saves a subject to the database

# UserQuizScoreController

## Endpoints
VERB | URL | USE
--- | --- | ---
POST | /userscore/obtain/taken | getting a list of long number for taken quizzes
PUT | /userscore/quizzes | updates quiz attempts by the quiz id

## Methods

### Find all quizzes taken by user based on user's email

```java
public List<LonggetTakenQuiz (@RequestBody UserQuizScore uqs)
```

returns ID numbers of quizzes taken by a user based on their email

### Update quiz attempts

``` java
public UserQuizScore updateQuizAttempt (@RequestBody Quiz quiz)
```

saves updated quiz attempt(s) to the database

# Entity Relational Diagram

<img src="https://raw.githubusercontent.com/revaturelabs/rss-documentation/master/diagrams/evaluation_erd.png"/>

[Back to top](#links)
