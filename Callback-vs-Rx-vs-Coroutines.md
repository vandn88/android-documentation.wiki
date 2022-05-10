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

Nôm na Rx dc dùng thay thế cho Thread và AsyncTask trong Android. Dùng trong việc xử lý đa luồng
Rx theo pattern Observer. Gồm 2 tp chính là Observable và Subscriber.
- Observable phát ra item.
- Subsriber sẽ sử dụng những item đó.
- Một Observable có thể tạo ra 0 hoặc nhiều item
- Với mỗi Subscriber mà nó có, Observable sẽ gọi đến onNext() tương ứng với số item mà nó có, sau đó sẽ gọi đến onCompleted() hoặc onError() dựa vào kết quả của việc kết thúc
1 số hàm căn bản
- `Observable.from()`, `just`. ==> `from` phát ra từng item trong list, list 3 item thì sẽ gọi đến onNext 3 lần. `just` thì truyền gì ra đó.
- `defer`: ==> Trong trường hợp, chúng ta sẽ muốn data của mình là mới nhất ở thời điểm request, lưu giá trị của item khi đc subscribe chứ ko phải khi khởi tạo
- `interval()` sẽ phát ra 1 item thuộc kiểu Long sau mỗi khoảng delay.

Tuy nhiên, Kotlin đã cung cấp một sự lựa chọn riêng đó là Coroutines, đơn giản hơn Rx. 1 function chỉ với từ khoá suspend là sẽ dc đánh dấu là phương thức chạy đồng bộ. ko gây block main thread.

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

### Dispatchers
- **Dispatchers.Main** - to run a coroutine on the main Android thread. This should be used only for interacting with the UI and performing quick work. Examples include calling `suspend` functions, running Android UI framework operations, and updating `LiveData` objects
- **Dispatchers.IO** - to perform disk or network I/O outside of the main thread. Examples include using the Room component, reading from or writing to files, and running any network operations.
- **Dispatchers.Default** - This dispatcher is optimized to perform CPU-intensive work outside of the main thread. Example use cases include sorting a list and parsing JSON.

### Start a coroutine
You can start coroutines in one of two ways:
- `launch` starts a new coroutine and doesn't return the result to the caller. Any work that is considered "fire and forget" can be started using launch.
- `async` starts a new coroutine and allows you to return a result with a suspend function called await.

### Job
A Job is a handle to a coroutine. Each coroutine that you create with launch or async returns a Job instance that uniquely identifies the coroutine and manages its lifecycle
```kotlin
 val job = scope.launch {
            // New coroutine
        }
```
### Best practise
- A good practice is to use `withContext()` to make sure every function is `main-safe`, which means that you can call the function from the main thread. This way, the caller never needs to think about which thread should be used to execute the function.
https://developer.android.com/kotlin/coroutines/coroutines-best-practices

### Important
-  Using suspend doesn't tell Kotlin to run a function on a background thread. It's normal for suspend functions to operate on the main thread. It's also common to launch coroutines on the main thread. You should always use withContext() inside a suspend function when you need main-safety, such as when reading from or writing to disk, performing network operations, or running CPU-intensive operations.
- Using a dispatcher that uses a thread pool like `Dispatchers.IO` or `Dispatchers.Default` does not guarantee that the block executes on the same thread from top to bottom. In some situations, Kotlin coroutines might move execution to another thread after a `suspend-and-resume`. This means thread-local variables might not point to the same value for the entire `withContext()` block.
