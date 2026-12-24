# Planning

## Rules
-  **Title**: Maximum length of 100 characters.

- **Description**: Is optional, maximum length of 1000 characters.

- **ID** ID is unique. Numeric ID is required.

- **Closed ticket**: A closed ticket cannot be closed again.

- **Status**: At creation status is 'new'.

- **Priority**: Must only accept 1,2 or 3.

-  **Search ID**:
    - Found: returns the ticket.
    - Not found: return an error.

## Actions
- Create a new ticket
- List tickets
- View a single ticket
- Search
- Exit

## Ticket information
- ID
- Title
- Description
- Priority
- Status
- Created time
- Closed time (time opened)

## Screens
### Menu
```plaintext
1. Create a new ticket
2. List all tickets
3. Open by ticket number
4. Search by keyword
5. Close ticket
Exit

Choose your action: 
```

### Create a new ticket
```text
Create new ticket
------------------------------    
Title> 
Description> 
Priority> 

Hit ENTER to create the ticket> 
```

### List all tickets
```plaintext
Tickets
-----------------------------
<ID> - Title name
<ID> - Title name
<ID> - Title name
        
```

### Search ticket by ID
```text
Open ticket by ID
-----------------------------

Enter ticket ID> 


Title:          Name
Created time:   Time
Status:         New
Priority:       1
Closed time:    None
```

### Search by keyword
Displays the IDs and title of the tickets containing that keyword.
```text
Search
----------------------------
Enter keyword: 

<ID>. - Title name
<ID>. - Title name
<ID>. - Title name
<ID>. - Title name
```
