## Actor Classes

### Class: Campsite 

| Responsibility | Collaborators |
| :--- | :--- |
| Class Responsilbilites:<br> * They are first-come first-serve<br> * Has a QR code which shows details about it<br><br> User Actions:<br> * Details are edited by Campsite Owners<br> * Entrants who win the Lottery can reserve it | Entrant, Campsite Owner, Lottery system, QR code, Schedule, Reservation, Image, Review |

---

### Class : QR code

| Responsibility | Collaborators |
| :--- | :--- |
| Class Responsibilities:<br> * Provides a way to access the lottery<br> *  Shows details about campsite<br><br> User Actions:<br> * Scanned by an entrant | Campsite, Lottery system

---

### Class : Campsite Owner

| Responsibility | Collaborators |
| :--- | :--- |
| Class Responsibilities<br> * Knows which campsites it owns<br> * Knows the campsites associated to the campsite<br><br> User Actions:<br> * Posts campsite(s) for a block of time let entrants join the lottery system<br> * Sends messages to entrants who have reserved their campsite<br> * Manages campsite details and also the lottery which the campsite is associated with<br> * Uploads images for the campsite | Entrant, Lottery system, QR Code, Campsite, Image, Chatting System, Reservation, Schedule, Notification

---

### Class : Entrant

| Responsibility | Collaborators |
| :--- | :--- |
| Class Responsibilities: * Personal Information<br> * Knows the lotteries it joined<br> *  <br> * Joins lottery draws for campsite reservations<br><br> User Actions:<br> * Joins lottery draws for campsite reservations<br> * Searches for campsites<br> * View details about campsites<br> * Make reservations if chosen by the lottery<br> * Scans QR codes<br> * Updates personal information<br> * Message campsite owners if they have reserved a campsite<br> * Uploads profile picture | Campsite, Campsite owner, Lottery System, QR Code, Image, Chatting System, Notifications, Review

---

### Class : Admin

| Responsibility | Collaborators |
| :--- | :--- |
| Able to browse through Campsites and Entrants and remove them if needed. Can also remove an Image or Campsite Owners. Sees logs of notifications and logs of the Chatting System  | Campsite, Entrant, Image, Campsite Owner, Chatting System, Notifications

---

### Class : Lottery System

| Responsibility | Collaborators |
| :--- | :--- |
| Pools list of entrants for a Campsite draw. Entrants are able to join the lottery pool through QR code. Picks an amount of Entrants which is set by Campsite Owner. Entrants whose names are drawn are notified by the system. However, bookings are first-come first-serve so the system should not allow more reservations than allowed. Sends a Notification to all Entrants when the registration ends. | Entrant, Campsite, Campsite Owner, QR Code, Notifications, Reservation

---

### Class : Reservation

| Responsibility | Collaborators |
| :--- | :--- |
| Holds a spot in a Campsite for an Entrant who chosen by the Lottery System for a Campsite. Can be viewed or rejected by Campsite Owners. Entrants can cancel a Reservation | Campsite, Entrant, Lottery System, Campsite Owner, Schedule, Notification. 

---

### Class : Schedule

| Responsibility | Collaborators |
| :--- | :--- |
| Shows a Campsite's availability to Entrants set by Campsite Owner. Also used by Entrants to make a Reservation.  | Campsite, Entrant, Campsite Owner, Reservation

---

### Class : Campsite Database

| Responsibility | Collaborators |
| :--- | :--- |
| Store and retrieve Campsites and their details, Reservation lists, and real-time status updates. | Campsite

---

### Class : Chatting System

| Responsibility | Collaborators |
| :--- | :--- |
| Allow Entrants and Campsite Owners to communicate. | Entrants, Campsite Owner

---

### Class : Image 

| Responsibility | Collaborators |
| :--- | :--- |
| Uploaded by Campsite Owner to promote their Campsite or by Entrants to be used as a profile picture.  | Campsite Owner, Campsite, Entrant, Admin

---

### Class : Review

| Responsibility | Collaborators |
| :--- | :--- |
| Rating written by Entrant for a Campsite. Shows quality of a Campsite | Entrant, Campsite

---

### Class : Notification

| Responsibility | Collaborators |
| :--- | :--- |
| Notifies Entrants if they win or lose a Lottery draw. Admins can view logs of Notifications. Entrants can opt-out of receiving Notifications.  | Lottery System, Entrant, Admin

---