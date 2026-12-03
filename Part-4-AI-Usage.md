### Bosco Chan

| Use | Prompt | Result |
| --- | --- | --- |
| assistance in uml diagrams| can you double check this uml diagram | pointed out issues and anything missing from my  diagrams |
| file organization | how should the file screens be split up | gave me a basic summary of the file organization breakdown |
| viewing booking dates | can you provide a summarized outline on how to complete this | provided steps on how to complete function |
| uploading pictures | can you explain how to upload and delete pictures in kotlin | provided an general example of how to do this in code |
| messaging system | can you provide a step by step process breaking down how to create messaging system | broke it down into smaller steps in general code |
| updating firestore fields | how to update and change firestore fields | provided general code and functions for changing data
| adding new owners to lottery | can you explain the steps to complete this user story based | helped write code
| waitlist capacity | how to set a waitlist capacity | helped write code |
| inviting other owners | how to set up multiple owners system with invites | helped write code |


### Benjamin He
| Use | Prompt | Result |
| --- | --- | --- |
| Helped me lay out storyboards | Helped me see if these storyboards have the correct flow | pointed out areas that were missing/incorrect |
| Helped me clarify what the issue wanted to do | Would user cancelations and manager cancelations for reservations fall into the same category in Firebase? | It depends on what the program wants but it is easier to just have them the same |
| Told me what the previous code from my peer did | [pasted the function], does this header (Entrants) show the waitlist for the lottery | Yes this header is for the waitlist of the lottery |
| Help me debug messaging entrants and manager | Why does this code not work properly | Pointed out area that I should look at and provided some solutions | 
| Helped me with file organization | How should I split up the active, past, and cancelled screens | Use a different screen for each one to ensure that the codebase is clear | 


### Jonathan Kim
| Use | Prompt | Result |
| --- | --- | --- |
| Help in deciding how to implement campsite rules and policies | Would it be better to allow campsite owners to type rules and keep them in a list of strings or restrict rules and only allow certain rules and policies to be entered | suggested me to keep them in a list of strings and allow campsite owners to freely enter their own rules |
| Finalizing CRC cards | Do these CRC cards make sense | Suggested changes to make CRC cards more accurate |
| Changing method of picking dates | Can you display a calendar where a user can pick dates. Unavailable dates should be greyed out | Provided general code of using a calendar to pick dates instead of typing them out |
| help with solving a merge conflict | [pasted conflicts] Is there a way to preserve the functionality of both files while merging | Gave suggestions of what to give up and what to keep |
| Help understanding a user story | [pasted story] For this user story, should it be that each campsite should have one reservation per day or the entire lottery has one reservation per day | Suggested that the user story expects that each campsite should have 1 reservation per day |

### Lasitha Jayasumana
| Use | Prompt | Result |
| --- | --- | --- |
| Help generating a bitmap from an array of bytes | How to create a bitmap from an array of bytes for a QR code? | Referred me to using the bitmap class from android, along with generating the bitmap with an array of ints which represented colour values. |
| Help display a bitmap on composable | How to display a bitmap on Composable? | Showed me how to use image to display a bitmap, along with changing the filter quality to ensure the code stays readable |
| Help implement a QR Scanner | Android QR scanner API | Referred me to use the QR Scanner from Google play services, which was the simplest way to implement a scanner. |
| Help with a bug fix in QR Code generation | Why is this QR Code off by one letter? | Referred based off my comment in the code that I intended to skip polynomial division when the leading byte in the buffer was 0, but forgot to implement it, which in rare cases caused an error in ECC generation. |
| Help with dealing with race conditions in Composable? | How to ensure code is executed in order? | Showed me how to use a launchedEffect to ensure code is executed before further execution within a composable function. |

### Jason Xec
 
| Use | Prompt | Result |
| --- | --- | --- |
| Fixing the NaN rating bug (PR #157) | "Why does a campsite's rating show NaN when it has no reviews?" | Explained that dividing a score total of 0 by a count of 0 produces NaN. Suggested guarding the zero-count case, moving the rating text into a small formatting helper, and running the rating update in a `LaunchedEffect` so it doesn't repeat on every recomposition. |
| Small UI bug fix for the owner filter (PR #100) | "The owner filter shows a blank list when the owner has no campsites. How should I handle the empty state?" | Suggested checking for an empty filtered list and showing a "no campsites owned" message instead of an empty screen. |
| Displaying campsite images (PR #132) | "How do I display an image on the campsite details screen in Jetpack Compose?" | Provided general Compose code for loading and showing an image on the details screen. |
| Uploading campsite photos to Firebase Storage (PR #132) | "How can I let owners upload multiple photos for a campsite and store them in Firebase Storage?" | Outlined storing a list of image URLs on each campsite, using a multi-photo picker, uploading photos on add/edit, deleting removed photos, and cleaning up a campsite's photo folder when it is deleted. |
| Writing unit and UI tests (PR #102) | "Can you help me write unit tests for my model and validation classes, and UI tests for the owner screens?" | Helped write model/validation unit tests and Compose UI tests, and explained how to structure test cases around expected behaviour. |
| Unit tests for the rating fix (PR #157) | "What test cases should I write to make sure the rating never shows NaN?" | Suggested edge cases such as zero reviews, a single review and non-whole averages, which became `RatingFormatTests`. |
