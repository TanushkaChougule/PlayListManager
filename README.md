# 🎵 Music Playlist & Media Manager

A Java-based console application designed to manage songs and podcasts in a single media library. This project demonstrates the core concepts of Object-Oriented Programming (OOP) and Java Collections.

## 📌 Project Overview

The Music Playlist & Media Manager allows users to add songs and podcasts, view their media library, play media by ID, manage favorite items, and remove media from the playlist.

It uses an abstract parent class and inheritance to manage different types of media through a common structure.

## 🛠️ Technologies Used

- **Programming Language:** Java
- **IDE:** Eclipse
- **Collections:** ArrayList
- **Input Handling:** Scanner Class

## ✨ Features

1. **Add Song:** Add songs with ID, title, artist, genre, and duration.
2. **Add Podcast:** Add podcasts with ID, title, host name, episode number, and duration.
3. **Display All Media:** View all songs and podcasts in the library.
4. **Play Media:** Select and play media using its unique ID.
5. **Manage Favorites:** Add or remove songs and podcasts from favorites.
6. **View Favorites:** Display only the favorite media items.
7. **Remove Media:** Remove a song or podcast using its ID.
8. **Input Validation:** Prevent duplicate IDs, invalid durations, and incorrect numeric inputs.

## 🧠 OOP Concepts Implemented

| Concept | Implementation |
|---|---|
| Abstraction | Abstract `MediaItem` class |
| Encapsulation | Private variables and getter methods |
| Inheritance | `Song` and `Podcast` extend `MediaItem` |
| Polymorphism | Method overriding using `play()` and `displayDetails()` |
| Collections | `ArrayList<MediaItem>` stores different media objects |
| Constructors | Parameterized constructors initialize objects |

## 📂 Project Structure

```text
Music-Playlist-Manager/
│
├── README.md
│
└── src/
    └── music/
        └── PlaylistManager.java
```

## ▶️ How to Run the Project

1. Clone or download this repository.
2. Open the project in Eclipse IDE or another Java IDE.
3. Ensure the Java file is inside the `music` package.
4. Open `PlaylistManager.java`.
5. Run the file as a Java Application.
6. Select the desired option from the console menu.

### Run Using Terminal

Compile the Java file:

```bash
javac -d out src/music/PlaylistManager.java
```

Execute the program:

```bash
java -cp out music.PlaylistManager
```

## 💻 Sample Output

```text
===== MUSIC PLAYLIST & MEDIA MANAGER =====
1. Add Song
2. Add Podcast
3. Display All Media
4. Play Media by ID
5. Toggle Favorite Status
6. View Favorites Only
7. Remove Media by ID
8. Exit

Enter Your Choice: 1

Enter Song ID: 101
Enter Song Title: Perfect
Enter Artist Name: Ed Sheeran
Enter Genre: Pop
Enter Duration (in mins): 4.5

Song Added Successfully!
```

*Note: This is an illustrative sample of the console output.*

## 🎯 Learning Outcomes

- Understanding and implementing the four pillars of OOP.
- Working with abstract classes and inheritance.
- Understanding runtime polymorphism and method overriding.
- Using Java Collections to manage multiple objects.
- Implementing menu-driven applications.
- Handling user input and validating data.

## 👩‍💻 Author

**Tanushka Chougule**

---

⭐ If you find this project useful, feel free to explore the source code!
