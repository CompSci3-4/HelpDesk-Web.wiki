<p>This is the API for web development; the Android and iOS apps will use a different API. This API consists of several resources, which each represent a different table in the database. These resources are accessed through actions, which are similar to methods, but are accessed through a URL. This URL is of the form <em>website</em>/<em>resource</em>/<em>action</em>.php, where <em>website</em> is the name of our website, <em>resource</em> is the resource being used (e.g. tickets), and <em>action</em> is the action name. In order to use these actions, there are a few things you must understand.</p>
<p> First, each action has one of two return types: HTML or JSON. HTML actions return a new webpage, and are accessed by either giving the user a link to click, or setting the <em>action</em> attribute of a form to the action's URL. No JavaScript is needed to use HTML actions. JSON Actions return a JSON string, and are a little more complicated. The must be accessed through a Javascript function, which uses an <em>XMLHttpRequest</em> object to retrieve the string. This string must then be parsed into a Javascript object (Javascript provides functions that do this automatically) and the data in that object will be used to update the current page.</p>
<p>Secondly, each action has a request type; at least for now, the only request types used are GET and POST. GET is used when you are retrieving data from the server, while POST is used for actions that modify the database. To create a request for an HTML action that uses a form, you simply set the <em>method</em> attribute of the form to either "get" or "post". For a JSON action, you set the <em>XMLHttpRequest</em> to use GET or POST. To create a GET request for an HTML action that uses a regular link, you append the parameters to the end of the URL, in the following format: "?param1=value&param2=anotherValue". You cannot create POST requests from a regular link for HTML actions.</p>
<p>In the tables below are the descriptions of actions, sorted by resource. For now, ignore the access level.</p>
<h2>Tickets</h2>
<table>
    <th>Action Name</th>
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

<h2>Messages</h2>
<table>
    <th>Action Name</th>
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

<h2>Users</h2>
<table>
    <th>Action Name</th>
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