I believe that app development brings together design, user experience, and backend architecture, with databases being the foundation that ties everything together. The Android Jetpack framework highlights the “who, what, when, where, how, and why” of app design in a way that keeps the user at the center.

Who: Developers and designers work together to create scalable, user-focused apps. End users depend on smooth data handling for a seamless experience.

What: Jetpack gives you tools like ViewModel, LiveData, and Room, which make apps a lot easier to maintain and use with databases efficiently.

When: These concepts are most important during the early design and development phases when the database structure and user interface are being planned.

Where: Databases drive features that require persistent data, such as user profiles, settings, or messages. SQLite and cloud-based solutions makes sure that the app can handle both local and remote storage.

How: Patterns like Model-View-ViewModel combined with Room ORM helps maintain a clean separation between the UI and data, making sure that there is efficient and organized data flow.

Why: An organized database is key for keeping data secure, maintaining performance, and making sure that the app can scale as the user base grows.


Importance of Understanding Databases in App Design

Databases are the backbone of most apps. Knowing how they work help developers to manage user data securely, maintain app performance under heavy traffic, and build features like offline caching. A poorly designed database can cause slowdowns, data loss, and security risks that undermine user trust and app reliability.

How Forensics Relates to Databases

Mobile forensics relies heavily on databases because most app information, messages, logs, and user actions is stored in SQLite or similar systems. Forensic analysts use these databases to reconstruct activity, so secure and auditable database design is important for both compliance and investigations.


Wiki Instructional Guide: SQLite Integration in Android

Step 1: Understand SQLite and Its Role

SQLite is a lightweight, file-based database built into Android. It’s great for storing structured data such as user accounts, messages, and cached content locally on the device.

Step 2: Create a Database Helper Class

java
CopyEdit
public class AppDatabaseHelper extends SQLiteOpenHelper {
    private static final String DATABASE_NAME = "SafeBurst.db";
    private static final int DATABASE_VERSION = 1;

    public AppDatabaseHelper(Context context) {
        super(context, DATABASE_NAME, null, DATABASE_VERSION);
    }

    @Override
    public void onCreate(SQLiteDatabase db) {
        db.execSQL("CREATE TABLE users (id INTEGER PRIMARY KEY, name TEXT, email TEXT)");
    }

    @Override
    public void onUpgrade(SQLiteDatabase db, int oldVersion, int newVersion) {
        db.execSQL("DROP TABLE IF EXISTS users");
        onCreate(db);
    }
}

Step 3: Insert Data

java
CopyEdit
SQLiteDatabase db = dbHelper.getWritableDatabase();
ContentValues values = new ContentValues();
values.put("name", "Lamar Shaw");
values.put("email", "lamar@example.com");
db.insert("users", null, values);

Step 4: Query Data

java
CopyEdit
Cursor cursor = db.query("users", null, null, null, null, null, null);
while (cursor.moveToNext()) {
    String name = cursor.getString(cursor.getColumnIndexOrThrow("name"));
}
cursor.close();

Step 5: Wireframes & Database Planning

Before coding, I think that wireframes help map the UI to database actions:

Login Screen: Inputs connect to the user table for authentication.

Profile Screen: Displays information retrieved from the database.

Settings Screen: Updates the values and writes changes back to local tables.

Wireframes make it easier to visualize how the interface interacts with the database behind the scenes.

Step 6: Using Google Cloud Platform Credits

Use Google Cloud Firestore to sync data across devices.
Combine SQLite for offline caching with Firestore for cloud backup.
Google Cloud Platform credits help test database scalability and replication without additional cost.

References

Android Developers. (2025). Guide to app architecture. https://developer.android.com/jetpack/docs/guide

Simform. (2023). Choosing the right database for mobile app development. https://www.simform.com/mobile-app-developers-database-selection/

Raza, M., & Haider, M. (2013). Data management techniques in mobile applications. Journal of Network and Computer Applications, 36(3), 1031–1044. https://doi.org/10.1016/j.jnca.2013.02.003

Android Developers. (2025). Save data using SQLite. https://developer.android.com/training/data-storage/sqlite

