Update Feature: Edit Functionality
Description

A new Edit feature has been added.
When a ListTile is tapped (onTap), the app opens a form already filled with the existing data. After the user edits the fields, the updated data is saved to Firebase Firestore using the .update() command.

1. Triggering the Edit Form

Explanation:
The onTap property acts as the touch trigger.
When the widget is tapped, it calls the _showForm() function while passing the old data (document).
This allows the form to automatically fill in the existing title and content, making it easy for users to update the note instead of typing everything again.

2. Updating Data in Firebase


Explanation:
This code updates a specific document in Firebase Firestore.
Using the provided document ID (doc.id), Firestore searches for the correct note and replaces the old values of title and content with the new ones.

Additionally, the update stores an accurate timestamp using:

FieldValue.serverTimestamp()


This ensures the update time is generated directly from the Firebase server, not from the user's device.

3. Full Source Code

Testing

The goal was to verify that data synchronizes automatically between both devices.

And the test was successful—edits made on one device appeared in real-time on the other device.

Results
Initial View

(Screenshot: note)
![alt text](img/image.png)

![alt text](<img/WhatsApp Image 2025-11-28 at 09.48.25.jpeg>)

Explanation of Differences:
Before editing, the document in Firebase had no numbering or sequence indicator.
After applying the update, a clear sequence value (number) appears, showing that the document was successfully modified and its fields were updated correctly.