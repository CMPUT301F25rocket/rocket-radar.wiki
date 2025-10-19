
# AdminBrowseImages
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Show uploaded images with small previews.</td><td>ModerationPopup</td></tr><tr><td>Provide simple search by filename/uploader when available.</td><td></td></tr><tr><td>Allow remove image via ModerationPopup.</td><td></td></tr></table>

# ViolationRow
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Visually flag list items that may violate policy (e.g., reported content).</td><td>AdminBrowseEvents</td></tr><tr><td>Offer a quick path to open ModerationPopup.</td><td>AdminBrowseProfiles</td></tr><tr><td></td><td>AdminBrowseImages</td></tr></table>

# AdminFilter
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Provide simple predicates for admin browsing views (e.g., text query).</td><td>AdminBrowseEvents</td></tr><tr><td></td><td>AdminBrowseProfiles</td></tr><tr><td></td><td>AdminBrowseImages</td></tr></table>

# AdminBrowseEvents
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Show a paged list of events with minimal details (name, date, organizer).</td><td>Event</td></tr><tr><td>Provide basic search or simple filters (e.g., text match).</td><td>ModerationPopup</td></tr><tr><td>Open an event in read-only view; allow delete via ModerationPopup.</td><td></td></tr></table>

# AdminNavigationBar
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Provide tabs to browse Events, Profiles, and Images (admin mode).</td><td>AdminBrowseEvents</td></tr><tr><td>Reflect current section and switch fragments accordingly.</td><td>AdminBrowseProfiles</td></tr><tr><td></td><td>AdminBrowseImages</td></tr></table>

# AdminBrowseProfiles
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Show a paged list of user profiles (display name + basic info).</td><td>User</td></tr><tr><td>Provide basic search (text match).</td><td>ModerationPopup</td></tr><tr><td>Allow remove profile via ModerationPopup.</td><td></td></tr></table>

# ModerationPopup
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Confirm destructive actions (remove event/profile/image).</td><td>AdminBrowseEvents</td></tr><tr><td>Summarize what will be deleted; require explicit confirmation.</td><td>AdminBrowseProfiles</td></tr><tr><td></td><td>AdminBrowseImages</td></tr></table>

# NotificationAuditLog
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Show a chronological list of notifications sent to entrants by organizers.</td><td>NotificationList</td></tr><tr><td>Provide basic filters (by event or organizer) when available.</td><td>NotificationView</td></tr><tr><td>Open a notification to view minimal detail and related event.</td><td>Event</td></tr></table>

# Event
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Represent key features of event including name, participating users, lottery limits, etc.</td><td>EventView</td></tr><tr><td>Be deletable.</td><td>ProfileView</td></tr></table>

# ColorSelector
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Switch between custom and default color selection.</td><td>Color</td></tr><tr><td>Allow the definition of a list of default colors in a resource file.</td><td>Event</td></tr><tr><td>Close the selector when the user clicks off of the bottom sheet.</td><td>EventManagementFragment</td></tr><tr><td>Allows self to be attached to any view.</td><td></td></tr></table>

# EventFeedView/Discover
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Show discoverable events in a scrolling list.</td><td>Event</td></tr><tr><td>Each card shows name, date, short description, and poster thumbnail.</td><td>EventFragment</td></tr><tr><td>On click, open EventFragment for details.</td><td>EventFilter</td></tr></table>

# EventList
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Show a list of events, only showing those that meet some set of criteria.</td><td>EventView</td></tr><tr><td></td><td>Event</td></tr><tr><td></td><td>EventFilter</td></tr></table>

# EventFeedView/Search
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Provide a calendar for date-based event searching.</td><td>EventList</td></tr><tr><td>Show possible filter options for events.</td><td>EventView</td></tr><tr><td></td><td>EventFeedView</td></tr><tr><td></td><td>EventFilter</td></tr></table>

# EventFilter
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Be a predicate we can use to find events.</td><td>Event</td></tr></table>

# EventFragment
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Allows entrants to view event details, join the waitlist, leave the waitlist.</td><td>EventView</td></tr><tr><td>Organizer can move to the EditFragment for the contained event.</td><td></td></tr><tr><td>Organizer can manage the lottery selection.</td><td></td></tr><tr><td>Admins in this fragment are able to see notifications sent out and delete the event if they need.</td><td></td></tr></table>

# EventFeedView/Attending
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>List events the user is currently selected/enrolled in.</td><td>Event</td></tr><tr><td>Open EventFragment for details.</td><td>EventFragment</td></tr></table>

# CreateEventStyle/DefaultColorPick
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Allow choosing one of the predefined default colors.</td><td>Event</td></tr><tr><td></td><td>ColorSelector</td></tr></table>

# EventFeedView/QRCodeGen
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Shortcut surface to generate/share an event QR code.</td><td>Event</td></tr><tr><td>Display QR preview and share options.</td><td>QRCodeGeneratorController</td></tr><tr><td></td><td>QRCodeGeneratorView</td></tr></table>

# EventDisplay
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Present key event details (poster, name, date, description, organizer).</td><td>Event</td></tr><tr><td>Provide primary CTA based on role (Join/Leave waitlist for entrants).</td><td>EventFragment</td></tr><tr><td>Surface current waitlist count when available.</td><td></td></tr></table>

# EventView/Organizer
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Organizer-facing summary card with quick actions to manage the event.</td><td>Event</td></tr><tr><td>Navigate to EventManagementFragment.</td><td>EventManagementFragment</td></tr></table>

# EventFeed/FilterChips
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Toggle interest, date, availability, and nearby filters as chips.</td><td>EventFilter</td></tr><tr><td></td><td>EventFeedView</td></tr><tr><td></td><td>User</td></tr></table>

# CreateEventStatusDate
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Choose/preview registration “opens” and “closes” dates.</td><td>Event</td></tr><tr><td>Indicate when registration is not yet open or closed.</td><td>CreateWizardNavbar</td></tr></table>

# CreateEventBasic
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Capture name, description, and optional poster upload.</td><td>Event</td></tr><tr><td>Validate minimal required fields before moving forward.</td><td>CreateWizardNavbar</td></tr></table>

# CreateEventDateTime
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Set event date/time and registration period.</td><td>Event</td></tr><tr><td>Provide simple validation (start <= end).</td><td>CreateWizardNavbar</td></tr></table>

# CreateEventStyle/CustomColorPick
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Allow choosing a custom color using ColorSelector.</td><td>Event</td></tr><tr><td></td><td>ColorSelector</td></tr></table>

# CreateEventStyle/Initial
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Show default style preview for the event card/poster.</td><td>Event</td></tr><tr><td></td><td>ColorSelector</td></tr></table>

# EventManagementFragment
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Switch between a create mode which uses a wizard and edit mode which uses a menu.</td><td>Event</td></tr><tr><td>Allow the users to build and modify event data.</td><td>EventView</td></tr><tr><td>Save the event to drafts if the user doesn't want to publish it.</td><td></td></tr></table>

# CreateWizardNavbar
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Allow the user to move between consecutive wizard pages.</td><td>Event</td></tr><tr><td>Restrict forward movement when required field of the page are empty.</td><td>EventManagementFragment</td></tr></table>

# EventView
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Show a preview of details to the user with the name, date, and description.</td><td>EventFragment</td></tr><tr><td>When clicked should go to the EventFragment with this event filled.</td><td></td></tr></table>

# EventFeedView
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Display discoverable events for entrants.</td><td>EventList</td></tr><tr><td>Updates on every visit to show new events.</td><td>EventView</td></tr><tr><td>Open EventDetailView on card tap.</td><td>EventFilter</td></tr></table>

# CreateEventLottery
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Configure basic lottery options (e.g., optional waitlist size limit).</td><td>Event</td></tr><tr><td>Do not promise complex rules or weighted draws.</td><td>CreateWizardNavbar</td></tr></table>

# CreateEventDateTime/EditDate
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Edit a previously set date/time within the wizard or edit mode.</td><td>Event</td></tr><tr><td></td><td>CreateWizardNavbar</td></tr></table>

# CSVExportFragment
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Configure and confirm export of a final enrolled list.</td><td>Event</td></tr><tr><td>Show where the file will be saved or shared.</td><td>CSVExport</td></tr></table>

# CSVExport
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Generate a CSV of the final enrolled entrants.</td><td>Event</td></tr><tr><td>Return a file handle for share/save.</td><td></td></tr></table>

# EventFeedView/Waitlist
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>(For reference) show simple status chips next to each event item.</td><td>Event</td></tr><tr><td>Avoid promising real-time updates beyond basic refresh.</td><td></td></tr></table>

# DrawReplacement
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Draw a replacement entrant from the waiting pool when needed.</td><td>Event</td></tr><tr><td>Show a brief summary of the selection outcome.</td><td></td></tr></table>

# DrawReplacementConfirm
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Confirm the replacement draw action before it executes.</td><td>DrawReplacement</td></tr><tr><td></td><td>Event</td></tr></table>

# NotificationView
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Display a notification to the user from organizer.</td><td>NotificationList</td></tr><tr><td>Be easily associated with the event that creates it.</td><td>EventFragment</td></tr><tr><td>Be clickable and bring the user to the event that created it.</td><td></td></tr></table>

# NotificationFragment
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Allow the specification of a NotificationFilter</td><td>NotificationList</td></tr><tr><td>When in the fragment is not in admin mode we should add a filter for the specific users event notifications.</td><td>NotificationFilter</td></tr><tr><td>When in admin mode we can see all notifications.</td><td>NotificationView</td></tr><tr><td>When in admin mode allow filtering notifications by what has been flagged.</td><td></td></tr></table>

# NotificationList
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Show the user many notifications.</td><td>NotificationFilter</td></tr><tr><td></td><td>NotificationView</td></tr></table>

# NotificationFilter
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Be a predicate for notifications</td><td>NotificationList</td></tr></table>

# EntrantListView
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Show entrants who joined the waiting list or were selected.</td><td>Event</td></tr><tr><td>Provide basic tabs or filters for Selected / Cancelled / Final.</td><td>User</td></tr><tr><td>Read-only by default; destructive actions go through dedicated screens.</td><td></td></tr></table>

# EntrantMapView
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Show locations where entrants joined (if geo enabled).</td><td>MapChart</td></tr><tr><td>Pan/zoom map; select a point to see minimal entrant info.</td><td>Event</td></tr><tr><td></td><td>User</td></tr></table>

# CancelInvitedEntrant
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Let organizer cancel an invitation for a specific entrant.</td><td>Event</td></tr><tr><td>Require confirmation before applying.</td><td>InvitedEntrants</td></tr></table>

# SendNotificationScreenFragment
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Send a simple message to a chosen group (waiting list, selected, or cancelled.)</td><td>Event</td></tr><tr><td>Do not promise templates or rich formatting.</td><td>NotificationFragment</td></tr></table>

# InvitedEntrants
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>List entrants who received invitations to sign up.</td><td>Event</td></tr><tr><td>Provide simple status indicators (accepted / declined / pending).</td><td>User</td></tr></table>

# User
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Edit optional personal information.</td><td>EventView</td></tr><tr><td>Delete profile.</td><td>ProfileView</td></tr><tr><td>Receive or opt out of notifications.</td><td></td></tr><tr><td>Create events.</td><td></td></tr></table>

# ProfileFragment
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Display profile photo and user information</td><td>User</td></tr><tr><td>Display My Events (active or waitlisted events)</td><td>AccountSettingsFragment</td></tr><tr><td>Display My History (past events the user interacted with)</td><td>Event</td></tr><tr><td>Navigate to AccountSettingsFragment</td><td></td></tr></table>

# AccountSettingsFragment
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Edit personal information (name, email, phone number)</td><td>User</td></tr><tr><td>Toggle notifications and geo-location settings</td><td>ProfileFragment</td></tr><tr><td>Switch to moderator mode if applicable</td><td></td></tr><tr><td>Delete user account and update User model</td><td></td></tr></table>

# QRCodeCameraScanner
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>handles QR code scanning in camera</td><td>QRCode</td></tr><tr><td>redirects user to app and opens proper event</td><td>Event</td></tr></table>

# QRCodeGeneratorController
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>generate a unique QR code for an event organizer</td><td>QRCode</td></tr><tr><td>provide the QR code to the view for display</td><td>QRCodeGeneratorView</td></tr><tr><td>handle share and download requests</td><td></td></tr></table>

# QRCode
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>store encoded data of an event</td><td>QRCodeGeneratorController</td></tr><tr><td></td><td>Event</td></tr></table>

# QRCodeGeneratorView
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>display the generated QR code to the user</td><td>QRCodeGeneratorController</td></tr><tr><td>show share and download buttons</td><td></td></tr><tr><td>notify controller if button is pressed</td><td></td></tr></table>

# AppData
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Store the global data associated to the app.</td><td>User</td></tr><tr><td>Who if anybody is logged in?</td><td></td></tr><tr><td>Are we currently in admin mode?</td><td></td></tr></table>

# CreateWizardNavbar
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Allow the user to move between consecutive wizard pages.</td><td></td></tr><tr><td>Restrict forward movement when required field of the page are empty.</td><td></td></tr></table>

# MainNavigationBar
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Provide bottom/top navigation between Event Feed, Create/Edit, Notifications, and Profile.</td><td>AppData</td></tr><tr><td>Switch menu to AdminNavigationBar when AppData indicates admin mode.</td><td>EventFeedView</td></tr><tr><td></td><td>EventCreationWizard</td></tr><tr><td></td><td>NotificationFragment</td></tr><tr><td></td><td>ProfileFragment</td></tr><tr><td></td><td>AdminNavigationBar</td></tr></table>

# MainFragmentMenu
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>For Entrant/Organizer allow navigation between an event feed, event creation area and profile/settings management area.</td><td>EventFeedView</td></tr><tr><td>Change navigation options when the user is in Admin mode to the differnt content types admins can browse and delete.</td><td></td></tr></table>

# ColorSelector
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Switch between custom and default color selection.</td><td>Color</td></tr><tr><td>Allow the definition of a list of default colors in a resource file.</td><td>Event</td></tr><tr><td>Allow the code that spawned this color selector to specify a callback which the selector can use to immediatly notify the caller when a new color is chosen.</td><td>EventManagementFragment</td></tr><tr><td>Close the selector when the user clicks off of the bottom sheet.</td><td></td></tr><tr><td>Allows self to be attached to any view.</td><td></td></tr></table>

# LogInView
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Identify the user by device (passwordless) and initialize a User profile.</td><td>AppData</td></tr><tr><td>Handle signin/out and handoff to MainNavigationBar.</td><td>User</td></tr><tr><td></td><td>ProfileFragment</td></tr></table>

# EventLotteryStatus
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Be visually interesting.</td><td>Event</td></tr><tr><td>Convey to the user the current state of the event's lottery.</td><td></td></tr></table>

# MapChart
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Given a list of lat and long coord display a map with those points drawn on the map.</td><td>Event</td></tr><tr><td>Allow the organizer to pan around the map.</td><td>User</td></tr><tr><td>Allow the organizer to click on a point and see which user it is associated with.</td><td>EventFragment</td></tr></table>
