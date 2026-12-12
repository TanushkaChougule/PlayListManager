
package music;

import java.util.ArrayList;
import java.util.Scanner;

// 1. ABSTRACTION
abstract class MediaItem {

    // 2. ENCAPSULATION
    private int id;
    private String title;
    private double duration;
    private boolean isFavorite;

    // Parameterized Constructor
    public MediaItem(int id, String title, double duration) {
        this.id = id;
        this.title = title;
        this.duration = duration;
        this.isFavorite = false;
    }

    // Getter Methods
    public int getId() {
        return id;
    }

    public String getTitle() {
        return title;
    }

    public double getDuration() {
        return duration;
    }

    public boolean isFavorite() {
        return isFavorite;
    }

    // Toggle Favorite Status
    public void toggleFavorite() {
        isFavorite = !isFavorite;

        if (isFavorite) {
            System.out.println("'" + title + "' added to Favorites!");
        } else {
            System.out.println("'" + title + "' removed from Favorites!");
        }
    }

    // Abstract Methods
    public abstract void play();

    public abstract void displayDetails();
}

// 3. INHERITANCE
class Song extends MediaItem {

    private String artist;
    private String genre;

    public Song(int id, String title, String artist,
                String genre, double duration) {

        super(id, title, duration);

        this.artist = artist;
        this.genre = genre;
    }

    // 4. POLYMORPHISM - Method Overriding
    @Override
    public void play() {
        System.out.println(
            "Now Playing Song: " + getTitle()
            + " by " + artist
            + " (" + getDuration() + " mins)"
        );
    }

    @Override
    public void displayDetails() {

        System.out.println("[SONG] ID: " + getId());
        System.out.println("Title: " + getTitle());
        System.out.println("Artist: " + artist);
        System.out.println("Genre: " + genre);
        System.out.println("Duration: " + getDuration() + " mins");
        System.out.println("Favorite: " +
                (isFavorite() ? "Yes" : "No"));

        System.out.println("--------------------------------");
    }
}

// 3. INHERITANCE
class Podcast extends MediaItem {

    private String hostName;
    private int episodeNumber;

    public Podcast(int id, String title, String hostName,
                   int episodeNumber, double duration) {

        super(id, title, duration);

        this.hostName = hostName;
        this.episodeNumber = episodeNumber;
    }

    // 4. POLYMORPHISM - Method Overriding
    @Override
    public void play() {

        System.out.println(
            "Now Playing Podcast Ep #" + episodeNumber
            + ": " + getTitle()
            + " hosted by " + hostName
            + " (" + getDuration() + " mins)"
        );
    }

    @Override
    public void displayDetails() {

        System.out.println("[PODCAST] ID: " + getId());
        System.out.println("Title: " + getTitle());
        System.out.println("Host: " + hostName);
        System.out.println("Episode: #" + episodeNumber);
        System.out.println("Duration: " + getDuration() + " mins");
        System.out.println("Favorite: " +
                (isFavorite() ? "Yes" : "No"));

        System.out.println("--------------------------------");
    }
}

// MAIN CONTROLLER CLASS
public class PlaylistManager {

    static Scanner sc = new Scanner(System.in);

    // 5. COLLECTIONS
    static ArrayList<MediaItem> playlist = new ArrayList<>();

    // Read Integer with Input Validation
    static int readInt(String message) {

        while (true) {
            System.out.print(message);

            try {
                return Integer.parseInt(sc.nextLine().trim());
            } catch (NumberFormatException e) {
                System.out.println("Please enter a valid integer!");
            }
        }
    }

    // Read Double with Input Validation
    static double readDouble(String message) {

        while (true) {
            System.out.print(message);

            try {
                double value = Double.parseDouble(sc.nextLine().trim());

                if (Double.isFinite(value)) {
                    return value;
                }

                System.out.println("Please enter a valid number!");

            } catch (NumberFormatException e) {
                System.out.println("Please enter a valid number!");
            }
        }
    }

    // Read Non-Empty String
    static String readString(String message) {

        while (true) {
            System.out.print(message);

            String value = sc.nextLine().trim();

            if (!value.isEmpty()) {
                return value;
            }

            System.out.println("Input cannot be empty!");
        }
    }

    // Search Media by ID
    static MediaItem findMediaById(int id) {

        for (MediaItem item : playlist) {

            if (item.getId() == id) {
                return item;
            }
        }

        return null;
    }

    // Validate ID
    static int readUniqueId(String message) {

        while (true) {

            int id = readInt(message);

            if (id <= 0) {
                System.out.println("ID must be positive!");
            } else if (findMediaById(id) != null) {
                System.out.println("Error: Media ID already exists!");
            } else {
                return id;
            }
        }
    }

    // Validate Duration
    static double readDuration() {

        while (true) {

            double duration = readDouble("Enter Duration (in mins): ");

            if (duration > 0) {
                return duration;
            }

            System.out.println("Duration must be greater than zero!");
        }
    }

    // 1. ADD SONG
    static void addSong() {

        int id = readUniqueId("Enter Song ID: ");

        String title = readString("Enter Song Title: ");
        String artist = readString("Enter Artist Name: ");
        String genre = readString("Enter Genre: ");

        double duration = readDuration();

        playlist.add(new Song(id, title, artist, genre, duration));

        System.out.println("Song Added Successfully!");
    }

    // 2. ADD PODCAST
    static void addPodcast() {

        int id = readUniqueId("Enter Podcast ID: ");

        String title = readString("Enter Podcast Title: ");
        String host = readString("Enter Host Name: ");

        int ep;

        do {
            ep = readInt("Enter Episode Number: ");

            if (ep <= 0) {
                System.out.println("Episode number must be positive!");
            }

        } while (ep <= 0);

        double duration = readDuration();

        playlist.add(new Podcast(id, title, host, ep, duration));

        System.out.println("Podcast Added Successfully!");
    }

    // 3. DISPLAY ALL MEDIA
    static void displayAllMedia() {

        if (playlist.isEmpty()) {
            System.out.println("Playlist is empty!");
            return;
        }

        System.out.println("\n--- YOUR MEDIA LIBRARY ---");

        // Runtime Polymorphism
        for (MediaItem item : playlist) {
            item.displayDetails();
        }
    }

    // 4. PLAY MEDIA BY ID
    static void playMedia() {

        int id = readInt("Enter Media ID to Play: ");

        MediaItem item = findMediaById(id);

        if (item != null) {
            item.play();
        } else {
            System.out.println("Media Not Found!");
        }
    }

    // 5. TOGGLE FAVORITE STATUS
    static void toggleFavoriteMedia() {

        int id = readInt("Enter Media ID to Toggle Favorite: ");

        MediaItem item = findMediaById(id);

        if (item != null) {
            item.toggleFavorite();
        } else {
            System.out.println("Media Not Found!");
        }
    }

    // 6. DISPLAY FAVORITES
    static void displayFavorites() {

        boolean found = false;

        System.out.println("\n--- FAVORITE MEDIA ---");

        for (MediaItem item : playlist) {

            if (item.isFavorite()) {
                item.displayDetails();
                found = true;
            }
        }

        if (!found) {
            System.out.println("No favorite media found!");
        }
    }

    // 7. REMOVE MEDIA BY ID
    static void removeMedia() {

        int id = readInt("Enter Media ID to Remove: ");

        MediaItem item = findMediaById(id);

        if (item != null) {

            playlist.remove(item);

            System.out.println(
                "Removed '" + item.getTitle()
                + "' from playlist!"
            );

        } else {
            System.out.println("Media Not Found!");
        }
    }

    // MAIN METHOD
    public static void main(String[] args) {

        int choice;

        do {

            System.out.println("\n===== MUSIC PLAYLIST & MEDIA MANAGER =====");
            System.out.println("1. Add Song");
            System.out.println("2. Add Podcast");
            System.out.println("3. Display All Media");
            System.out.println("4. Play Media by ID");
            System.out.println("5. Toggle Favorite Status");
            System.out.println("6. View Favorites Only");
            System.out.println("7. Remove Media by ID");
            System.out.println("8. Exit");

            choice = readInt("Enter Your Choice: ");

            switch (choice) {

                case 1:
                    addSong();
                    break;

                case 2:
                    addPodcast();
                    break;

                case 3:
                    displayAllMedia();
                    break;

                case 4:
                    playMedia();
                    break;

                case 5:
                    toggleFavoriteMedia();
                    break;

                case 6:
                    displayFavorites();
                    break;

                case 7:
                    removeMedia();
                    break;

                case 8:
                    System.out.println(
                        "Exiting Playlist Manager. Enjoy your music!"
                    );
                    break;

                default:
                    System.out.println("Invalid Choice! Please try again.");
            }

        } while (choice != 8);

        sc.close();
    }     
}
