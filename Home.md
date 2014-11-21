# Resources for Ticket Table

Resource Name | Description | Request Type| Parameters| Access Level
--------------|-------------|-------------|-----------|-------------
create|Creates a new support ticket.|POST|description|all
list|Lists all tickets a user has created, or is in charge of (for consultants and managers).|GET|NA|all
view|Views the details of a specific ticket.|GET|ticketID|all
change_status|Changes the status of a ticket (e.g. is completed).|POST|ticketID, newstatus|consultant or above.
assign_consultant|Assigns a consultant to the ticket.|POST|ticketID, consultantID| manager or above.
delete|Deletes a ticket.|POST|ticketID|admin

# Resources for Message Table

Resource Name|Description|Request Type|Parameters|Access Level
-------------|----------|-------------|----------|-------------
list|Lists all the messages associated with a certain ticket.|GET|ticketID|all
view|Views the details of a specific message.|GET|messageID|all
send|Sends a new message to the people associated with a ticket.|POST|ticketID, message|all.

#Resources for User Table

Resource Name|Description|Request Type|Parameters|Access Level
-------------|----------|-------------|----------|-------------
list|Returns a list of users.|GET|NA|consultant or above.
view|Views details of a specific user.|GET|userID|consultant or above.
set_position|changes the position of the user.|POST|userID, position|admin