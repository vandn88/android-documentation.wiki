- The ViewModel class is designed to store and manage UI-related data in a lifecycle conscious way. The ViewModel class allows data to survive configuration changes such as screen rotations.
- ViewModel objects are automatically retained during configuration changes so that data they hold is immediately available to the next activity or fragment instance
```kotlin
class MyActivity : AppCompatActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        // Create a ViewModel the first time the system calls an activity's onCreate() method.
        // Re-created activities receive the same MyViewModel instance created by the first activity.

        // Use the 'by viewModels()' Kotlin property delegate
        // from the activity-ktx artifact
        val model: MyViewModel by viewModels()
        model.getUsers().observe(this, Observer<List<User>>{ users ->
            // update UI
        })
    }
}
```
- If the activity is re-created, it receives the same MyViewModel instance that was created by the first activity. When the owner activity is finished, the framework calls the ViewModel objects's onCleared() method so that it can clean up resources.

### The lifecycle of a ViewModel
ViewModel objects are scoped to the Lifecycle passed to the ViewModelProvider when getting the ViewModel. The ViewModel remains in memory until the Lifecycle it's scoped to goes away permanently: in the case of an activity, when it finishes, while in the case of a fragment, when it's detached.

![image](https://user-images.githubusercontent.com/12396146/169743451-0d7eb3b7-f359-45c5-9a7e-42201429053d.png)

### SavedStateHandle
- Instead of saving state to a Bundle in the Activity, you now have a [SavedStateHandle](https://developer.android.com/reference/androidx/lifecycle/SavedStateHandle.html) in the ViewModel. Now the ViewModel can really handle all of its own data. It no longer needs to send and receive state to and from the Activity.
- The [SavedStateHandle](https://developer.android.com/reference/androidx/lifecycle/SavedStateHandle.html) is very similar to the bundle — it’s a key-value map that survives memory-constraint-related process death. For the same reasons given above, you should only store a small amount of data in the SavedStateHandle. Basically, the SavedStateHandle replaces the Bundle.
- The SavedStateHandle has the additional ability to return [LiveData](https://developer.android.com/reference/androidx/lifecycle/SavedStateHandle.html#getLiveData(java.lang.String)).

### Best practise
- If the ViewModel needs the **Application context**, for example to find a system service, it can extend the **AndroidViewModel** class and have a constructor that receives the Application in the constructor, since Application class extends Context.
- These fragments **can share a ViewModel** using their activity scope to handle this communication.

### Caution:
- A ViewModel must never reference a view, Lifecycle, or any class that may hold a reference to the activity context.

https://developer.android.com/topic/libraries/architecture/viewmodel
