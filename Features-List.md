# Project: Tunes and More

## Description
**Tunes and More** is a music player app designed as a tool for the development of Spotify extensions. Because Spotify has rate limits, it isn't always ideal to use the Spotify API for testing and development. Tunes and More is a custom music app that simulates key functionality of Spotify to allow for more rapid testing and development of Spotify extensions without hitting any rate limits.

One extension that Tunes and More will be used to develop is **SoundShift**. The core functionality of SoundShift is to implement a listening policy to ensure that the same song isn't heard too frequently. On major music platforms, the user can select an option to find similar music, such as creating a radio station. If the user keeps searching for similar music, especially from within a search for similar music, the same songs often end up playing over and over. SoundShift is intended to prevent this by notifying the user, so that they can search for new music.

---

## Core Features

### 1. Adding New Songs
**Description:** The app will allow users to upload songs.

- **Create:** Users can upload new songs.
- **Read:** Users can play uploaded songs.
- **Update:** Users can modify song details for their uploaded songs.
- **Delete:** Users can delete any music that they added.

---

### 2. Track and History Logging
**Description:** The app will track each song that the user listens to, including the name, playcount, and timestamp.

- **Create:** A new record will be created for each song that the user listens to.
- **Read:** Users can view their past history.
- **Update:** The playcount for each song will be updated. The user can also reset this to 0.
- **Delete:** User past history can be deleted or individual songs removed.

---

### 3. Creating Playlists
**Description:** The app will allow users to create new playlists.

- **Create:** Users can create new playlists.
- **Read:** Users can browse their playlists or those of other users.
- **Update:** Playlist details can be modified, such as removing or adding songs.
- **Delete:** Users can delete any playlist that they created.

---

### 4. Adding Favorites
**Description:** The app will allow users to favorite songs.

- **Create:** Users can favorite songs.
- **Read:** Users can view favorited songs.
- **Delete:** Users can remove favorited songs.

---

## SoundShift Extension Features

### 5. Playlist Listening Metrics
**Description:** Analyze the contents of any playlist to notify the user of certain listening metrics.

- **Create:** Generate a new analysis for a particular playlist.
- **Read:** View any previously generated playlist analysis.
- **Update:** Update any past playlist analysis with recent listening.
- **Delete:** Delete any previous playlist analysis if no longer relevant or needed.

---

### 6. Duplicate Song Notification
**Description:** Notify the user when they have already listened to the same song a certain number of times. There will be a visual notification to the user, such as flashing the web icon, badging, or toasting.

- **Create:** Create notifications or alerts for users when they listen to a repeated song.
- **Read:** View any notifications or alerts that the user has enabled.
- **Update:** Change the notification settings based on user preferences.
- **Delete:** Allow users to drop any notification policy.

---

### 7. Automatic Song Skipping Policy
**Description:** Develop a policy to automatically skip any song that meets certain listening conditions.

- **Create:** Create a new policy for automatically skipping previously played songs.
- **Read:** View any previously created policy.
- **Update:** Update the preferences for automatic song skipping, such as changing the playcount or time frame.
- **Delete:** Remove or disable any playback skipping policy.
