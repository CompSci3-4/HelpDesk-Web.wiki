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
        <td>PRIMARY KEY AUTO_INCREMENT</td>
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
        <td>PRIMARY KEY AUTO_INCREMENT</td>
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
        <td>timestamp</td>
        <td>DEFAULT CURRENT_TIMESTAMP</td>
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
        <td>PRIMARY KEY AUTO_INCREMENT</td>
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
        <td>timestamp</td>
        <td>DEFAULT CURRENT_TIMESTAMP</td>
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
        <td>PRIMARY KEY AUTO_INCREMENT</td>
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
        <td>PRIMARY KEY AUTO_INCREMENT</td>
    </tr>
    <tr>
        <td>title</td>
        <td>The position's name (e.g. "Consultant").</td>
        <td>varchar</td>
        <td>NOT NULL</td>
    </tr>
</table>