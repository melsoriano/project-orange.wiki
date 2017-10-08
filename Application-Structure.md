![](http://i65.tinypic.com/15i2pmq.png)

## Recording Input Flow:
1. User records voice
2. Recording sent to Server
3. Server sends recorded input to Watson's Speech to Text API
4. Watson sends data to Server
5. Server sends data to the User for review
6. After review, confirmed text input is sent to Server
7. Server sends the User input to Watson's Natural Language Processor API
8. Watson sends analyzed data back to the Server
9. Server sends data to Database
10. Server sends data visualization to User

## Text Input Flow:
1. User inputs text
2. Text sent to Server
3. Server sends to Watson's Natural Language Processor API.
4. Watson sends analyzed data back to Server 
5. Server sends data to Database
6. Server sends data visualization to User