
**1. Duplicate Song Entries Allowed**

* **Current Issue:** The application lets users add the exact same song (identical title and artist) multiple times. This can lead to unnecessary repetition in the library.
* **Suggested Improvement:** Add a check before inserting a new song to see if an entry with the same title and artist already exists. If found, display a message instead of adding it again.
* **Reasoning:** Preventing duplicates keeps the music collection tidy, avoids redundancy, and makes browsing smoother for the user.



**2. No Data Retention Between Sessions**

* **Current Issue:** The song list exists only while the program is running. Once the application is closed, all data is lost.
* **Suggested Improvement:** Implement file storage (such as `.txt` or `.csv`) or use serialisation so that the song list is saved and reloaded when the app starts.
* **Reasoning:** Persistent storage ensures that users can return to their library exactly as they left it, which is essential for a functional and reliable music application.



**3. Limited Search Capabilities**

* **Current Issue:** Users can only remove a song by entering its exact title. There’s no way to search by artist, partial song title, or view specific song information.
* **Suggested Improvement:** Introduce a flexible search system that allows:

  * Searching by song title (including partial matches)
  * Searching by artist name
  * Viewing complete song details from the search results
* **Reasoning:** Enhanced search makes it much easier for users to locate and explore songs, aligning the app more closely with the convenience of modern music services.



**4. Play Count Cannot Be Changed**

* **Current Issue:** After a song is added, its play count remains static, with no way to simulate listening to the song.
* **Suggested Improvement:** Add a “Play Song” option that increases the selected track’s play count by one each time it’s used.
* **Reasoning:** In a real-world streaming platform, tracking the number of plays is important. Allowing users to update this value makes the program more interactive and realistic.



**5. No Sorting or Ranking Options**

* **Current Issue:** Songs are displayed in the sequence they were added, without the ability to reorder them.
* **Suggested Improvement:** Introduce sorting features such as:

  * Sort by play count (highest first)
  * Sort alphabetically by artist name
  * Sort alphabetically by song title


