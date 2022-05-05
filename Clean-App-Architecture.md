![image](https://user-images.githubusercontent.com/12396146/166969719-54c66da4-0f30-4d81-8a4d-b074350472af.png)

### UI Layer
The UI layer that displays application data on the screen and also to serve as the primary point of user interaction. Whenever the data changes, either due to user interaction (like pressing a button) or external input (like a network response), the UI should update to reflect those change
![image](https://user-images.githubusercontent.com/12396146/166972967-8a139c43-cd7a-49ed-bc92-d60055a5a853.png)

- The UI elements that render the data on the screen. You build these elements using Views or Jetpack Compose functions.
- State holders (such as ViewModel classes) that hold data, expose it to the UI, and handle logic.
Details:
- The ViewModel holds and exposes the state to be consumed by the UI. The UI state is application data transformed by the ViewModel.
- The UI notifies the ViewModel of user events
- The ViewModel handles the user actions and updates the state.
- The updated state is fed back to the UI to render.
- The above is repeated for any event that causes a mutation of state.
- For navigation destinations or screens, the ViewModel works with **repositories** or **use case** classes to get data and transform it into the UI state while incorporating the effects of events that may cause mutations of the state

- The data layer that contains the business logic of your app and exposes application data.
- The domain layer to simplify and reuse the interactions between the UI and data layers.