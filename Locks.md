Lets Assume, we having multiple user present in our database.

User 1 : SHA_10
(Grant access of create session, select, insert, update)

User 2 : SHA_11
(Grant access of create session, select, insert, update)


Lets check for row level lock and shared lock.

SHA_10, has performed update query on scott.empt table on one row, but not yet committed.

<img width="782" height="145" alt="image" src="https://github.com/user-attachments/assets/145b6d54-2a7b-4809-8900-45f7837e7cb6" />


Now, SHA_11 trying to make changes on same table and same row.
But it is still in que and not yet updated.

<img width="686" height="122" alt="image" src="https://github.com/user-attachments/assets/dca13a90-a0a3-4006-8c95-356e903b9f06" />
