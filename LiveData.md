Makes it easy to keep what's showing on screen in sync with the data. Benefits include:
- Lifecycle awareness: LiveData works well with the android lifecycle by only sending updates to UI components that are on screen and automatically removing listeners when a UI component is destroyed.
- Reactive UIs with ViewModel and Data Binding

LiveData is a simple observable data holder that is aware of the lifecycle of the observers. It was designed to avoid memory leaks and null pointer exceptions between an activity or fragment and a ViewModel. 

<img width="908" alt="image" src="https://user-images.githubusercontent.com/12396146/167304866-e5139123-b558-442c-940b-bab1ec72d585.png">
