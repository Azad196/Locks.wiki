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


This above lock is row level lock.


Now, user have commited.

<img width="331" height="156" alt="image" src="https://github.com/user-attachments/assets/3a35e9a3-7e81-4814-8b51-220ccf9c9d41" />


Then SHA_10 user's query automatically got updated.

<img width="693" height="145" alt="image" src="https://github.com/user-attachments/assets/5acf36b8-8dc6-409e-b689-b1ef6685648b" />


It is again in row level lock, by SHA_11.


Once SHA_11 user committed/rollbacked then the lock is removed.


Now, we will check for "Dead Lock"

We have a new table T1 in Scott user.

For that table all necessary privileges are provided.

SHA_10 is updating some changes on t1, and the row got locked.

<img width="672" height="137" alt="image" src="https://github.com/user-attachments/assets/d8537a57-b5cd-47fa-a943-f8271e971240" />


On same table but on different row, SHA_11 is making some changes, which make that row locked.

<img width="765" height="147" alt="image" src="https://github.com/user-attachments/assets/d1c593e3-d0d8-46a5-8382-cfd7d371cc1a" />


SHA_10 is now wanted to make changes on the row which was updated by SHA_11(which is not yet committed).
This is in que.

<img width="672" height="111" alt="image" src="https://github.com/user-attachments/assets/c16e9230-131c-4396-8fdd-bac6314d33c9" />


SHA_11 also want to make changes on the row which was updated initially by SHA_10(which is not yet committed)
This will also be in que.

<img width="743" height="123" alt="image" src="https://github.com/user-attachments/assets/afbe7e37-e135-457f-9ee6-aa47276c4800" />


However, when this situatiobn happen, Deadlock will occur with ORA60 error.
This will be take care by Oracle automatically.

<img width="751" height="230" alt="image" src="https://github.com/user-attachments/assets/7ebf8bca-37c6-4659-a056-d705c6840f53" />


We can also able to check this log in Server in location 
$ cd u01/app/oracle/diag/rdbms/prod/prod/trace

<img width="1907" height="385" alt="image" src="https://github.com/user-attachments/assets/37e082c2-497e-4f9a-85ce-4675447e0cca" />


To identify, which session is creating the lock
<img width="1422" height="390" alt="image" src="https://github.com/user-attachments/assets/d9fb8a1b-eb03-4e08-82f0-9dc5ab9a0276" />

<img width="1473" height="191" alt="image" src="https://github.com/user-attachments/assets/26755bc6-3ecf-4c51-91bd-1775ec2a1a8e" />
