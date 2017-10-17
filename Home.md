# Introduction
Welcome to the voting-system wiki!

Voting-system is a project of optical scan voting system. The project is still under development.

# Functionality
* Users are able to upload scanned ballot images to server
* Users are able to conduct OCR to process ballot images, and receive analysed data.
* Administrator are able to assign user scanning tasks.
* Users are able to retrieve image data from server.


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

