### Links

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

#### Summary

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

These requests are handled by four controllers: **QuestionsBankController, QuizController, SubjectController, and UserQuizScoreController**

Endpoints and methods are mapped out below.

[Back to top](#links)

### QuestionsBankController

#### Endpoints
VERB | URL | USE
--- | --- | ---
POST | /question/admin/add | inserting a question
POST | /question/admin/delete | delete a question
POST | /question/admin/addall | inserting all questions into a quiz
POST | /question/forward | calculating correct points
POST | /question/questions | finding questions by the quiz id
POST | /question/admin/questions | (admin is) finding questions by quiz id

#### Methods

```java
public QuestionsBank insertQuestion (@RequestBody QuestionsBank qb)
```

> (admin) saves a question to a quiz in the database

```java
public List<String> deleteQuestion (@RequestBody QuestionsBank qb)
```

> (admin) removes a question from a quiz in the database

```java
public List<QuestionsBank> insertAllQuestions (@RequestBody List<QuestionsBank> qbList)
```

> (admin) saves multiple questions to one or more quizzes in the database

``` java
public Result calculatePoints (@RequestBody List<Question> qList)
```

> calculates score based on number of correct answers

```java
public List<Question> getQuestionsByQuizId (@RequestBody QuestionsBank qb)
```

> retrieves questions based on their ID

```java
public List<QuestionsBank> getQuestionsByQuizIdAdmin (@RequestBody QuestionsBank qb)
```

> (admin) retrieves questions based on ID provided in the frontend.

[Back to top](#links)

### QuizController

#### Endpoints
VERB | URL | USE
--- | --- | ---
POST | /quiz/admin/add | inserting a quiz
POST | /quiz/obtain/id | finding a quiz by the quiz id
POST | /quiz/obtain/subject | finding a list of quizzes by subject id
GET | /quiz/obtain/all | getting a list of all quizzes

#### Methods

```java
public Quiz insertQuiz (@RequestBody Quiz q)
```

> saves a quiz to the database

``` java
public Quiz findQuizById (@RequestBody Quiz q)
```

> retrieves quiz based on its ID number

``` java
public List<Quiz> findQuizBySubjectId (@RequestBody Quiz q)
```

> retrieves quiz based on its subject ID

``` java
public List<Quiz> getAllQuizzes()
```

> retrieves all quizzes

[Back to top](#links)

### SubjectController

#### Endpoints

VERB | URL | USE
--- | --- | ---
GET | /subject/obtain/all | getting a list of all subjects
POST | /subject/admin/add | inserting a subject


#### Methods

``` java
public List<Subject> getAllSubjects()
```

> retrieves all subjects from the database

``` java
public String insertSubject (@RequestBody Subject s)
```

> saves a subject to the database

### UserQuizScoreController

#### Endpoints
VERB | URL | USE
--- | --- | ---
POST | /userscore/obtain/taken | getting a list of long number for taken quizzes
PUT | /userscore/quizzes | updates quiz attempts by the quiz id

#### Methods

```java
public List<Long> getTakenQuiz (@RequestBody UserQuizScore uqs)
```

> returns ID numbers of quizzes taken by a user based on their email

``` java
public UserQuizScore updateQuizAttempt (@RequestBody Quiz quiz)
```

> saves updated quiz attempt(s) to the database

### Entity Relational Diagram

<img src="https://raw.githubusercontent.com/revaturelabs/rss-documentation/master/diagrams/evaluation_erd.png"/>

[Back to top](#links)
