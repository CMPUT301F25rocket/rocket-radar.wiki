
# EventFragment
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Allows entrants to view event details, join the waitlist, leave the waitlist.</td><td>EventView</td></tr><tr><td>Organizer can move to the EditFragment for the contained event.</td><td></td></tr><tr><td>Organizer can manage the lottery selection.</td><td></td></tr><tr><td>Admins in this fragment are able to see notifications sent out and delete the event if they need.</td><td></td></tr></table>

# EventList
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Show a list of events, only showing those that meet some set of criteria.</td><td>EventView</td></tr><tr><td></td><td>Event</td></tr><tr><td></td><td>EventFilter</td></tr></table>

# EventManagementFragment
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Switch between a create mode which uses a wizard and edit mode which uses a menu.</td><td>Event</td></tr><tr><td>Allow the users to build and modify event data.</td><td>EventView</td></tr><tr><td>Save the event to drafts if the user doesn't want to publish it.</td><td></td></tr></table>

# EventFilter
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Be a predicate we can use to find events.</td><td>Event</td></tr></table>

# Event
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Represent key features of event including name, participating users, lottery limits, etc.</td><td>EventView</td></tr><tr><td>Be deletable.</td><td>ProfileView</td></tr></table>

# EventView
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Show a preview of details to the user with the name, date, and description.</td><td>EventFragment</td></tr><tr><td>When clicked should go to the EventFragment with this event filled.</td><td></td></tr></table>

# NotificationView
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Display a notification to the user from organizer.</td><td>NotificationList</td></tr><tr><td>Be easily associated with the event that creates it.</td><td>EventFragment</td></tr><tr><td>Be clickable and bring the user to the event that created it.</td><td></td></tr></table>

# NotificationFragment
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Allow the specification of a NotificationFilter</td><td>NotificationList</td></tr><tr><td>When in the fragment is not in admin mode we should add a filter for the specific users event notifications.</td><td>NotificationFilter</td></tr><tr><td>When in admin mode we can see all notifications.</td><td>NotificationView</td></tr><tr><td>When in admin mode allow filtering notifications by what has been flagged.</td><td></td></tr></table>

# NotificationList
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Show the user many notifications.</td><td>NotificationFilter</td></tr><tr><td></td><td>NotificationView</td></tr></table>

# NotificationFilter
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Be a predicate for notifications</td><td>NotificationList</td></tr></table>

# ProfileFragment
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Display profile photo and user information</td><td>User</td></tr><tr><td>Display My Events (active or waitlisted events)</td><td>AccountSettingsFragment</td></tr><tr><td>Display My History (past events the user interacted with)</td><td>Event</td></tr><tr><td>Navigate to AccountSettingsFragment</td><td></td></tr></table>

# User
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Edit optional personal information.</td><td>EventView</td></tr><tr><td>Delete profile.</td><td>ProfileView</td></tr><tr><td>Receive or opt out of notifications.</td><td></td></tr><tr><td>Create events.</td><td></td></tr></table>

# AccountSettingsFragment
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Edit personal information (name, email, phone number)</td><td>User</td></tr><tr><td>Toggle notifications and geo-location settings</td><td>ProfileFragment</td></tr><tr><td>Switch to moderator mode if applicable</td><td></td></tr><tr><td>Delete user account and update User model</td><td></td></tr></table>

# QRCodeCameraScanner
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>handles QR code scanning in camera</td><td>QRCode</td></tr><tr><td>redirects user to app and opens proper event</td><td>Event</td></tr></table>

# QRCode
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>store encoded data of an event</td><td>QRCodeGeneratorController</td></tr><tr><td></td><td>Event</td></tr></table>

# QRCodeGeneratorView
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>display the generated QR code to the user</td><td>QRCodeGeneratorController</td></tr><tr><td>show share and download buttons</td><td></td></tr><tr><td>notify controller if button is pressed</td><td></td></tr></table>

# QRCodeGeneratorController
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>generate a unique QR code for an event organizer</td><td>QRCode</td></tr><tr><td>provide the QR code to the view for display</td><td>QRCodeGeneratorView</td></tr><tr><td>handle share and download requests</td><td></td></tr></table>

# EventLotteryStatus
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Be visually interesting.</td><td>Event</td></tr><tr><td>Convey to the user the current state of the event's lottery.</td><td></td></tr></table>

# AppData
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Store the global data associated to the app.</td><td>User</td></tr><tr><td>Who if anybody is logged in?</td><td></td></tr><tr><td>Are we currently in admin mode?</td><td></td></tr></table>

# ColorSelector
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Switch between custom and default color selection.</td><td>Color</td></tr><tr><td>Allow the definition of a list of default colors in a resource file.</td><td>Event</td></tr><tr><td>Allow the code that spawned this color selector to specify a callback which the selector can use to immediatly notify the caller when a new color is chosen.</td><td>EventManagementFragment</td></tr><tr><td>Close the selector when the user clicks off of the bottom sheet.</td><td></td></tr><tr><td>Allows self to be attached to any view.</td><td></td></tr></table>

# MapChart
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Given a list of lat and long coord display a map with those points drawn on the map.</td><td>Event</td></tr><tr><td>Allow the organizer to pan around the map.</td><td>User</td></tr><tr><td>Allow the organizer to click on a point and see which user it is associated with.</td><td>EventFragment</td></tr></table>

# MainFragmentMenu
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>For Entrant/Organizer allow navigation between an event feed, event creation area and profile/settings management area.</td><td>EventFeedView</td></tr><tr><td>Change navigation options when the user is in Admin mode to the differnt content types admins can browse and delete.</td><td></td></tr></table>

# CreateWizardNavbar
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Allow the user to move between consecutive wizard pages.</td><td></td></tr><tr><td>Restrict forward movement when required field of the page are empty.</td><td></td></tr></table>
