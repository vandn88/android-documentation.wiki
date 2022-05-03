## Callback vs Rx vs Coroutines
### Callback
* **Adv**
> By using callbacks, you can start long-running tasks on a background thread. When the task completes, the callback is called to inform you of the result on the main thread.

* **DisAdv**
> Makes the code hard to read, debug and test
> Throw the exception and you have to handle it yourself, using try/catch blocks.

### Rx
- Rx incorporates the observer pattern into helpful constructs
- Makes asynchronous programming clean and readable (nest callbacks).
- The error handling concept of streams adds extra safety to applications.

### Coroutines
- Code written sequentially is typically easier to read
- Can use language features such as exceptions.
- Allowing execution to be suspended (paused) and resumed

## Kotlin coroutines
A recommended solution for asynchronous programming on Android. Because:
* Lightweight: can run many coroutines on a single thread due to support for suspension, which doesn't block the thread where the coroutine is running. Suspending saves memory over blocking while supporting many concurrent operations.
* Fewer memory leaks
* Built-in cancellation support
* Jetpack integration

### CoroutineScope
- You should create a `CoroutineScope` whenever you want to start and control the lifecycle of coroutines in a particular layer of your app. In some platforms like Android, there are KTX libraries that already provide a `CoroutineScope` in certain lifecycle classes such as `viewModelScope` and `lifecycleScope`.
- Since this coroutine is started with viewModelScope, it is executed in the scope of the ViewModel. If the ViewModel is destroyed because the user is navigating away from the screen, viewModelScope is automatically cancelled, and all running coroutines are canceled as well.

- The login function now executes as follows:
```kotlin
class LoginViewModel(
    private val loginRepository: LoginRepository
): ViewModel() {

    fun login(username: String, token: String) {

        // Create a new coroutine on the UI thread
        viewModelScope.launch {
            val jsonBody = "{ username: \"$username\", token: \"$token\"}"

            // Make the network call and suspend execution until it finishes
            val result = loginRepository.makeLoginRequest(jsonBody)

            // Display result of the network request to the user
            when (result) {
                is Result.Success<LoginResponse> -> // Happy path
                else -> // Show error in UI
            }
        }
    }
}
```

```kotlin
class LoginRepository(...) {
    ...
    suspend fun makeLoginRequest(
        jsonBody: String
    ): Result<LoginResponse> {

        // Move the execution of the coroutine to the I/O dispatcher
        return withContext(Dispatchers.IO) {
            // Blocking network request code
        }
    }
}
```

* The app calls the `login()` function from the `View` layer on the main thread.
* `launch` creates a new coroutine to make the network request on the main thread, and the coroutine begins execution.
* Within the coroutine, the call to `loginRepository.makeLoginRequest()` now suspends further execution of the coroutine until the `withContext` block in `makeLoginRequest()` finishes running.
* Once the `withContext` block finishes, the coroutine in `login()` resumes execution on the main thread with the result of the network request.