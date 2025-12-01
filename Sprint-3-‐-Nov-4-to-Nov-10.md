# Week 3 - Nov 4 to Nov 10
## Assignments

### Arthur
- Finish the profile

### Bernabe
- Work on firebase relations from users and events
- Work on filtering

### Braden
- Work on sending notifications
- Work on geolocation

### Matthew
- [X] Pass `FirebaseFirestore` object to `CreateEventActivity` so event can be created.
- [X] Event categories
- [X] Push event to firestore on create.
- [X] (US 02.04.01 #33) deal with image upload. Serialize to base64 and store in event document.
- [X] (US 02.04.02 #34) Refactor XML to use `Fragment` for each input section so they can be easily used in modify event activity.
- [X] Back button.
- [X] Input validation to gate next button on `CreateEventActivity`
- [X] QR code scanning by intent in `AndroidManifest.xml`
- [X] QR display by library.

### Laurie

## Sprint

### Arthur
- Will add validation of user input in account settings
- Will add tests for profile logic and firestore
- Will add logic for deleting user account (US 01.02.04)
- Will add documentation for code
- Will complete missing storyboards

### Bernabe
- Pair-programmed with Braden for to complete Geolocation 
- Worked on filtering with Mathew
- Fixed bugs from calling an old document key for firebase
- Connected the disable geolocation permission from the app to the permission of the app in device settings
- Pair-debugged with Braden to fix notification view
- Worked on UML with Mathew
- Generate javadocs for the files in the event folder
- Add events that you've created My Events
- Join and leave waitlist that adds users to events
- Major fix for geolocation

### Braden
- Pair-programmed with Bernabe for to complete Geolocation
- Fixed bugs for join/leave waitlist and event creation persistence
- Completed logic for sending notifications to users from specific groups
- Pair-debugged with Bernabe to fix notification view
- Implemented the toggle logic for receiving notifications
- Generated javadocs for files in notifications and QR folders
- Updated the ui/storyboard
- Touched up the UML for notifications
- Created a fragment and xml file for the filtering
- Added dependency location jar file for generation of javadoc
- generated javadoc 
- wrote unit tests for profile

### Matthew
Put it up above as checklist

### Laurie
- Added complete Login XMLs
- Added complete Login pathing for new vs returning users
- Added complete Login interaction with Firebase for creating accounts (no null users)
- Added resume Login logic for repeated deletes
- Bug fixes for deleting accounts
