# General view of the application

User Interface (UI) and it's basic elements:

<img width="810" height="513" alt="x001" src="https://github.com/user-attachments/assets/a8de071c-6376-4ed2-b6dc-33c8f6dc2ded" />

- **Connection list**    
  Lists all registered connections, shows database icon, alias name and database connection string with internal application ID (_for debugging purposes_)    
  Context (RMB) menu provides shortcuts to the following, standard menu actions:   
    - Register connection
    - Properties
    - Remove 
    - Connect
    - Show summary info: this action displays a brief summary about connection information in application shortcuts area

- **Shortcut area**   
    A place for registered shortcuts to various tools and important actions

# Standard menu actions breakdown

- **Connection**
    - **Register connection:**    
    Registers a new connection
    - **Properties:**   
    Edits the selected connection and its parameters
    - **Remove:**    
    Unregisters and deletes the selected connection with all associated connection data including stored history
    - **Connect:**    
    Connects to the selected connection and opens the dedicated Database Explorer
- **Options**
    - **Tools:**    
    Generic tools for browsing data sources and generating scripts from CSV-s and Excel files
    Drop-down menu allows access to shortcuts for internally registered actions (currently: _"CSV Table", "XLS Table"_)
    - **Settings:**    
    Opens configuration interface      
    Parameters specified in "Settings" going to be preserved between sessions.    
        <img width="325" height="256" alt="image" src="https://github.com/user-attachments/assets/44bcfd7e-bf94-4b93-a9e1-1accf874f067" />
    - **About:**    
    Shows application information, license information and contact details,    
    drop-down menu allows access to "Update Check" action which (obviously) performs update check

