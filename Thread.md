### Main Thread (UI thread)
- The main thread is a single thread that handles all updates to the UI. It's also the thread that calls all click handlers and other UI callbacks. As such, it has to run smoothly to guarantee a great user experience.
- For your app to display to the user without any visible pauses, the main thread has to update the screen roughly every 16ms, which is about 60 frames per second. Many common tasks take longer than this, such as parsing large JSON datasets, writing data to a database, or fetching data from the network. Therefore, calling code like this from the main thread can cause the app to pause, stutter, or even freeze. And if you block the main thread for too long, the app may even crash and present an Application Not Responding dialog.
- Every application can only have one main thread in order to avoid a classical problem called **deadlock**

### Background threads
The other threads, which are not responsible for rendering the UI, are called **worker threads** or **background threads**

### Multiple threads
The ability to allow the execution of multiple threads of control is called multithreading,