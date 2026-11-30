# User Interface Mockups — Admin

This page presents the user interface mockups for the Admin role of our campsite application. The screens illustrate the main admin functions and the controls used to complete them.

## 1. Admin Dashboard


The main entry point to the admin functions.

<img width="412" height="916" alt="Admin dashboard" src="https://github.com/user-attachments/assets/fa3f6395-7200-4921-9b57-f71e0e429c84" />
<img width="1080" height="2424" alt="image" src="https://github.com/user-attachments/assets/54b482fa-716f-4518-9954-d0685b34b42b" />


**Requirements:** Admin navigation to the required features.

## 2. Registered Campsites

Allows the admin to browse registered campsites and remove them when required.

<img width="412" height="916" alt="Registered campsites" src="https://github.com/user-attachments/assets/6cd777cd-0e5c-4bfc-83c4-33a50ad4429d" />

**Requirements:** US 03.04.01, US 03.01.01

## 3. User Profiles

Allows the admin to browse profiles and remove profiles when required.

<img width="412" height="916" alt="User profiles" src="https://github.com/user-attachments/assets/3ac6c6ff-c16a-4f36-95f5-7e1e60b33642" />

**Requirements:** US 03.05.01, US 03.02.01

## 4. Uploaded Images

Allows the admin to browse uploaded images and remove images when required.

<img width="412" height="916" alt="Uploaded images" src="https://github.com/user-attachments/assets/33d6de42-2c5c-4b5f-9845-3533806197d1" />

**Requirements:** US 03.06.01, US 03.03.01

## 5. Notification Logs

Allows the admin to review notification records.
<img width="412" height="916" alt="Notification logs" src="https://github.com/user-attachments/assets/267c2c7c-c107-4bcd-bcf4-b993c77a974e" />

**Requirement:** US 03.08.01

## 6. Message Logs

Allows the admin to review messages between campsite owners and entrants who reserved a campsite.

<img width="412" height="916" alt="Message logs" src="https://github.com/user-attachments/assets/010e4369-2237-4145-ad45-9848ecdebc93" />

**Requirement:** US 03.12.01

## 7. Owner Moderation

Allows the admin to remove campsite owners who violate app policy.

<img width="412" height="916" alt="Owner moderation" src="https://github.com/user-attachments/assets/dab2df72-2adc-42c2-9613-9f1cdead5b20" />

**Requirement:** US 03.07.01

## 8. Admin Profile and Role Switching

Allows the admin to act as a campsite owner and/or entrant using the admin profile.

<img width="412" height="916" alt="Admin profile" src="https://github.com/user-attachments/assets/817b3d1a-f4ff-46ff-895f-0d5e82dc97fb" />

**Requirement:** US 03.11.01

## 9. Confirmation Dialogs
<img width="412" height="916" alt="Confirm profile removal" src="https://github.com/user-attachments/assets/ef384e12-a463-4260-8fb6-7da4e23a3660" />
<img width="412" height="916" alt="Confirm image removal" src="https://github.com/user-attachments/assets/5222db8f-7b8d-4382-a636-2d181a8e8a32" />
<img width="412" height="916" alt="Confirm owner removal" src="https://github.com/user-attachments/assets/8899799f-b015-4d04-a99c-9896f462b499" />
<img width="412" height="916" alt="Confirm campsite removal" src="https://github.com/user-attachments/assets/f22e7b0b-820e-4c7b-9a0b-5da8ed417409" />





## Storyboard Use Case Flows

This page illustrates the sequence of actions an admin takes to complete the main administrative tasks. Arrows show transitions between interface states, and each storyboard references the relevant user stories.

## 1. Remove a User profile

    
<table>
<tr>
<td align="center">
<img src="https://github.com/user-attachments/assets/fa3f6395-7200-4921-9b57-f71e0e429c84" alt="Admin Dashboard" width="280" />
<br>
Admin Dashboard
</td>

<td align="center">
Admin selects Campsites
<br><br>
<strong>→</strong>
</td>

<td align="center">
<img src="https://github.com/user-attachments/assets/6cd777cd-0e5c-4bfc-83c4-33a50ad4429d" alt="Registered Campsites" width="280">
<br>
Campsite List
</td>
</tr>
</table>

<table>
<tr>
<td align="center" width="35%">
<img src="https://github.com/user-attachments/assets/6cd777cd-0e5c-4bfc-83c4-33a50ad4429d" alt="Registered Campsites" width="280" />
<br>Campsite List
</td>

<td align="center" width="30%">
Admin selects Remove on a campsite
<br><br>
<strong>→</strong>
</td>

<td align="center" width="35%">
<img src="https://github.com/user-attachments/assets/f22e7b0b-820e-4c7b-9a0b-5da8ed417409" alt="Remove Campsite Confirmation" width="280" />
<br>Remove Campsite Confirmation
</td>
</tr>
</table>



<table>
<tr>
<td align="center" width="35%">
<img src="https://github.com/user-attachments/assets/f22e7b0b-820e-4c7b-9a0b-5da8ed417409" alt="Remove Campsite Confirmation" width="280" />
<br>Confirmation Dialog
</td>

<td align="center" width="30%">
Admin confirms campsite removal
<br><br>
<strong>→</strong>
</td>

<td align="center" width="35%">
<img src="https://github.com/user-attachments/assets/6cd777cd-0e5c-4bfc-83c4-33a50ad4429d" alt="Updated Campsite List" width="280" />
<br>Updated Campsite List
<br><br>
<em>The removed campsite no longer appears.</em>
</td>
</tr>
</table>


## 2. Remove a User Profile

<table>
<tr>
<td align="center" width="35%">
<img src="https://github.com/user-attachments/assets/fa3f6395-7200-4921-9b57-f71e0e429c84" alt="Admin Dashboard" width="280" />
<br>Admin Dashboard
</td>

<td align="center" width="30%">
Admin selects Profiles
<br><br>
<strong>→</strong>
</td>

<td align="center" width="35%">
<img src="https://github.com/user-attachments/assets/3ac6c6ff-c16a-4f36-95f5-7e1e60b33642" alt="User Profiles" width="280" />
<br>User Profiles
</td>
</tr>
</table>


<table>
<tr>
<td align="center" width="35%">
<img src="https://github.com/user-attachments/assets/3ac6c6ff-c16a-4f36-95f5-7e1e60b33642" alt="User Profiles" width="280" />
<br>User Profiles
</td>

<td align="center" width="30%">
Admin selects a profile and taps Remove
<br><br>
<strong>→</strong>
</td>

<td align="center" width="35%">
<img src="https://github.com/user-attachments/assets/ef384e12-a463-4260-8fb6-7da4e23a3660" alt="Confirm Profile Removal" width="280" />
<br>Profile Removal Confirmation
</td>
</tr>
</table>


<table>
<tr>
<td align="center" width="35%">
<img src="https://github.com/user-attachments/assets/ef384e12-a463-4260-8fb6-7da4e23a3660" alt="Confirm Profile Removal" width="280" />
<br>Confirmation Dialog
</td>

<td align="center" width="30%">
Admin confirms profile removal
<br><br>
<strong>→</strong>
</td>

<td align="center" width="35%">
<img src="https://github.com/user-attachments/assets/3ac6c6ff-c16a-4f36-95f5-7e1e60b33642" alt="Updated User Profiles" width="280" />
<br>Updated User Profiles
<br><br>
<em>The removed profile no longer appears.</em>
</td>
</tr>
</table>


## 3. Remove an Uploaded Image

<table>
<tr>
<td align="center" width="35%">
<img src="https://github.com/user-attachments/assets/fa3f6395-7200-4921-9b57-f71e0e429c84" alt="Admin Dashboard" width="280" />
<br>Admin Dashboard
</td>
<td align="center" width="30%">
Admin selects Uploaded Images
<br><br><strong>→</strong>
</td>
<td align="center" width="35%">
<img src="https://github.com/user-attachments/assets/33d6de42-2c5c-4b5f-9845-3533806197d1" alt="Uploaded Images" width="280" />
<br>Uploaded Images
</td>
</tr>
</table>


<table>
<tr>
<td align="center" width="35%">
<img src="https://github.com/user-attachments/assets/33d6de42-2c5c-4b5f-9845-3533806197d1" alt="Uploaded Images" width="280" />
<br>Uploaded Images
</td>
<td align="center" width="30%">
Admin selects an image and taps Remove
<br><br><strong>→</strong>
</td>
<td align="center" width="35%">
<img src="https://github.com/user-attachments/assets/5222db8f-7b8d-4382-a636-2d181a8e8a32" alt="Confirm Image Removal" width="280" />
<br>Image Removal Confirmation
</td>
</tr>
</table>


<table>
<tr>
<td align="center" width="35%">
<img src="https://github.com/user-attachments/assets/5222db8f-7b8d-4382-a636-2d181a8e8a32" alt="Confirm Image Removal" width="280" />
<br>Confirmation Dialog
</td>
<td align="center" width="30%">
Admin confirms image removal
<br><br><strong>→</strong>
</td>
<td align="center" width="35%">
<img src="https://github.com/user-attachments/assets/33d6de42-2c5c-4b5f-9845-3533806197d1" alt="Updated Uploaded Images" width="280" />
<br>Updated Image Gallery
<br><em>The removed image no longer appears.</em>
</td>
</tr>
</table>

## 4. Remove a Campsite Owner Who Violates App Policy

<table>
<tr>
<td align="center" width="35%">
<img src="https://github.com/user-attachments/assets/fa3f6395-7200-4921-9b57-f71e0e429c84" alt="Admin Dashboard" width="280" />
<br>Admin Dashboard
</td>
<td align="center" width="30%">
Admin selects Owner Moderation
<br><br><strong>→</strong>
</td>
<td align="center" width="35%">
<img src="https://github.com/user-attachments/assets/dab2df72-2adc-42c2-9613-9f1cdead5b20" alt="Owner Moderation" width="280" />
<br>Owner Moderation
</td>
</tr>
</table>


<table>
<tr>
<td align="center" width="35%">
<img src="https://github.com/user-attachments/assets/dab2df72-2adc-42c2-9613-9f1cdead5b20" alt="Owner Moderation" width="280" />
<br>Owner Moderation
</td>
<td align="center" width="30%">
Admin selects a violating owner and taps Remove
<br><br><strong>→</strong>
</td>
<td align="center" width="35%">
<img src="https://github.com/user-attachments/assets/8899799f-b015-4d04-a99c-9896f462b499" alt="Confirm Owner Removal" width="280" />
<br>Owner Removal Confirmation
</td>
</tr>
</table>


<table>
<tr>
<td align="center" width="35%">
<img src="https://github.com/user-attachments/assets/8899799f-b015-4d04-a99c-9896f462b499" alt="Confirm Owner Removal" width="280" />
<br>Confirmation Dialog
</td>
<td align="center" width="30%">
Admin confirms owner removal
<br><br><strong>→</strong>
</td>
<td align="center" width="35%">
<img src="https://github.com/user-attachments/assets/dab2df72-2adc-42c2-9613-9f1cdead5b20" alt="Updated Owner Moderation" width="280" />
<br>Updated Owner List
<br><em>The removed owner no longer appears.</em>
</td>
</tr>
</table>


## 5. Review Notification Logs

<table>
<tr>
<td align="center" width="35%">
<img src="https://github.com/user-attachments/assets/fa3f6395-7200-4921-9b57-f71e0e429c84" alt="Admin Dashboard" width="280" />
<br>Admin Dashboard
</td>
<td align="center" width="30%">
Admin selects Notification Logs
<br><br><strong>→</strong>
</td>
<td align="center" width="35%">
<img src="https://github.com/user-attachments/assets/267c2c7c-c107-4bcd-bcf4-b993c77a974e" alt="Notification Logs" width="280" />
<br>Notification Logs
</td>
</tr>
</table>


<table>
<tr>
<td align="center" width="35%">
<img src="https://github.com/user-attachments/assets/267c2c7c-c107-4bcd-bcf4-b993c77a974e" alt="Notification Logs" width="280" />
<br>Notification Logs
</td>
<td align="center" width="30%">
Admin selects and reviews notification records
<br><br><strong>→</strong>
</td>
<td align="center" width="35%">
<img src="https://github.com/user-attachments/assets/267c2c7c-c107-4bcd-bcf4-b993c77a974e" alt="Notification Logs" width="280" />
<br>Reviewed Notification Records
</td>
</tr>
</table>

## 6. Review Message Logs

<table>
<tr>
<td align="center" width="35%">
<img src="https://github.com/user-attachments/assets/fa3f6395-7200-4921-9b57-f71e0e429c84" alt="Admin Dashboard" width="280" />
<br>Admin Dashboard
</td>
<td align="center" width="30%">
Admin selects Message Logs
<br><br><strong>→</strong>
</td>
<td align="center" width="35%">
<img src="https://github.com/user-attachments/assets/010e4369-2237-4145-ad45-9848ecdebc93" alt="Message Logs" width="280" />
<br>Message Logs
</td>
</tr>
</table>


<table>
<tr>
<td align="center" width="35%">
<img src="https://github.com/user-attachments/assets/010e4369-2237-4145-ad45-9848ecdebc93" alt="Message Logs" width="280" />
<br>Message Logs
</td>
<td align="center" width="30%">
Admin reviews messages between campsite owners and entrants
<br><br><strong>→</strong>
</td>
<td align="center" width="35%">
<img src="https://github.com/user-attachments/assets/010e4369-2237-4145-ad45-9848ecdebc93" alt="Reviewed Message Logs" width="280" />
<br>Reviewed Message Logs
</td>
</tr>
</table>

## 7. Act as a Campsite Owner and/or Entrant

<table>
<tr>
<td align="center" width="35%">
<img src="https://github.com/user-attachments/assets/fa3f6395-7200-4921-9b57-f71e0e429c84" alt="Admin Dashboard" width="280" />
<br>Admin Dashboard
</td>
<td align="center" width="30%">
Admin selects Profile
<br><br><strong>→</strong>
</td>
<td align="center" width="35%">
<img src="https://github.com/user-attachments/assets/817b3d1a-f4ff-46ff-895f-0d5e82dc97fb" alt="Admin Profile" width="280" />
<br>Admin Profile
</td>
</tr>
</table>


<table>
<tr>
<td align="center" width="35%">
<img src="https://github.com/user-attachments/assets/817b3d1a-f4ff-46ff-895f-0d5e82dc97fb" alt="Admin Profile" width="280" />
<br>Admin Profile
</td>
<td align="center" width="30%">
Admin chooses to act as a Campsite Owner or Entrant
<br><br><strong>→</strong>
</td>
<td align="center" width="35%">
<img src="https://github.com/user-attachments/assets/817b3d1a-f4ff-46ff-895f-0d5e82dc97fb" alt="Admin Profile and Role Switching" width="280" />
<br>Role Selection
</td>
</tr>
</table>


