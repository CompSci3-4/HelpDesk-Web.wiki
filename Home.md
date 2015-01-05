<h1>Resources<h1>
<h2>Ticket Table</h2>
<table>
    <th>Resource Name</th>
    <th>Description</th>
    <th>Request Type</th>
    <th>Parameters</th>
    <th>Output Type</th>
    <th>Access Level</th>
    <tr>
        <td>create (DONE)</td>
        <td>Creates a new support ticket.</td>
        <td>POST</td>
        <td>description</td>
        <td>HTML</td>
        <td>all</td>
    </tr>
    <tr>
        <td>list</td>
        <td>Lists all tickets a user has created, or is in charge of (for consultants and managers).</td>
        <td>GET</td>
        <td>NA</td>
        <td>HTML</td>
        <td>all</td>
    </tr>
    <tr>
        <td>view</td>
        <td>Views the details of a specific ticket.</td>
        <td>GET</td>
        <td>ticketID</td>
        <td>HTML</td>
        <td>all</td>
    </tr>
    <tr>
        <td>change_status</td>
        <td>Changes the status of a ticket (e.g. is completed).</td>
        <td>POST</td>
        <td>ticketID, newstatus</td>
        <td>JSON</td>
        <td>consultant or above.</td>
    </tr>
    <tr>
        <td>assign_consultant</td>
        <td>Assigns a consultant to the ticket.</td>
        <td>POST</td>
        <td>ticketID, consultantID</td>
        <td>JSON</td>
        <td>manager or above.</td>
    </tr>
    <tr>
        <td>delete</td>
        <td>Deletes a ticket.</td>
        <td>POST</td>
        <td>ticketID</td>
        <td>JSON</td>
        <td>admin</td>
    </tr>
</table>

<h2>Message Table</h2>
<table>
    <th>Resource Name</th>
    <th>Description</th>
    <th>Request Type</th>
    <th>Parameters</th>
    <th>Output Type</th>
    <th>Access Level</th>
    <tr>
        <td>list</td>
        <td>Lists all messages associated with a certain ticket.</td>
        <td>GET</td>
        <td>NA</td>
        <td>HTML</td>
        <td>all</td>
    </tr>
    <tr>
        <td>view</td>
        <td>Views the details of a specific message.</td>
        <td>GET</td>
        <td>messageID</td>
        <td>HTML</td>
        <td>all</td>
    </tr>
    <tr>
        <td>send</td>
        <td>Sends a new message to the people associated with a ticket.</td>
        <td>POST</td>
        <td>ticketID, message</td>
        <td>JSON</td>
        <td>all</td>
    </tr>
</table>

<h2>User Table</h2>
<table>
    <th>Resource Name</th>
    <th>Description</th>
    <th>Request Type</th>
    <th>Parameters</th>
    <th>Output Type</th>
    <th>Access Level</th>
    <tr>
        <td>list</td>
        <td>Returns a list of users.</td>
        <td>GET</td>
        <td>NA</td>
        <td>HTML</td>
        <td>consultant or above.</td>
    </tr>
    <tr>
        <td>view</td>
        <td>Views the details of a specific user.</td>
        <td>GET</td>
        <td>messageID</td>
        <td>HTML</td>
        <td>all</td>
    </tr>
    <tr>
        <td>set_position</td>
        <td>Changes the position of the user.</td>
        <td>POST</td>
        <td>userID, message</td>
        <td>JSON</td>
        <td>admin</td>
    </tr>
</table>

<h1>Table Definitions</h1>

<h2>Columns of Users</h2>
<table>
    <th>Column Name</th>
    <th>Description</th>
    <th>Datatype</th>
    <th>Constraint</th>
    <tr>
        <td>id</td>
        <td>The user's unique id.</td>
        <td>int</td>
        <td>PRIMARY KEY</td>
    </tr>
    <tr>
        <td>first</td>
        <td>The user's first name.</td>
        <td>varchar</td>
        <td>NOT NULL</td>
    </tr>
    <tr>
        <td>last</td>
        <td>The user's last name.</td>
        <td>varchar</td>
        <td>NOT NULL</td>
    </tr>
    <tr>
        <td>position</td>
        <td>The ID of the user's position.</td>
        <td>int</td>
        <td>FOREIGN KEY REFERENCES Positions(id)</td>
    </tr>
    <tr>
        <td>email</td>
        <td>The user's email address.</td>
        <td>varchar</td>
        <td>NOT NULL</td>
    </tr>
    <tr>
        <td>room</td>
        <td>The user's room number.</td>
        <td>int</td>
        <td>NOT NULL</td>
    </tr>
</table>

<h2>Columns of Tickets</h2>
<table>
    <th>Column Name</th>
    <th>Description</th>
    <th>Datatype</th>
    <th>Constraint</th>
    <tr>
        <td>id</td>
        <td>The ticket's unique id.</td>
        <td>int</td>
        <td>PRIMARY KEY</td>
    </tr>
    <tr>
        <td>user</td>
        <td>The ID of the user who added the ticket.</td>
        <td>int</td>
        <td>FOREIGN KEY REFERENCES Users(id)</td>
    </tr>
    <tr>
        <td>consultant</td>
        <td>The ID of the consultant assigned to the ticket.</td>
        <td>int</td>
        <td>FOREIGN KEY REFERENCES Users(id)</td>
    </tr>
    <tr>
        <td>manager</td>
        <td>The ID of the manager assigned to the ticket.</td>
        <td>int</td>
        <td>FOREIGN KEY REFERENCES Users(id)</td>
    </tr>
    <tr>
        <td>description</td>
        <td>The description of the user's problems.</td>
        <td>text</td>
        <td>NOT NULL</td>
    </tr>
    <tr>
        <td>status</td>
        <td>The ID of the status of the ticket.</td>
        <td>int</td>
        <td>FOREIGN KEY REFERENCES Statuses(id)</td>
    </tr>
    <tr>
        <td>date</td>
        <td>The date and time the ticket was created.</td>
        <td>datetime</td>
        <td>NOT NULL</td>
    </tr>
</table>

<h2>Columns of Messages</h2>
<table>
    <th>Column Name</th>
    <th>Description</th>
    <th>Datatype</th>
    <th>Constraint</th>
    <tr>
        <td>id</td>
        <td>The unique ID of the message.</td>
        <td>int</td>
        <td>PRIMARY KEY</td>
    </tr>
    <tr>
        <td>ticket</td>
        <td>The ID of the ticket the message is attached to.</td>
        <td>int</td>
        <td>FOREIGN KEY REFERENCES Tickets(id)</td>
    </tr>
    <tr>
        <td>content</td>
        <td>The content of the message.</td>
        <td>text</td>
        <td>NOT NULL</td>
    </tr>
    <tr>
        <td>date</td>
        <td>The date and time the message was sent.</td>
        <td>datetime</td>
        <td>NOT NULL</td>
    </tr>
</table>

<h2>Columns of Statuses</h2>
<table>
    <th>Column Name</th>
    <th>Description</th>
    <th>Datatype</th>
    <th>Constraint</th>
    <tr>
        <td>id</td>
        <td>The unique ID of the status code.</td>
        <td>int</td>
        <td>PRIMARY KEY</td>
    </tr>
    <tr>
        <td>name</td>
        <td>The status's name (e.g. "Active").</td>
        <td>varchar</td>
        <td>NOT NULL</td>
    </tr>
</table>

<h2>Columns of Positions</h2>
<table>
    <th>Column Name</th>
    <th>Description</th>
    <th>Datatype</th>
    <th>Constraint</th>
    <tr>
        <td>id</td>
        <td>The unique ID of the position.</td>
        <td>int</td>
        <td>PRIMARY KEY</td>
    </tr>
    <tr>
        <td>title</td>
        <td>The position's name (e.g. "Consultant").</td>
        <td>varchar</td>
        <td>NOT NULL</td>
    </tr>
</table>