Jetpack Compose is Android’s modern toolkit for building native UI. It simplifies and accelerates UI development on Android. Quickly bring your app to life with less code, powerful tools, and intuitive Kotlin APIs

### Traditionally UI Declaration
Need to sync between UIView(Activity/Fragment) and UI State changed (View Model)

<img width="754" alt="image" src="https://user-images.githubusercontent.com/12396146/168019515-4eca07d6-ba81-431d-93ad-cbb52ba7378f.png">

### Compose Declaration

<img width="880" alt="image" src="https://user-images.githubusercontent.com/12396146/168020924-06b67682-b9d6-41ae-9550-81ad541b38bc.png">

### Recomposition
- In an imperative UI model, to change a widget, you call a setter on the widget to change its internal state. In Compose, you call the composable function again with new data. Doing so causes the function to be recomposed--the widgets emitted by the function are redrawn, if necessary, with new data. The Compose framework can intelligently recompose only the components that changed.
- When recomposition is canceled, Compose discards the UI tree from the recomposition. If you have any side-effects that depend on the UI being displayed, the side-effect will be applied even if composition is canceled. This can lead to inconsistent app state.
- Ensure that all composable functions and lambdas are idempotent and side-effect free to handle optimistic recomposition.
- If your composable function needs data, it should define parameters for the data. You can then move expensive work to another thread, outside of composition, and pass the data to Compose using mutableStateOf or LiveData

### Best practise
- The more components you add to the UI, the more levels of nesting you create. This can affect readability if a function becomes really large. By making small reusable components it's easy to build up a library of UI elements used in your app. **Each one is responsible for one small part of the screen and can be edited independently.**
- `State` and `MutableState` are interfaces that hold some value and trigger UI updates (recompositions) whenever that value changes.
- To preserve state across recompositions, remember the mutable state using `remember`.



