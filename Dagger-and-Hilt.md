## Table of Contents  
[Dagger](#dagger)  
[Hilt](#hilt)  

[CodeLabs](#codelabs)
* [Inject](#inject-annotation)
* [Component](#component-annotation)  
* [Component](#component-annotation)  
* [Module](#module-annotations)  
** [Binds](#binds-annotations)  
** [BindsInstance](#bindsInstance-annotations)  
* [Singleton](#using-scopes)  

## Dagger
* If the application gets larger, taking all the dependencies and connecting them correctly can require a large amount of boilerplate code(e.g. with Factories). Doing this wrong can lead to subtle bugs and memory leaks in your app. ==> need a DI library
* Dagger **is a popular dependency injection library** for Java, Kotlin, and Android that is maintained by Google
* Dagger to **automate** this process and generate the same code you would have written by hand otherwise. It means Dagger **using DI by creating and managing the graph of dependencies for you**

## Hilt
Hilt is built on top of the Dagger dependency injection library, providing a standard way to incorporate Dagger into an Android application.
### The goals of Hilt are:
Because the Android OS instantiates many of its own framework classes, using Dagger in an Android app requires you to write a substantial amount of boilerplate. Hilt **reduces the boilerplate code** that is **involved in using Dagger** in an Android application.
### How Hilt works
Hilt automatically generates and provides the following:
- Components for integrating Android framework classes with Dagger that you would otherwise need to create by hand.
- Scope annotations to use with the components that Hilt generates automatically.
- Predefined bindings to represent Android classes such as `Application` or `Activity`.
- Predefined qualifiers to represent `@ApplicationContext` and `@ActivityContext`

## [CodeLabs](https://developer.android.com/codelabs/android-dagger#2)

### @Inject annotation
```kotlin
// Constructor Injection
class RegistrationViewModel @Inject constructor(val userManager: UserManager) {
    ...
}
```
```kotlin
// Field Injection (or Setter Injection)
class RegistrationActivity : AppCompatActivity() {

    // @Inject annotated fields will be provided by Dagger
    @Inject
    lateinit var registrationViewModel: RegistrationViewModel

    override fun onCreate(savedInstanceState: Bundle?) {
    ...
```
* When use CI vs FI ==> Read [Ways to do DI](https://github.com/vandn88/android-documentation/wiki/Dependency-Injection#ways-to-do-di)
* When @Inject is annotated on a **class constructor**, it's telling Dagger how to **provide instances of that class**. When it's annotated on a **class field**, it's telling Dagger that it needs to **populate the field with an instance** of that type

### @Component annotation
A `@Component` interface gives the information Dagger needs to generate the graph at compile-time. **The parameter** of the interface **methods** **define what classes request injection**.
```kotlin
// Definition of a Dagger component
@Component
interface AppComponent {
    // we're telling Dagger that RegistrationActivity requests injection and that it has to provide the dependencies which are annotated with @Inject (i.e. RegistrationViewModel as we defined in the previous step).
    fun inject(activity: RegistrationActivity)
}
```
### @Module annotations
* The way we tell Dagger how to provide an **interface** is different, interface cannot be instantiated directly. We need to tell Dagger what implementation of interface we want to use. To do this we will use a Dagger Module. A Dagger Module is a class that is annotated with `@Module`.
* Modules are a way to encapsulate how to provide objects in a semantic way
```kotlin
// Tells Dagger this is a Dagger module
@Module
class StorageModule {

}
```
### @Binds annotation
* Use `@Binds` to tell Dagger which **implementation** it needs to use when providing an interface.
* `@Binds` must annotate an **abstract** function

```kotlin
// Tells Dagger this is a Dagger module
// Because of @Binds, StorageModule needs to be an abstract class
@Module
abstract class StorageModule {

    // Makes Dagger provide SharedPreferencesStorage when a Storage type is requested
    @Binds
    abstract fun provideStorage(storage: SharedPreferencesStorage): Storage
}
```
* `provideStorage` is just an arbitrary method name, it could be anything we like, it doesn't matter to Dagger. What Dagger cares about is the parameter and the return type.
* `StorageModule` is abstract now because the provideStorage is abstract.

```kotlin
// Definition of a Dagger component that adds info from the StorageModule to the graph, AppComponent can access the information that StorageModule contains.
@Component(modules = [StorageModule::class])
interface AppComponent {
    
    // Classes that can be injected by this Component
    fun inject(activity: RegistrationActivity)
}
```

### @BindsInstance annotation
* Use @BindsInstance for objects that are constructed outside of the graph (e.g. instances of Context).
* `Context` is provided by the Android system and therefore constructed outside of the graph. Since `Context` is already **available at the time we'll be creating an instance of the graph**, we can pass it in is with a **Component Factory** and using the `@BindsInstance` annotation.

```kotlin
@Component(modules = [StorageModule::class])
interface AppComponent {

    // Factory to create instances of the AppComponent
    @Component.Factory
    interface Factory {
        // With @BindsInstance, the Context passed in will be available in the graph
        fun create(@BindsInstance context: Context): AppComponent
    }

    fun inject(activity: RegistrationActivity)
}
```
What does our `AppComponent` graph look like now?

![image](https://user-images.githubusercontent.com/12396146/163238438-73c917c9-3a3c-4921-b899-82f322707612.png)

- Dagger always provides a new instance of a type ==> How can we make Dagger to reuse the same instance every time

### Using Scopes
- Use Scopes to have a unique instance of a type in a Component.

```kotlin
@Singleton
@Component(modules = [StorageModule::class])
interface AppComponent { ... }
```
```kotlin
@Singleton
class UserManager @Inject constructor(private val storage: Storage) {
    ...
}
```
### Best Practise
- An `Activity` injects Dagger in the `onCreate` method before calling super.
- A `Fragment` injects Dagger in the `onAttach` method after calling super.
- We want the same instance viewmodel to be injected for the Activity and Fragments. But we wouldn't want an instance of viewmodel to be in memory all the time after the flow has finished.==> scope viewmodel to activity

### Disadvantages
- Dagger-injected fields cannot be private. They need to have at least package-private visibility.
