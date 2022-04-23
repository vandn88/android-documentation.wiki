* [Introduce](#introduce)
* [HiltAndroidApp](#hiltandroidapp)
* [AndroidEntryPoint](#androidentrypoint)
* [Singleton](#singleton)
* [Module](#module)
* [Provides](#provides)
* [Qualifier](#qualifier)
* [Notes](#notes)
* [CheatSheet](#hilt-and-dagger-cheatsheet)
### Introduce
- Hilt is a dependency injection library for Android that reduces the boilerplate of doing manual dependency injection in your project.
- Hilt provides a standard way to use DI in your application by providing containers for every Android class in your project and managing their lifecycles automatically.
- Hilt is built on top of the popular DI library Dagger to benefit from the compile-time correctness, runtime performance, scalability, and Android Studio support that Dagger provides

#### The goals of Hilt are:
Because the Android OS instantiates many of its own framework classes, using Dagger in an Android app requires you to write a substantial amount of boilerplate. Hilt **reduces the boilerplate code** that is **involved in using Dagger** in an Android application.
### How Hilt works
Hilt automatically generates and provides the following:
- Components for integrating Android framework classes with Dagger that you would otherwise need to create by hand.
- **Scope annotations ** to use with the components that Hilt generates **automatically**.
- Predefined bindings to represent Android classes such as `Application` or `Activity`.
- Predefined qualifiers to represent `@ApplicationContext` and `@ActivityContext`

#### Component lifetimes
Hilt automatically creates and destroys instances of generated component classes following the lifecycle of the corresponding Android classes.
![image](https://user-images.githubusercontent.com/12396146/164880197-6d80f539-9b3f-413f-b1c0-17589fe857fc.png)

#### Component scopes
![image](https://user-images.githubusercontent.com/12396146/164881434-5466b9e5-d535-43d2-9a0c-11f0153ec4e1.png)

### HiltAndroidApp
- Add a container that is attached to the app's lifecycle, we need to annotate the Application class with @HiltAndroidApp ==> @HiltAndroidApp triggers Hilt's code generation.

### AndroidEntryPoint
- With @AndroidEntryPoint, Hilt will create a dependencies container that is attached to Acitivty/Fragment/...'s lifecycle and will be able to inject instances into Activity/Fragment...
```kotlin
@AndroidEntryPoint
class MainActivity : AppCompatActivity() { ... }
```

### Singleton
to make Application container always provide the same instance
```kotlin
@HiltAndroidApp
class LogApplication : Application()
```
### ActivityScoped
to make Activity container to always provide the same instance of a type

### Module
Modules are used to add bindings to Hilt, or in other words, to tell Hilt how to provide instances of different types
```kotlin
@InstallIn(SingletonComponent::class)
@Module
object DatabaseModule {

    @Provides
    fun provideLogDao(database: AppDatabase): LogDao {
        return database.logDao()
    }

    @Provides
    @Singleton
    fun provideDatabase(@ApplicationContext appContext: Context): AppDatabase {
        return Room.databaseBuilder(
            appContext,
            AppDatabase::class.java,
            "logging.db"
        ).build()
    }
}
```

### Provides
- We can annotate a function with @Provides in Hilt modules to tell Hilt how to provide types that cannot be constructor injected.
- The function body of a function that is annotated with @Provides will be executed every time Hilt needs to provide an instance of that type.
- The function parameters are the dependencies of that type.

```kotlin
@InstallIn(SingletonComponent::class)
@Module
object DatabaseModule {

    @Provides
    fun provideLogDao(database: AppDatabase): LogDao {
        return database.logDao()
    }
}
```
### Binding
- You can include bindings for types that cannot be **constructor-injected** such as **interfaces** or **classes that are not contained in your project**. An example of this is **OkHttpClient** - you need to use its builder to create an instance.
- `@Binds` must annotate an abstract function (since it's abstract, it doesn't contain any code and the class needs to be abstract too)
-  The return type of the abstract function is the interface we want to provide an implementation for
```kotlin
@InstallIn(ActivityComponent::class)
@Module
abstract class NavigationModule {

    @Binds
    abstract fun bindNavigator(impl: AppNavigatorImpl): AppNavigator
}
```
```kotlin
class AppNavigatorImpl @Inject constructor(
    private val activity: FragmentActivity
) : AppNavigator {
    ...
}
```

### Qualifier 
- A qualifier is an annotation used to identify a binding.
- To tell Hilt how to provide different implementations (multiple bindings) of the same type, you can use qualifiers.
```kotlin
@Qualifier
annotation class InMemoryLogger

@Qualifier
annotation class DatabaseLogger

@InstallIn(SingletonComponent::class)
@Module
abstract class LoggingDatabaseModule {

    @DatabaseLogger
    @Singleton
    @Binds
    abstract fun bindDatabaseLogger(impl: LoggerLocalDataSource): LoggerDataSource
}

@InstallIn(ActivityComponent::class)
@Module
abstract class LoggingInMemoryModule {

    @InMemoryLogger
    @ActivityScoped
    @Binds
    abstract fun bindInMemoryLogger(impl: LoggerInMemoryDataSource): LoggerDataSource
}
```
```kotlin
@AndroidEntryPoint
class LogsFragment : Fragment() {

    @InMemoryLogger
    @Inject lateinit var logger: LoggerDataSource
    ...
}
```
```kotlin
@AndroidEntryPoint
class ButtonsFragment : Fragment() {

    @InMemoryLogger
    @Inject lateinit var logger: LoggerDataSource
    ...
}
```

### EntryPoint
- Hilt comes with support for the most common Android components. However, you might need to perform field injection in classes that either are not supported directly by Hilt or cannot use Hilt, for example: ContentProvider ==> use EntryPoint
- An entry point is an interface with an accessor method for each binding type we want 
```kotlin
class LogsContentProvider: ContentProvider() {

    @InstallIn(SingletonComponent::class)
    @EntryPoint
    interface LogsContentProviderEntryPoint {
        fun logDao(): LogDao
    }

    private fun getLogDao(appContext: Context): LogDao {
        val hiltEntryPoint = EntryPointAccessors.fromApplication(
            appContext,
            LogsContentProviderEntryPoint::class.java
        )
        return hiltEntryPoint.logDao()
    }
    ...
}
```
### Notes
- Fields injected by Hilt cannot be private. Attempting to inject a private field with Hilt results in a compilation error.
- Only supports activities that extend ComponentActivity, such as AppCompatActivity.
- Only supports fragments that extend androidx.Fragment.
- Does not support retained fragments.
- `ActivityRetainedComponent` lives across configuration changes, so it is created at the first `Activity#onCreate()` and destroyed at the last Activity#onDestroy().
- Scoping a binding to a component can be costly because the provided object stays in memory until that component is destroyed. Minimize the use of scoped bindings in your application. It is appropriate to use component-scoped bindings for bindings with an internal state that requires that same instance to be used within a certain scope, for bindings that need synchronization, or for bindings that you have measured to be expensive to create.
- Hilt doesn't generate a component for broadcast receivers because Hilt injects broadcast receivers directly from SingletonComponent.

### Hilt And Dagger cheatsheet
https://developer.android.com/images/training/dependency-injection/hilt-cheatsheet.png

### Code Labs
https://developer.android.com/codelabs/android-hilt

