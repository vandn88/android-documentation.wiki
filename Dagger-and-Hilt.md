## Table of Contents  
[Dagger](#dagger)  
[Hilt](#hilt)  

[CodeLabs](#codelabs)
* [Inject](#inject-annotation)
* [Component](#component-annotation)  
* [Module](#module-annotations)  
* * [Binds](#binds-annotation)  
* * [BindsInstance](#bindsinstance-annotation)  
* [Singleton](#using-scopes) 
* [SubComponents](#subComponents)
* * [Scoping Subcomponents](#scoping-subcomponents)  
* [Provides annotation](#provides-annotation)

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

### SubComponents
Subcomponents are components that inherit and extend the object graph of a parent component. Thus, all objects provided in the parent component will be provided in the subcomponent too. In this way, an object from a subcomponent can depend on an object provided by the parent component. 
- For example: We want different instances of RegistrationViewModel for different registration flows. If the user registers and unregisters, we don't want the data from the previous registration to be present. This Component needs to contain registration specific information:
* Add the `inject` methods from `AppComponent` that are specific to `Registration`, i.e. `RegistrationActivity`, `EnterDetailsFragment`, and `TermsAndConditionsFragment`.
* Create a `subcomponent Factory` that we can use to create instances of this subcomponent.
```kotlin
// Definition of a Dagger subcomponent
@Subcomponent
interface RegistrationComponent {
// Factory to create instances of RegistrationComponent
    @Subcomponent.Factory
    interface Factory {
        fun create(): RegistrationComponent
    }

    // Classes that can be injected by this Component
    fun inject(activity: RegistrationActivity)
    fun inject(fragment: EnterDetailsFragment)
    fun inject(fragment: TermsAndConditionsFragment)
}
```
In `AppComponent`, we have to remove the methods that can inject registration view classes because these won't be used anymore, those classes will use the `RegistrationComponent`.
```kotlin
@Singleton
@Component(modules = [StorageModule::class])
interface AppComponent {

    @Component.Factory
    interface Factory {
        fun create(@BindsInstance context: Context): AppComponent
    }

    // Expose RegistrationComponent factory from the graph
    fun registrationComponent(): RegistrationComponent.Factory

    fun inject(activity: MainActivity)
}
```
Now, we have to make `AppComponent` know that `RegistrationComponent` is its `subcomponent` so that it can generate code for that. We need to create a Dagger **module** to do this.
```kotlin
// This module tells AppComponent which are its subcomponents
@Module(subcomponents = [RegistrationComponent::class])
class AppSubcomponents
```
```kotlin
@Singleton
@Component(modules = [StorageModule::class, AppSubcomponents::class])
interface AppComponent { ... }
```
![image](https://user-images.githubusercontent.com/12396146/164160510-2d688102-a970-4f6f-a664-56835ebc4882.png)

#### Scoping Subcomponents
We created a subcomponent because we needed to share the same instance of `RegistrationViewModel` between the `Activity` and `Fragments`. As we did before, if we annotate the Component and classes with the **same scope annotation**, that'll make that typehave a unique instance in the Component.

In this case, we could call this scope @RegistrationScope but this is not a good practice. The scope annotation's name should not be explicit to the purpose it fulfills ==> `ActivityScope`
```kotlin
@Scope
@MustBeDocumented
@Retention(value = AnnotationRetention.RUNTIME)
annotation class ActivityScope
```
```kotlin
// Scopes this ViewModel to components that use @ActivityScope
@ActivityScope
class RegistrationViewModel @Inject constructor(val userManager: UserManager) {
    ...
}
```
```kotlin
// Classes annotated with @ActivityScope will have a unique instance in this Component
@ActivityScope
@Subcomponent
interface RegistrationComponent { ... }
```

#### Subcomponents lifecycle
- `AppComponent` is attached to the lifecycle of the Application because we want to use the same instance of the graph as long as the application is in memory.
- What's the lifecycle of `RegistrationComponent?` One of the reasons why we needed it is because we wanted to share the same instance of the `RegistrationViewModel` between the registration `Activity` and `Fragments`. But we also want a new instance of `RegistrationViewModel` whenever there's a new registration flow. ==> `RegistrationActivity` is the right lifetime for `RegistrationComponent`. For every new Activity, we'll create a new RegistrationComponent and Fragments that can use that instance of RegistrationComponent.
![image](https://user-images.githubusercontent.com/12396146/164176381-c0be2f5e-596d-4f24-aa64-b63a734997ed.png)

### Provides annotation 
Provides annotation in Dagger modules to tell Dagger how to provide:
- Implementations of an interface (although @Binds is recommended because it generates less code and therefore it's more efficient).
- Classes that your project doesn't own (e.g. instances of Retrofit).
```kotlin
@Module
class StorageModule {

    // @Provides tell Dagger how to create instances of the type that this function 
    // returns (i.e. Storage).
    // Function parameters are the dependencies of this type (i.e. Context).
    @Provides
    fun provideStorage(context: Context): Storage {
        // Whenever Dagger needs to provide an instance of type Storage,
        // this code (the one inside the @Provides method) will be run.
        return SharedPreferencesStorage(context)
    }
}
```
### Best Practise
- An `Activity` injects Dagger in the `onCreate` method before calling super.
- A `Fragment` injects Dagger in the `onAttach` method after calling super.

- We want the same instance viewmodel to be injected for the Activity and Fragments (Fragments to reuse the same ViewModel coming from the Activity). But we wouldn't want an instance of viewmodel to be in memory all the time after the flow has finished (but if the Activity changes, we want a different instance). ==> scope viewmodel to activity ==> use [Dagger subcomponents](#subComponents)
- Dagger always provides a new instance of a type when injecting dependencies by default. How can we make Dagger to reuse the same instance every time? With Scoping (Singelton)
- There are two different ways to interact with the Dagger graph:
```kotlin
Declaring a function that returns Unit and takes a class as a parameter allows field injection in that class (e.g. fun inject(activity: MainActivity)).
Declaring a function that returns a type allows retrieving types from the graph (e.g. fun registrationComponent(): RegistrationComponent.Factory).
```
- Scoping rules:
When a type is marked with a scope annotation, it can only be used by Components that are annotated with the same scope.
When a Component is marked with a scope annotation, it can only provide types with that annotation or types that have no annotation.
A subcomponent cannot use a scope annotation used by one of its parent Components.
Components also involve subcomponents in this context.

### Disadvantages
- Dagger-injected fields cannot be private. They need to have at least package-private visibility.

