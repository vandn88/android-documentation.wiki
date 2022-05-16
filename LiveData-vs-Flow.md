LiveData is a simple observable data holder that is aware of the lifecycle of the observers. It was designed to avoid memory leaks and null pointer exceptions between an activity or fragment and a ViewModel. The view subscribes to changes in LiveData and reacts to them
![image](https://user-images.githubusercontent.com/12396146/168440763-9fece110-8b13-4271-8de6-a45ce87fe8c9.png)

Benefits include:
- Lifecycle awareness: only sending updates to UI components that are on screen and automatically removing listeners when a UI component is destroyed.
- Reactive UIs with ViewModel and Data Binding. (get the latest data and sync with UI elements)

<img width="908" alt="image" src="https://user-images.githubusercontent.com/12396146/167304866-e5139123-b558-442c-940b-bab1ec72d585.png">

### SingleLiveEvent
It is a `LiveData` that will only send an update once

### MutableLiveData
So when you **don't want your data to be modified** use **LiveData** If you **want to modify** your data later use **MutableLiveData**

###  Flow is clearly a winner and should be considered for lower layers without any doubt to make you layers reactive.