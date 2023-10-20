### NoSQL FireStore Database Structure
![Untitled Diagram drawio (2)](https://github.com/ecg180001/CS4389_Group_Project_Online_Banking/assets/55713679/76058cbe-9d13-4617-b036-5def84ccf790)

- Users is the main collection
    - User_id is a subcollection under User
        - Accounts is a subcollection under User_id
            - Account_id is a subcollection under Accounts
                - Transactions is a subcollection under Account
                    - Transaction_id is a subcollection under Transactions

The primary use of the database is to store data in an object-oriented structure. Additionally, the use of Firestore and a NoSQL structure allows for the writing of security rules so that unauthorized users cannot access data that does not belong to their account. Additionally, this prevents the development team from gaining user information.