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

#### Summary

The evaluation microservice handles:
**EDIT THESE, THEY ARE CURRENTLY FROM THE ACCOUNT SERVICES**
- user creation
- user information updates
- user authentication
- retrieving user information
- user account creation
- user account updates
- user account retrieval
- account type creation
- account type updates
- account type retrieval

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
POST | /question/admin/questions | finding questions by quiz id by admin

#### Methods

```java
public QuestionsBankController(QuestionsBankService qbService, UserQuizScoreService uqsService)
```

> INSERT DESCRIPTION HERE.

```java
public QuestionsBank insertQuestion (@RequestBody QuestionsBank qb)
```

> INSERT DESCRIPTION HERE.

```java
public List<String> deleteQuestion (@RequestBody QuestionsBank qb)
```

> INSERT DESCRIPTION HERE.

```java
public List<QuestionsBank> insertAllQuestions (@RequestBody List<QuestionsBank> qbList)
```

> INSERT DESCRIPTION HERE.

``` java
public Result calculatePoints (@RequestBody List<Question> qList)
```

> INSERT DESCRIPTION HERE.

```java
public List<Question> getQuestionsByQuizId (@RequestBody QuestionsBank qb)
```

> INSERT DESCRIPTION HERE.

```java
public List<QuestionsBank> getQuestionsByQuizIdAdmin (@RequestBody QuestionsBank qb)
```

> INSERT DESCRIPTION HERE.

[Back to top](#links)

### QuizController

#### Endpoints
VERB | URL | USE
--- | --- | ---
PUT | /account/points | save new point total to db
PUT | /account/points/a | add to account's points
POST | /account/new | saves the new account
POST | /account/account | find account by id
POST | /account/accounts | find accounts by user id

#### Methods

```java
public void updatePoints(@RequestBody Account acc)
```

> Takes in the new account point total and saves it to database

``` java
public void addPoints(@RequestBody Account acc)
```

> Will take the new points and add them to the account point total

``` java
public Account addAccount(@RequestBody Account acc)
```

> Takes in the new account and adds it to the database

``` java
public Account getAccountById(@RequestBody Account acc)
```

> Will return the account, from the database, by the id

``` java
public List<Account> findAccountByUserId(@RequestBody User acc)
```

> Will return accounts related to the user id and return a list

[Back to top](#links)

### SubjectController

#### Endpoints

VERB | URL | USE
--- | --- | ---
POST | /acctype/type | admins can add account types to the database
GET | /acctype/all | returns all account types
PUT | /acctype/type/u | updates a current account type


#### Methods

``` java
public AccountType addAccountType(@RequestBody AccountType accType)
```

> As an admin can add account types to the database

``` java
public List<AccountType> getAllAccountType()
```

> Will pull all of the account types and return a list

``` java
public void updateAccountType(@RequestBody AccountType accType)
```

> Will update a current account type(for spelling errors, ect)

[Back to top](#links)

### UserQuizScoreController

#### Endpoints
VERB | URL | USE
--- | --- | ---
PUT | /account/points | save new point total to db
PUT | /account/points/a | add to account's points
POST | /account/new | saves the new account
POST | /account/account | find account by id
POST | /account/accounts | find accounts by user id

#### Methods

```java
public void updatePoints(@RequestBody Account acc)
```

> Takes in the new account point total and saves it to database

``` java
public void addPoints(@RequestBody Account acc)
```

> Will take the new points and add them to the account point total

``` java
public Account addAccount(@RequestBody Account acc)
```

> Takes in the new account and adds it to the database

``` java
public Account getAccountById(@RequestBody Account acc)
```

> Will return the account, from the database, by the id

``` java
public List<Account> findAccountByUserId(@RequestBody User acc)
```

> Will return accounts related to the user id and return a list

[Back to top](#links)
