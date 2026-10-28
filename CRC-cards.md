## Actor Classes

### Class: Campsite 

| Responsibility | Collaborators |
| :--- | :--- |
| Keeps a QR code that shows the details of the campsite | QR code |
| Allows owners to edit the details of the campsite | Campsite Owner |
| Allows Entrants who win the Lottery System draw to reserve the campsite | Entrant, Lottery System | 
| Reservations are first-come first-serve | 
| Have not used these yet --> Schedule, Reservation, Image, Review |

---

### Class : QR code

| Responsibility | Collaborators |
| :--- | :--- |
| Provides a way to access the lottery | Lottery System |
| Shows details about campsite | Campsite |
| Allows an entrant to scan it | 

---

### Class : Campsite Owner

| Responsibility | Collaborators |
| :--- | :--- |
| Knows which campsites it owns | Campsite | 
| Knows the lotteries associated to the campsite | Lottery System |
| Posts campsite(s) for a block of time to let entrants to join the lottery system | Reservation |
| Sends messages to entrants who have reserved their campsite | Chatting system, entrant, notification | 
| Allows uploading images for a campsite | Image |
| Have not used these yet -->  QR Code, Schedule | 

---

### Class : Entrant

| Responsibility | Collaborators |
| :--- | :--- |
| Allows joining lottery draws for campsite reservations | Lottery System
| View details about campsites | Campsite |
| Scans QR codes | QR Code |
| Message campsite owners if they have reserved a campsite | Chatting system, Campsite Owner, Notifications |
| Uploads profile picture | Image |
| Makes reservations if chosen by the lottery | 
| Keeps the Personal Information of the Entrant | 
| Knows the lotteries that the Entrant joined |
| Allows searching for campsites | 
| Updates personal information | 
| Have not used these yet --> Review |

---

### Class : Admin

| Responsibility | Collaborators |
| :--- | :--- |
| Allow browsing through Campsites and Entrants | Campsite, Entrant |
| Allow removing of Entrant, Campsite Owner, Campsite, or Image | Entrant, Campsite Owner, Campsite, Image |
| Sees logs of notifications and logs of the Chatting System | Chatting system, Notifications |

---

### Class : Lottery System

| Responsibility | Collaborators |
| :--- | :--- |
| Keeps a pool of Entrants for a Campsite Draw | Entrant, Campsite |
| Allows Entrants to join through a QR Code | QR Code |
| Picks an amount of Entrants which is set by Campsite Owner | Campsite Owner |
| Sends a Notification to all Entrants when the registration ends | Notification |
| Tells drawn Entrants that they were chosen through a Notification --> do we need both?!? |
| Ensures no more Reservations are made than allowed, since bookings are first-come first-serve | Reservation |

---

### Class : Reservation

| Responsibility | Collaborators |
| :--- | :--- |
| Holds a spot in a Campsite for an Entrant who the Lottery System has chosen | Lottery System, Campsite, Entrant |
| Allows Campsite Owners to view and reject the Reservation | Campsite Owner |
| Allows the Entrant to cancel the Reservation | Entrant | 
| Have not used these yet --> Schedule, Notification |

---

### Class : Schedule

| Responsibility | Collaborators |
| :--- | :--- |
| Keeps a Campsite's availability to Entrants that is set by Campsite Owner | Campsite Owner
| Displays the availability of a Campsite to Entrants | Campsite, Entrant | 
| Allows Entrants to use it to make a Reservation | Reservation | 

---

### Class : Campsite Database

| Responsibility | Collaborators |
| :--- | :--- |
| Store and retrieve Campsites and their details | Campsite |
| Store and retrieve Reservation Lists and their details |
| Store and retrieve real-time status updates and their details |

---

### Class : Chatting System

| Responsibility | Collaborators |
| :--- | :--- |
| Allows Entrants and Campsite Owners to communicate | Entrants, Campsite Owner |

---

### Class : Image 

| Responsibility | Collaborators |
| :--- | :--- |
| Keeps an image uploaded by a Campsite Owner to promote their Campsite | Campsite Owner, Campsite |
| Keeps an image uploaded by an Entrant as their profile picture | Entrant |
| Have not used these yet --> Admin |

---

### Class : Review

| Responsibility | Collaborators |
| :--- | :--- |
| Keeps a rating written by Entrant for a Campsite | Entrant, Campsite |
| Displays the quality of a Campsite | 

---

### Class : Notification

| Responsibility | Collaborators |
| :--- | :--- |
| Notifies Entrants if they win or lose a Lottery draw | Entrant, Lottery System |
| Allow Admins to view logs of Notifications | Admin |
| Allow Entrants to opt out of receiving Notifications | Entrant |

---