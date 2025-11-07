
# AdminBrowseEvents
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Show a paged list of events with minimal details (name, date, organizer).</td><td>Event</td></tr><tr><td>Provide basic search or simple filters (e.g., text match).</td><td>ModerationPopup</td></tr><tr><td>Open an event in read-only view; allow delete via ModerationPopup.</td><td></td></tr></table>

# ViolationRow
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Visually flag list items that may violate policy (e.g., reported content).</td><td>AdminBrowseEvents</td></tr><tr><td>Offer a quick path to open ModerationPopup.</td><td>AdminBrowseProfiles</td></tr><tr><td></td><td>AdminBrowseImages</td></tr></table>

# ModerationPopup
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Confirm destructive actions (remove event/profile/image).</td><td>AdminBrowseEvents</td></tr><tr><td>Summarize what will be deleted; require explicit confirmation.</td><td>AdminBrowseProfiles</td></tr><tr><td></td><td>AdminBrowseImages</td></tr></table>

# AdminBrowseProfiles
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Show a paged list of user profiles (display name + basic info).</td><td>User</td></tr><tr><td>Provide basic search (text match).</td><td>ModerationPopup</td></tr><tr><td>Allow remove profile via ModerationPopup.</td><td></td></tr></table>

# AdminBrowseImages
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Show uploaded images with small previews.</td><td>ModerationPopup</td></tr><tr><td>Provide simple search by filename/uploader when available.</td><td></td></tr><tr><td>Allow remove image via ModerationPopup.</td><td></td></tr></table>

# AdminFilter
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Provide simple predicates for admin browsing views (e.g., text query).</td><td>AdminBrowseEvents</td></tr><tr><td></td><td>AdminBrowseProfiles</td></tr><tr><td></td><td>AdminBrowseImages</td></tr></table>

# AdminNavigationBar
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Provide tabs to browse Events, Profiles, and Images (admin mode).</td><td>AdminBrowseEvents</td></tr><tr><td>Reflect current section and switch fragments accordingly.</td><td>AdminBrowseProfiles</td></tr><tr><td></td><td>AdminBrowseImages</td></tr></table>

# NotificationAuditLog
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Show a chronological list of notifications sent to entrants by organizers.</td><td>NotificationList</td></tr><tr><td>Provide basic filters (by event or organizer) when available.</td><td>NotificationView</td></tr><tr><td>Open a notification to view minimal detail and related event.</td><td>Event</td></tr></table>

# EventRepository
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Manages Firestore interactions for creating, reading, and updating events.</td><td>Event</td></tr><tr><td>Provides LiveData of events for real-time updates.</td><td>EventListFragment</td></tr><tr><td>Handles event-related subcollections like waitlist, invited, selected, and cancelled users.</td><td>EventViewFragment</td></tr><tr><td>Provides location and notification data for entrants.</td><td>OrganizerEntrantsFragment</td></tr><tr><td></td><td>FirebaseFirestore</td></tr><tr><td></td><td>ProfileRepository</td></tr><tr><td></td><td>NotificationRepository</td></tr></table>

# EventAdapter
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Binds a list of Event objects to a RecyclerView for display.</td><td>Event</td></tr><tr><td>Manages view creation and data binding for each event list item.</td><td>EventListFragment</td></tr><tr><td>Handles user clicks through OnEventListener interface.</td><td>RecyclerView</td></tr></table>

# OrganizerEntrantsFragment
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Enables organizers to manage event entrants by category (waitlisted, invited, selected, cancelled).</td><td>Event</td></tr><tr><td>Displays entrants on a map with location markers.</td><td>EventRepository</td></tr><tr><td>Allows sending group notifications and switching between entrant categories.</td><td>ProfileRepository</td></tr><tr><td>Fetches user profiles for entrant names and displays in list.</td><td>NotificationRepository</td></tr><tr><td></td><td>MainActivity</td></tr><tr><td></td><td>GoogleMap</td></tr></table>

# Event
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Represents a single event in the system.</td><td>EventRepository</td></tr><tr><td>Stores metadata such as title, description, date, time, capacity, and images.</td><td>EventAdapter</td></tr><tr><td>Supports serialization for Firestore and Android inter-component communication.</td><td>EventViewFragment</td></tr><tr><td>Provides a nested Builder for constructing complex Event objects.</td><td>OrganizerEntrantsFragment</td></tr><tr><td></td><td>EventListFragment</td></tr></table>

# EventListFragment
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Displays and filters events in a scrollable list.</td><td>EventAdapter</td></tr><tr><td>Connects with EventRepository to fetch event data.</td><td>EventRepository</td></tr><tr><td>Observes ProfileViewModel to personalize event filtering.</td><td>EventViewFragment</td></tr><tr><td>Navigates to EventViewFragment when an event is clicked.</td><td>ProfileViewModel</td></tr><tr><td></td><td>NotificationRepository</td></tr><tr><td></td><td>MainActivity</td></tr></table>

# EventViewFragment
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Displays detailed view of an individual event.</td><td>Event</td></tr><tr><td>Allows users to join or leave an event waitlist.</td><td>EventRepository</td></tr><tr><td>Allows organizers to manage entrants.</td><td>ProfileViewModel</td></tr><tr><td>Updates profile and event repository when user interacts.</td><td>ProfileModel</td></tr><tr><td></td><td>OrganizerEntrantsFragment</td></tr><tr><td></td><td>MainActivity</td></tr></table>

# EventStyleFragment
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Handles selection of event banner image and color theme.</td><td>CreateEventModel</td></tr><tr><td>Uses color picker and media picker.</td><td>InputFragment</td></tr><tr><td>Validates presence of both color and image.</td><td>Event</td></tr></table>

# EventDateTimeFragment
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Manages event date and start/end times.</td><td>CreateEventModel</td></tr><tr><td>Uses BottomSheetProvider for pickers.</td><td>BottomSheetProvider</td></tr><tr><td>Validates chronological order of times.</td><td>InputFragment</td></tr><tr><td></td><td>Event</td></tr><tr><td></td><td>Time</td></tr></table>

# CreateEventModel
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Acts as the shared ViewModel between all fragments in the event creation flow.</td><td>Section</td></tr><tr><td>Holds LiveData for all event-related input fields (title, description, dates, capacities, etc.).</td><td>InputFragment</td></tr><tr><td>Manages navigation between sections of the wizard.</td><td>EventGeneralFragment</td></tr><tr><td></td><td>EventDateTimeFragment</td></tr><tr><td></td><td>EventDeadlinesFragment</td></tr><tr><td></td><td>EventLotteryFragment</td></tr><tr><td></td><td>EventStyleFragment</td></tr></table>

# EventDeadlinesFragment
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Handles registration, selection, and decision deadline dates.</td><td>CreateEventModel</td></tr><tr><td>Uses BottomSheetProvider for calendar pickers.</td><td>BottomSheetProvider</td></tr><tr><td>Validates deadline order chronologically.</td><td>InputFragment</td></tr><tr><td></td><td>Event</td></tr></table>

# EventGeneralFragment
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Manages general event info input, title, description, tagline, and categories.</td><td>CreateEventModel</td></tr><tr><td>Validates that all fields are filled before advancing.</td><td>InputFragment</td></tr><tr><td></td><td>Event</td></tr></table>

# Section
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Enumerates sections of the event creation wizard.</td><td>CreateEventModel</td></tr><tr><td>Provides section titles and simple validation logic.</td><td>CreateEventActivity</td></tr></table>

# Time
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Represents hour-minute pair for event time fields.</td><td>EventDateTimeFragment</td></tr><tr><td>Provides comparison and string formatting.</td><td>EventLotteryFragment</td></tr><tr><td></td><td>CreateEventModel</td></tr></table>

# DraftEventsFragment
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Displays user’s saved draft events.</td><td>CreateEventActivity</td></tr><tr><td>Launches CreateEventActivity for new event creation.</td><td></td></tr></table>

# InputFragment
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Interface defining validation and extraction methods for input fragments.</td><td>Event</td></tr><tr><td>Provides standardized data extraction for event building.</td><td>CreateEventActivity</td></tr></table>

# CreateEventActivity
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Controls the full event creation wizard.</td><td>CreateEventModel</td></tr><tr><td>Implements navigation between fragments based on section order.</td><td>EventGeneralFragment</td></tr><tr><td>Implements BottomSheetProvider for calendar and time pickers.</td><td>EventDateTimeFragment</td></tr><tr><td>Handles event creation by collecting data from fragments and saving via EventRepository.</td><td>EventDeadlinesFragment</td></tr><tr><td></td><td>EventLotteryFragment</td></tr><tr><td></td><td>EventStyleFragment</td></tr><tr><td></td><td>EventRepository</td></tr><tr><td></td><td>BottomSheetProvider</td></tr></table>

# BottomSheetProvider
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Interface for hosting fragments that need date/time pickers.</td><td>CreateEventActivity</td></tr><tr><td>Provides reusable UI components for calendar and clock bottom sheets.</td><td>EventDateTimeFragment</td></tr><tr><td></td><td>EventDeadlinesFragment</td></tr><tr><td></td><td>EventLotteryFragment</td></tr></table>

# EventLotteryFragment
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Handles lottery, waitlist, and capacity inputs.</td><td>CreateEventModel</td></tr><tr><td>Uses bottom sheets for date/time inputs.</td><td>BottomSheetProvider</td></tr><tr><td>Validates capacities and lottery time.</td><td>InputFragment</td></tr><tr><td></td><td>Event</td></tr><tr><td></td><td>Time</td></tr></table>

# CSVExport
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Generate a CSV of the final enrolled entrants.</td><td>Event</td></tr><tr><td>Return a file handle for share/save.</td><td></td></tr></table>

# CSVExportFragment
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Configure and confirm export of a final enrolled list.</td><td>Event</td></tr><tr><td>Show where the file will be saved or shared.</td><td>CSVExport</td></tr></table>

# LoginCriteriaFragment
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Displays information about login criteria.</td><td>MainActivity</td></tr><tr><td>Provides a simple navigation option to return to the previous login screen.</td><td>NavHostFragment</td></tr><tr><td>Hides the main bottom navigation while active.</td><td></td></tr></table>

# LoginStartScanningFragment
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Handles user input for username, email, and phone number during login.</td><td>MainActivity</td></tr><tr><td>Initializes Firebase authentication and anonymous sign-in.</td><td>FirebaseAuth</td></tr><tr><td>Creates or updates user profile data in ProfileViewModel.</td><td>FirebaseUser</td></tr><tr><td>Navigates to the EventList screen after successful profile setup.</td><td>ProfileModel</td></tr><tr><td>Ensures a Firebase user session exists upon resuming the fragment.</td><td>ProfileViewModel</td></tr><tr><td></td><td>NavHostFragment</td></tr></table>

# LoginViewFragment
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Serves as the entry point for the login process.</td><td>MainActivity</td></tr><tr><td>Provides navigation options to start scanning or view login criteria.</td><td>NavHostFragment</td></tr><tr><td>Manages navigation flow between login-related fragments.</td><td>LoginStartScanningFragment</td></tr><tr><td></td><td>LoginCriteriaFragment</td></tr></table>

# LoginViewModel
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Manages Firebase authentication and user session state.</td><td>FirebaseAuth</td></tr><tr><td>Observes and exposes LiveData for user authentication and new-user status.</td><td>FirebaseUser</td></tr><tr><td>Coordinates with ProfileViewModel to ensure each Firebase user has a profile.</td><td>ProfileViewModel</td></tr><tr><td>Handles anonymous sign-in and initialization of default profiles.</td><td>ProfileModel</td></tr></table>

# DrawReplacement
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Draw a replacement entrant from the waiting pool when needed.</td><td>Event</td></tr><tr><td>Show a brief summary of the selection outcome.</td><td></td></tr></table>

# DrawReplacementConfirm
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Confirm the replacement draw action before it executes.</td><td>DrawReplacement</td></tr><tr><td></td><td>Event</td></tr></table>

# EventFeedView/Waitlist
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>(For reference) show simple status chips next to each event item.</td><td>Event</td></tr><tr><td>Avoid promising real-time updates beyond basic refresh.</td><td></td></tr></table>

# MainActivity
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Serves as the core entry point and controller for the Rocket Radar app.</td><td>FirebaseAuth</td></tr><tr><td>Manages authentication, navigation, permissions, and global app lifecycle events.</td><td>FirebaseUser</td></tr><tr><td>Handles user sign-in (anonymous or returning) via FirebaseAuth.</td><td>FirebaseMessaging</td></tr><tr><td>Connects to Firebase Cloud Messaging (FCM) for push notification registration.</td><td>FirebaseFirestore</td></tr><tr><td>Requests location and notification permissions dynamically based on user settings.</td><td>ProfileViewModel</td></tr><tr><td>Updates user geolocation and last login timestamp in Firestore through ProfileRepository.</td><td>ProfileRepository</td></tr><tr><td>Handles QR code intents (for viewing or sharing event QR codes) and initializes related dialogs.</td><td>ProfileModel</td></tr><tr><td>Provides a method for showing or hiding the bottom navigation bar across fragments.</td><td>QRDialog</td></tr><tr><td></td><td>FusedLocationProviderClient</td></tr><tr><td></td><td>NavHostFragment</td></tr><tr><td></td><td>NavigationUI</td></tr><tr><td></td><td>RadarDefaultViewFragment</td></tr><tr><td></td><td>EventRepository</td></tr><tr><td></td><td>Android Permission APIs</td></tr></table>

# RadarDefaultViewFragment
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Displays a placeholder or default screen for the Radar view.</td><td>MainActivity</td></tr><tr><td>Hides the main bottom navigation bar while active to emphasize the fragment content.</td><td>Navigation Framework (NavHostFragment)</td></tr><tr><td>Acts as a neutral landing view before users navigate to specific app functions.</td><td></td></tr></table>

# Notification
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Represents a single notification entity stored in Firestore.</td><td>NotificationRepository</td></tr><tr><td>Contains event details, timestamp, and read status.</td><td>NotificationAdapter</td></tr><tr><td>Automatically maps Firestore document fields through annotations.</td><td>Firestore (DocumentId, ServerTimestamp)</td></tr><tr><td>Supports both global notifications and user-specific notification stubs.</td><td></td></tr></table>

# NotificationRepository
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Manages Firestore operations for creating, reading, and updating notifications.</td><td>FirebaseAuth</td></tr><tr><td>Observes real-time user notifications via snapshot listeners.</td><td>FirebaseFirestore</td></tr><tr><td>Sends event notifications to user groups while respecting user preferences.</td><td>Notification</td></tr><tr><td>Creates centralized notification content and distributes references to users.</td><td>NotificationFragment</td></tr><tr><td></td><td>MyFirebaseMessagingService</td></tr></table>

# MyFirebaseMessagingService
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Handles incoming Firebase Cloud Messaging (FCM) notifications.</td><td>FirebaseMessagingService</td></tr><tr><td>Displays system-level notifications when the user has them enabled.</td><td>NotificationManager</td></tr><tr><td>Manages notification channels for different Android versions.</td><td>NotificationRepository</td></tr><tr><td>Logs received messages and new FCM tokens.</td><td>SharedPreferences</td></tr><tr><td>Deprecated in favor of backend Cloud Functions but retained for fallback use.</td><td></td></tr></table>

# NotificationAdapter
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Binds notification data to RecyclerView items for display in the UI.</td><td>Notification</td></tr><tr><td>Differentiates between unread, read, and separator view types.</td><td>NotificationRepository</td></tr><tr><td>Provides an empty state when no notifications exist.</td><td>NotificationFragment</td></tr><tr><td>Handles marking notifications as read via repository updates.</td><td>RecyclerView</td></tr></table>

# NotificationFragment
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Displays a list of notifications for the current user.</td><td>NotificationAdapter</td></tr><tr><td>Observes real-time updates from NotificationRepository.</td><td>NotificationRepository</td></tr><tr><td>Handles UI visibility for empty states and back navigation.</td><td>MainActivity</td></tr><tr><td>Sorts notifications by read status and timestamp.</td><td>RecyclerView</td></tr></table>

# CancelInvitedEntrant
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Let organizer cancel an invitation for a specific entrant.</td><td>Event</td></tr><tr><td>Require confirmation before applying.</td><td>InvitedEntrants</td></tr></table>

# EntrantListView
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Show entrants who joined the waiting list or were selected.</td><td>Event</td></tr><tr><td>Provide basic tabs or filters for Selected / Cancelled / Final.</td><td>User</td></tr><tr><td>Read-only by default; destructive actions go through dedicated screens.</td><td></td></tr></table>

# InvitedEntrants
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>List entrants who received invitations to sign up.</td><td>Event</td></tr><tr><td>Provide simple status indicators (accepted / declined / pending).</td><td>User</td></tr></table>

# SendNotificationScreenFragment
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Send a simple message to a chosen group (waiting list, selected, or cancelled.)</td><td>Event</td></tr><tr><td>Do not promise templates or rich formatting.</td><td>NotificationFragment</td></tr></table>

# EntrantMapView
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Show locations where entrants joined (if geo enabled).</td><td>MapChart</td></tr><tr><td>Pan/zoom map; select a point to see minimal entrant info.</td><td>Event</td></tr><tr><td></td><td>User</td></tr></table>

# AccountSettingsFragment
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Allows users to view and edit their account settings, including username, email, phone, and preferences.</td><td>ProfileViewModel</td></tr><tr><td>Validates input before saving using InputValidator.</td><td>ProfileModel</td></tr><tr><td>Updates and persists changes via ProfileViewModel.</td><td>InputValidator</td></tr><tr><td>Provides an option to delete the user’s account with confirmation dialogue.</td><td>NavHostFragment</td></tr><tr><td>Hides the navigation bar while editing settings.</td><td>MaterialAlertDialogBuilder</td></tr><tr><td></td><td>MainActivity</td></tr></table>

# InputValidator
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Provides static validation utilities for user input fields.</td><td>AccountSettingsFragment</td></tr><tr><td>Ensures email and phone inputs match standard patterns or are left blank if optional.</td><td>TextInputEditText</td></tr><tr><td>Cleans text fields by trimming whitespace.</td><td></td></tr></table>

# ProfileFragment
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Displays the user’s profile and event history.</td><td>ProfileViewModel</td></tr><tr><td>Observes ProfileViewModel for live profile updates.</td><td>ProfileModel</td></tr><tr><td>Uses EventRepository to load event data related to the user.</td><td>EventRepository</td></tr><tr><td>Filters between "My Events" and "History" using toggle buttons.</td><td>EventAdapter</td></tr><tr><td>Navigates to AccountSettingsFragment or EventViewFragment.</td><td>EventViewFragment</td></tr><tr><td></td><td>MainActivity</td></tr></table>

# ProfileRepository
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Handles CRUD operations for user profiles in Firestore.</td><td>FirebaseFirestore</td></tr><tr><td>Updates, reads, and deletes profile data.</td><td>FirebaseUser</td></tr><tr><td>Provides atomic array operations for event ID updates using FieldValue.</td><td>ProfileModel</td></tr><tr><td>Manages geolocation and login timestamps.</td><td>ProfileViewModel</td></tr></table>

# ProfileModel
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Represents the user’s profile data model.</td><td>ProfileRepository</td></tr><tr><td>Stores identity, contact information, settings, and event participation lists.</td><td>ProfileViewModel</td></tr><tr><td>Provides safe defaults for Firestore deserialization.</td><td>EventRepository</td></tr><tr><td>Manages helper methods for modifying waitlist and event lists.</td><td>Firestore (GeoPoint, Timestamp)</td></tr></table>

# User
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Represents the currently authenticated app user.</td><td>FirebaseAuth</td></tr><tr><td>Interacts indirectly through ProfileModel for stored information.</td><td>ProfileModel</td></tr><tr><td>Holds transient authentication state managed by FirebaseAuth.</td><td>ProfileViewModel</td></tr><tr><td>Controls personal settings such as notifications, geolocation, and account details.</td><td>AccountSettingsFragment</td></tr><tr><td>Participates in events, notifications, and waitlists tracked via Firestore.</td><td>ProfileFragment</td></tr><tr><td></td><td>EventRepository</td></tr><tr><td></td><td>NotificationRepository</td></tr></table>

# ProfileViewModel
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Acts as a bridge between ProfileRepository and the UI.</td><td>ProfileRepository</td></tr><tr><td>Maintains LiveData for user profile and deletion success state.</td><td>ProfileModel</td></tr><tr><td>Listens for real-time updates on a specific user’s profile document.</td><td>FirebaseAuth</td></tr><tr><td>Supports updating, deleting, and reading profiles while ensuring lifecycle safety.</td><td>FirebaseFirestore</td></tr><tr><td></td><td>AccountSettingsFragment</td></tr><tr><td></td><td>ProfileFragment</td></tr></table>

# QRDialog
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Displays a QR code in a Material dialog for event sharing or attendance.</td><td>QRBase</td></tr><tr><td>Uses QRGenerator to create a scannable Bitmap from an event ID.</td><td>QRGenerator</td></tr><tr><td>Allows users to share the QR code as an image through Android’s share intent system.</td><td>MaterialAlertDialogBuilder</td></tr><tr><td>Handles temporary file creation and cleanup for safe sharing.</td><td>DialogQrcodeBinding</td></tr><tr><td></td><td>Android Intent system</td></tr></table>

# QRCode
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>store encoded data of an event</td><td>QRCodeGeneratorController</td></tr><tr><td></td><td>Event</td></tr></table>

# QRCodeGeneratorView
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>display the generated QR code to the user</td><td>QRCodeGeneratorController</td></tr><tr><td>show share and download buttons</td><td></td></tr><tr><td>notify controller if button is pressed</td><td></td></tr></table>

# QRCodeCameraScanner
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>handles QR code scanning in camera</td><td>QRCode</td></tr><tr><td>redirects user to app and opens proper event</td><td>Event</td></tr></table>

# QRCodeGeneratorController
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>generate a unique QR code for an event organizer</td><td>QRCode</td></tr><tr><td>provide the QR code to the view for display</td><td>QRCodeGeneratorView</td></tr><tr><td>handle share and download requests</td><td></td></tr></table>

# QRGenerator
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Encodes event data into a QR code following Android Intent URI standards.</td><td>QRBase</td></tr><tr><td>Generates Bitmap images of QR codes using Nayuki’s QRCode library.</td><td>QRDialog</td></tr><tr><td>Used by QRDialog and other QR-based views to visually represent event data.</td><td>io.nayuki.qrcodegen.QrCode</td></tr><tr><td>Handles pixel-level rendering for optimal scan reliability.</td><td>Android Bitmap APIs</td></tr></table>

# ColorSelector
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Switch between custom and default color selection.</td><td>Color</td></tr><tr><td>Allow the definition of a list of default colors in a resource file.</td><td>Event</td></tr><tr><td>Allow the code that spawned this color selector to specify a callback which the selector can use to immediatly notify the caller when a new color is chosen.</td><td>EventManagementFragment</td></tr><tr><td>Close the selector when the user clicks off of the bottom sheet.</td><td></td></tr><tr><td>Allows self to be attached to any view.</td><td></td></tr></table>

# MapChart
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Given a list of lat and long coord display a map with those points drawn on the map.</td><td>Event</td></tr><tr><td>Allow the organizer to pan around the map.</td><td>User</td></tr><tr><td>Allow the organizer to click on a point and see which user it is associated with.</td><td>EventFragment</td></tr></table>

# AppData
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Store the global data associated to the app.</td><td>User</td></tr><tr><td>Who if anybody is logged in?</td><td></td></tr><tr><td>Are we currently in admin mode?</td><td></td></tr></table>

# EventLotteryStatus
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Be visually interesting.</td><td>Event</td></tr><tr><td>Convey to the user the current state of the event's lottery.</td><td></td></tr></table>

# MainNavigationBar
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Provide bottom/top navigation between Event Feed, Create/Edit, Notifications, and Profile.</td><td>AppData</td></tr><tr><td>Switch menu to AdminNavigationBar when AppData indicates admin mode.</td><td>EventFeedView</td></tr><tr><td></td><td>EventCreationWizard</td></tr><tr><td></td><td>NotificationFragment</td></tr><tr><td></td><td>ProfileFragment</td></tr><tr><td></td><td>AdminNavigationBar</td></tr></table>

# LogInView
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>Identify the user by device (passwordless) and initialize a User profile.</td><td>AppData</td></tr><tr><td>Handle signin/out and handoff to MainNavigationBar.</td><td>User</td></tr><tr><td></td><td>ProfileFragment</td></tr></table>

# MainFragmentMenu
<table><tr><th>Responsibilities</th><th>Collaborators</th></tr><tr><td>For Entrant/Organizer allow navigation between an event feed, event creation area and profile/settings management area.</td><td>EventFeedView</td></tr><tr><td>Change navigation options when the user is in Admin mode to the differnt content types admins can browse and delete.</td><td></td></tr></table>
