# Setting up a new connection, step by step.

1) Use menu action or a shortcut: **"Register connection"**
<img width="701" height="311" alt="image" src="https://github.com/user-attachments/assets/319866c7-263c-4520-9dba-f01d02008c5d" />

2) Select connection type   
Currently, **"Firebird/Interbase"** is the only viable option.

<img src="https://github.com/user-attachments/assets/124346c4-1238-497e-8b5a-81c7ba8d3735" />

3) Define connection details:
- Alias - identifier of currently registered connection
- Database connection string     
>[!NOTE]
>Help <img width="134" height="36" alt="image" src="https://github.com/user-attachments/assets/a217dc09-8112-4d9b-84ad-5f6d191f469c" /> provides more information about format of the connection string for current connection type
- Login details: username, password, and role
>[!NOTE]
>Omitting password forces prompt for credentials during login procedure  
- Character set
- Path to the client library
<img width="544" height="494" alt="004" src="https://github.com/user-attachments/assets/1ad69227-0263-4818-8b62-75519dd23fd3" />
   
>[!TIP]
>Use **"Test Connection"** action for check of the validity of the current definition

- The "Additional" section provides access to additional parameters related to the database type
<img width="530" height="129" alt="image" src="https://github.com/user-attachments/assets/2af56847-bca9-4c20-8447-909c3094699e" />    
  
>[!NOTE]
>Help <img width="25" height="32" alt="image" src="https://github.com/user-attachments/assets/ffa0f75e-6370-4bbc-8dfa-65f5fb6c05a3" /> button provides additional information about each of a parameters.

4. Save and close connection parameters using **"OK"** button

5. Double click (or use of menu action **"Connect"**) will try to establish connection to registered database and opens Database Explorer.   
<img src="https://github.com/user-attachments/assets/7a6cb1e5-e6c6-416e-b976-f08fb036c3e0" />

