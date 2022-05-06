![image](https://user-images.githubusercontent.com/12396146/166969719-54c66da4-0f30-4d81-8a4d-b074350472af.png)

## UI Layer
The UI layer that displays application data on the screen and also to serve as the primary point of user interaction. Whenever the data changes, either due to user interaction (like pressing a button) or external input (like a network response), the UI should update to reflect those change
![image](https://user-images.githubusercontent.com/12396146/166972967-8a139c43-cd7a-49ed-bc92-d60055a5a853.png)

- The UI elements that render the data on the screen. You build these elements using Views or Jetpack Compose functions.
- State holders (such as ViewModel classes) that hold data, expose it to the UI, and handle logic.

### Undirectional data flow
- The ViewModel holds and exposes the state to be consumed by the UI. The UI state is application data transformed by the ViewModel.
- The UI notifies the ViewModel of user events
- The ViewModel handles the user actions and updates the state.
- The updated state is fed back to the UI to render.
- The above is repeated for any event that causes a mutation of state.
- For navigation destinations or screens, the ViewModel works with **repositories** or **use case** classes to get data and transform it into the UI state while incorporating the effects of events that may cause mutations of the state

### Types of logic
- **Business logic** is what to do with state changes. As mentioned already, one example is bookmarking an article in the case study app. Business logic is usually placed in the domain or data layers, but never in the UI layer.
- **UI behavior logic or UI logic** is how to display state changes on the screen. Examples include obtaining the right text to show on the screen using Android Resources, navigating to a particular screen when the user clicks a button, or displaying a user message on the screen using a toast or a snackbar.
- The UI logic, particularly when it involves UI types like `Context`, should live in the UI, not in the ViewModel. If the UI grows in complexity and you want to delegate the UI logic to another class to favor testability and separation of concerns, you can create a simple class as a **state holder**

## Domain Layer
- The domain layer is responsible for encapsulating complex business logic, or simple business logic that is reused by multiple ViewModels
- This layer is optional because not all apps will have these requirements. You should only use it when needed-for example, to handle complexity or favor reusability
A domain layer provides the following benefits:
- It avoids code duplication.
- It improves readability in classes that use domain layer classes.
- It improves the testability of the app.
- It avoids large classes by allowing you to split responsibilities.

To keep these classes simple and lightweight, **each use case** should only have **responsibility over a single functionality**,
and they should not contain mutable data. You should instead handle mutable data in your UI or data layers.

![image](https://user-images.githubusercontent.com/12396146/167062113-120a0455-baca-45c5-97ce-47cf66190d80.png)

### Naming conventions in this guide
`verb in present tense + noun/what (optional) + UseCase.`
For example: `FormatDateUseCase`, `LogOutUserUseCase`, `GetLatestNewsWithAuthorsUseCase`, or `MakeLoginRequestUseCase`.

### Call use cases in Kotlin
In Kotlin, you can make use case class instances callable as functions by defining the invoke() function with the operator modifier. See the following example:
```kotlin
class FormatDateUseCase(userRepository: UserRepository) {

    private val formatter = SimpleDateFormat(
        userRepository.getPreferredDateFormat(),
        userRepository.getPreferredLocale()
    )

    operator fun invoke(date: Date): String {
        return formatter.format(date)
    }
}
```
## Data Layer
![image](https://user-images.githubusercontent.com/12396146/167062566-7c29c0f8-2db0-498c-905b-fafa861547ad.png)
Repository classes are responsible for the following tasks:
- Exposing data to the rest of the app.
- Centralizing changes to the data.
- Resolving conflicts between multiple data sources.
- Abstracting sources of data from the rest of the app.
- Containing business logic.
### Naming conventions in this guide
`type of data + Repository.`
For example: `NewsRemoteDataSource` or `NewsLocalDataSource`
### Common tasks
- Make a network request
- Create the data source
- Create the repository
- The data layer that contains the business logic of your app and exposes application data.
- The domain layer to simplify and reuse the interactions between the UI and data layers.