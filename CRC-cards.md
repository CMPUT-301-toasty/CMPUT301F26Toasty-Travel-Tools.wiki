## Actor Classes
 
Entrants, Campsite Owners and Admins are all stored as a `UserProfile` (in the `entrants` collection). The `role` field says which one they are.
 
### Class : Entrant (UserProfile, role = entrant)
 
| Responsibility | Collaborators |
| :--- | :--- |
| Keeps the entrant's personal information (name, email, optional phone), identified by device ID | |
| Updates or deletes their own profile | |
| Uploads or removes a profile picture | Image |
| Searches for campsites by name, location, date, number of guests and tags | Campsite |
| Scans a campsite's QR code to open its details | QR Code, Campsite |
| Views details about campsites | Campsite |
| Joins a lottery's waitlist for campsite reservations | Lottery |
| Knows the lotteries they joined, won or lost | Lottery |
| If chosen in a draw, claims a spot (picks dates and guests and accepts the campsite rules) or declines it | Lottery, Reservation, Campsite |
| Cancels their own reservation | Reservation |
| Messages the campsite owner about a reservation | Message, Campsite Owner, Reservation |
| Leaves a rating and optional written review for a campsite they stayed at | Review, Reservation, Campsite |
| Turns notifications on or off | Notification |
 
---
 
### Class : Campsite Owner (UserProfile, role = owner)
 
| Responsibility | Collaborators |
| :--- | :--- |
| Knows which campsites it owns | Campsite |
| Lists, edits and deletes its campsites, including their rules and tags | Campsite |
| Uploads and removes images for a campsite | Image, Campsite |
| Creates and edits lotteries for its campsites (registration dates, booking window, number of winners, waitlist capacity) | Lottery |
| Invites other owners to add their campsites to a lottery, and accepts or declines invites from others | LotteryInvite, Lottery |
| Views and cancels reservations at its campsites | Reservation |
| Messages entrants who have reserved its campsites | Message, Entrant, Reservation |
| Sends notifications to entrants on a lottery's waitlist and views the notifications it has sent | Notification, Lottery |
 
---
 
### Class : Admin (UserProfile, role = admin)
 
| Responsibility | Collaborators |
| :--- | :--- |
| Browses and removes Entrant and Campsite Owner profiles (removing an owner also removes their campsites) | Entrant, Campsite Owner, Campsite |
| Browses and removes Campsites | Campsite |
| Browses and removes Images | Image |
| Removes ratings and reviews | Review |
| Views logs of notifications and messages | Notification, Message |
 
---
 
## Model Classes
 
### Class : Campsite
 
| Responsibility | Collaborators |
| :--- | :--- |
| Keeps the campsite's details: name, description, location, occupancy limit, tags | |
| Knows its owner | Campsite Owner |
| Keeps its images | Image |
| Keeps the owner's rules, which entrants must accept before booking | Reservation |
| Keeps its average rating from reviews | Review |
| Has a QR code generated from its ID | QR Code |
| Can be part of one or more lotteries | Lottery |
 
---
 
### Class : QR Code
 
| Responsibility | Collaborators |
| :--- | :--- |
| Encodes a campsite's ID and is displayed on its details page | Campsite |
| When an entrant scans it, opens that campsite's details, where they can join its lottery | Entrant, Campsite, Lottery |
 
---
 
### Class : Lottery
 
| Responsibility | Collaborators |
| :--- | :--- |
| Knows the campsites it covers and the owner(s) running it | Campsite, Campsite Owner |
| Keeps the registration period and the booking window | |
| Keeps a waitlist of entrants, up to an optional capacity | Entrant |
| Draws the number of winners set by the owner, once, after registration ends (the owner can't win) | Entrant |
| Notifies winners and losers of the result, once each | Notification |
| Lets each winner claim one spot or decline it, until no spots are left | Entrant, Reservation |
| Rejects claims outside the booking window, over the occupancy limit, or overlapping another winner's dates | Reservation, Campsite |
 
---
 
### Class : LotteryInvite
 
| Responsibility | Collaborators |
| :--- | :--- |
| Keeps an invitation from a lottery's creator to another owner | Campsite Owner, Lottery |
| Keeps whether the invite is pending, accepted or declined | |
| When accepted, adds the invited owner as a co-owner of the lottery | Lottery |
 
---
 
### Class : Reservation
 
| Responsibility | Collaborators |
| :--- | :--- |
| Holds a campsite booking for a lottery winner: dates and number of guests | Lottery, Campsite, Entrant |
| Keeps a copy of the rules the entrant accepted and when | Campsite |
| Keeps whether it is active or cancelled | |
| Can be cancelled by the entrant or the campsite owner | Entrant, Campsite Owner |
| Sends a notification when it is confirmed or cancelled | Notification |
| Can be downloaded as a CSV file | |
| Keeps the entrant's rating and review for the stay | Review |
 
---
 
### Class : Message
 
| Responsibility | Collaborators |
| :--- | :--- |
| Keeps a chat message about a reservation between an entrant and a campsite owner | Entrant, Campsite Owner, Reservation |
| Keeps the sender, receiver, text and send time | |
| Can be viewed by Admins in the message logs | Admin |
 
---
 
### Class : Review
 
| Responsibility | Collaborators |
| :--- | :--- |
| Keeps an entrant's rating (0–5) and optional written review for a stay | Entrant, Reservation, Message |
| Updates the campsite's average rating | Campsite |
| Can be removed by an Admin | Admin |
 
---
 
### Class : Notification
 
| Responsibility | Collaborators |
| :--- | :--- |
| Tells entrants if they won or lost a lottery draw | Entrant, Lottery |
| Tells entrants when their reservation is confirmed or cancelled | Entrant, Reservation |
| Carries messages from owners to the entrants on a lottery's waitlist | Campsite Owner, Lottery |
| Is not sent to entrants who turned notifications off | Entrant |
| Is logged so Admins (and the sending owner) can view it | Admin, Campsite Owner |
 
---
 
### Class : Image
 
| Responsibility | Collaborators |
| :--- | :--- |
| Keeps an image uploaded by a Campsite Owner to promote their Campsite | Campsite Owner, Campsite |
| Keeps an image uploaded by an Entrant as their profile picture | Entrant |
| Can be removed by an Admin | Admin |
 
---
 
### Class : AccessibilitySettings
 
| Responsibility | Collaborators |
| :--- | :--- |
| Keeps the user's colour-blind palette and text, button and component sizes | |
| Is saved on the device and applied to the whole app | AccessibilityPreferences |
 
---
 
## Controller Classes
 
### Class : CampsiteRepository
 
| Responsibility | Collaborators |
| :--- | :--- |
| Stores, updates and retrieves Campsites | Campsite |
| Uploads and deletes campsite images | Image |
| Deleting a campsite also removes its reservations and its place in lotteries | Reservation, Lottery |
 
---
 
### Class : LotteryRepository
 
| Responsibility | Collaborators |
| :--- | :--- |
| Stores, updates and listens for changes to Lotteries | Lottery |
| Adds entrants to a waitlist without going over its capacity | Lottery, Entrant |
| Sends, accepts and declines lottery invites | LotteryInvite |
 
---
 
### Class : ReservationRepository
 
| Responsibility | Collaborators |
| :--- | :--- |
| Stores and retrieves Reservations | Reservation |
| Removes ratings and reviews and recalculates the campsite's rating | Review, Campsite |
 
---
 
### Class : MessageRepository
 
| Responsibility | Collaborators |
| :--- | :--- |
| Sends and stores Messages | Message |
| Listens for new messages in a conversation, oldest first | Message, Reservation |
 
---
 
### Class : AccessibilityPreferences
 
| Responsibility | Collaborators |
| :--- | :--- |
| Saves and loads accessibility settings on the device | AccessibilitySettings |