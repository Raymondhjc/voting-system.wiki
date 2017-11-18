
# Database Structure

Using localhost MySQL server.
Development configuration:
- address: 127.0.0.1:3306
- username: ufse
- password voting-system
- database name: votingsystem

### Table structure
- User credential table: (table name: users)

| username    | passwordHash                                                 | lastSignin          |
| ----------- | ------------------------------------------------------------ | ------------------- |
| theUsername | $2a$14$uASOCpvDtobomLcAt7BozeVIIgmng4WialykjdIVWX3hv8XK0q1Qu | 2017-10-10 21:33:49 |
| ...         | ...                                                          | ...                 |

- User Data table: (table name: userinfo)

| username    | firstname     | lastname     | email          | UFID     | administrator |
| ----------- | ------------- | ------------ | -------------- | -------- | ------------- |
| theUsername | testFirstname | testLastname | test@email.com | 12345678 | false         |
| ...         | ...           | ...          | ...            | ...      | ...           | 

- ElectionInfo Table: (table name: elections)

| electionId  | name            | startDate    | endDate      | status      |
| ----------- | --------------- | ------------ | ------------ | ----------- |
| A123456     | testElectionName| 10/01/2017   | 11/01/2017   | open        |
| ...         | ...             | ...          | ...          | ...         | 

- Question Table: (table name: questions)

| questionId  | electionId      | name         | optionType   |
| ----------- | --------------- | ------------ | ------------ |
| 0000100     | sectionName     | testQName    | single       |
| ...         | ...             | ...          | ...          |

- option Table: (table name: options)

| optionId    | questionId      | label        | 
| ----------- | --------------- | ------------ |
| 0012345     | 0000100         | testOpt      |
| ...         | ...             | ...          |
