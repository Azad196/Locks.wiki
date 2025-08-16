## Lets Assume, we having multiple user present in our database.

## User 1 : SHA_10
## (Grant access of create session, select, insert, update)

## User 2 : SHA_11
## (Grant access of create session, select, insert, update)


## Lets check for row level lock and shared lock.

## SHA_10, has performed update query on scott.empt table on one row, but not yet committed.

<img width="782" height="145" alt="image" src="https://github.com/user-attachments/assets/145b6d54-2a7b-4809-8900-45f7837e7cb6" />



## Now, SHA_11 trying to make changes on same table and same row.
## But it is still in que and not yet updated.

<img width="686" height="122" alt="image" src="https://github.com/user-attachments/assets/dca13a90-a0a3-4006-8c95-356e903b9f06" />


## This above lock is row level lock.


## Now, user have commited.

<img width="331" height="156" alt="image" src="https://github.com/user-attachments/assets/3a35e9a3-7e81-4814-8b51-220ccf9c9d41" />


## Then SHA_10 user's query automatically got updated.

<img width="693" height="145" alt="image" src="https://github.com/user-attachments/assets/5acf36b8-8dc6-409e-b689-b1ef6685648b" />


## It is again in row level lock, by SHA_11.


## Once SHA_11 user committed/rollbacked then the lock is removed.