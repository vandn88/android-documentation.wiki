## Dagger
* If the application gets larger, taking all the dependencies and connecting them correctly can require a large amount of boilerplate code(e.g. with Factories). Doing this wrong can lead to subtle bugs and memory leaks in your app. ==> need a DI library
* Dagger is a popular dependency injection library for Java, Kotlin, and Android that is maintained by Google
* Dagger to automate this process and generate the same code you would have written by hand otherwise. It means Dagger using DI by creating and managing the graph of dependencies for you

## Hilt
Hilt is built on top of the Dagger dependency injection library, providing a standard way to incorporate Dagger into an Android application.
### The goals of Hilt are:
Because the Android OS instantiates many of its own framework classes, using Dagger in an Android app requires you to write a substantial amount of boilerplate. Hilt **reduces the boilerplate code** that is **involved in using Dagger** in an Android application.
### How Hilt works
Hilt automatically generates and provides the following:
- Components for integrating Android framework classes with Dagger that you would otherwise need to create by hand.
- Scope annotations to use with the components that Hilt generates automatically.
- Predefined bindings to represent Android classes such as Application or Activity.
- Predefined qualifiers to represent @ApplicationContext and @ActivityContext

## CodeLabs
https://developer.android.com/codelabs/android-dagger#2
### @Inject annotation
```kotlin
// @Inject tells Dagger how to provide instances of this type
// Dagger also knows that UserManager is a dependency
class RegistrationViewModel @Inject constructor(val userManager: UserManager) {
    ...
}
```
RegistrationViewModel has UserManager as dependency since the constructor takes an instance of UserManager as an argument.