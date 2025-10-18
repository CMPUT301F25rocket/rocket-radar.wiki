
# User
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Store and manage personal information (name, email, optional phone number).</td><td>EventView</td></tr><tr><td>Update profile information.</td><td>ProfileView</td></tr><tr><td>Delete profile.</td><td></td></tr><tr><td>Be uniquely identified by device ID (no login required).</td><td></td></tr><tr><td>Receive or opt out of notifications.</td><td></td></tr></table>

# Event
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Represent key features of event including name, participating users, lottery limits, etc.</td><td>EventView</td></tr><tr><td></td><td>ProfileView</td></tr></table>

# EventView
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Show a preview of details to the user with the name, date, and description.</td><td>EventFragment</td></tr><tr><td>When clicked should go to the EventFragment with this event filled.</td><td></td></tr></table>

# EventFragment
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Allows entrants to view event details, join the waitlist, leave the waitlist.</td><td>EventView</td></tr><tr><td>Organizer can move to the EditFragment for the contained event.</td><td></td></tr><tr><td>Organizer can manage the lottery selection.</td><td></td></tr><tr><td>Admins in this fragment are able to see notifications sent out and delete the event if they need.</td><td></td></tr></table>
