<h1>Resources for Ticket Table</h1>
<table>
    <th>Resource Name</th>
    <th>Description</th>
    <th>Request Type</th>
    <th>Parameters</th>
    <th>Output Type</th>
    <th>Access Level</th>
    <tr>
        <td>create</td>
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

<h1>Resources for Message Table</h1>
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

<h1>Resources for User Table</h1>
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