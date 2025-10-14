# NewsFeed - A Simple Android News Application

NewsFeed is a straightforward Android application built with Kotlin that showcases the latest top headlines in the technology category. It fetches data from the [NewsAPI](https://newsapi.org/) and presents it in a clean, scrollable list. When a user taps on a news item, the full article is opened in a Chrome Custom Tab for a seamless reading experience.

This project demonstrates the use of modern Android development components and best practices, including RecyclerView for efficient list display, Volley for networking, Glide for image loading, and the implementation of the Singleton design pattern for efficient network request handling.

## Screenshots

Here's a look at the application in action. The main screen displays the news articles, and clicking on any article opens the full story.

| Main Screen | Article View |
| :---: | :---: |
| <img src="./ss1.jpg" alt="Main Screen" width="200"/> | <img src="./ss2.jpg" alt="Article View" width="200"/> |

## Features

*   **Top Headlines**: Fetches and displays the latest technology news.
*   **Clean UI**: Simple and intuitive user interface using `RecyclerView`.
*   **Image Loading**: Asynchronously loads and caches article images using Glide.
*   **In-App Browsing**: Uses Chrome Custom Tabs to display the full article without leaving the app.
*   **Efficient Networking**: Employs the Singleton pattern with Volley to manage network requests effectively.

## Understanding the Singleton Pattern

A Singleton is a creational design pattern that ensures a class has only one instance and provides a single, global point of access to it. This is particularly useful for managing shared resources like database connections, thread pools, or, in this case, a network request queue.

In this project, the `Singleton.kt` class is responsible for managing a single instance of the Volley `RequestQueue` for the entire application.

### Why use a Singleton here?

1.  **Efficiency**: Creating a new `RequestQueue` for every network request is resource-intensive. A single queue manages all network operations in a coordinated and efficient manner.
2.  **Resource Management**: It prevents potential memory leaks and ensures that network resources are handled correctly throughout the application's lifecycle.
3.  **Global Access**: It provides a simple, application-wide method (`getInstance(context)`) to access the request queue, making it easy to add new network requests_ from anywhere in the app.

Here is the implementation from `Singleton.kt`:
```kotlin
class Singleton constructor(context: Context){
    companion object{
        @Volatile
        private var INSTANCE: Singleton? = null
        fun getInstance(context: Context) =
            INSTANCE ?: synchronized(this){
                INSTANCE ?: Singleton(context).also {
                    INSTANCE = it
                }
            }
    }
    private val requestQueue: RequestQueue by lazy {
        Volley.newRequestQueue(context.applicationContext)
    }
    fun <T> addToRequestQueue(req: Request<T>){
        requestQueue.add(req)
    }
}
```
The `@Volatile` annotation ensures that the `INSTANCE` variable is always read from main memory, making it thread-safe. The `synchronized` block ensures that only one thread can initialize the instance, preventing race conditions.

## How To Use

To build and run this project yourself, follow these steps:

1.  **Clone the repository:**
    ```sh
    git clone https://github.com/Gaurav31U/News-Feed-Android-App.git
    ```
2.  **Open in Android Studio:**
    Open the cloned directory in Android Studio.
3.  **Get a NewsAPI Key:**
    The application requires an API key from [newsapi.org](https://newsapi.org/). Once you have your key, open the `MainActivity.kt` file and replace the placeholder with your key:
    ```kotlin
    val apiKey = "YOUR_API_KEY_HERE" // Replace with your actual key
    ```
4.  **Build and Run:**
    Sync the project with Gradle files and run it on an Android emulator or a physical device.

## Download the APK

You can download and install the latest version of the app directly on your Android device from the releases section of this repository.

*   [**Download NewsFeed v1.0.apk**](https://github.com/Gaurav31U/News-Feed-Android-App/releases/tag/1.0.0)
    *(Note: You will need to create a "release" on GitHub to make this link work.)*

## Built With

*   **Kotlin**: The primary programming language for the application.
*   **Android SDK**: The foundational toolkit for building Android apps.
*   **RecyclerView**: For displaying the list of news articles efficiently.
*   **Volley**: For making robust and efficient network requests.
*   **Glide**: For loading and caching images from URLs.
*   **Chrome Custom Tabs**: For a better in-app browsing experience.


