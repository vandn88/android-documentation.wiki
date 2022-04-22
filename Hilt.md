Hilt is built on top of the Dagger dependency injection library, providing a standard way to incorporate Dagger into an Android application.
### The goals of Hilt are:
Because the Android OS instantiates many of its own framework classes, using Dagger in an Android app requires you to write a substantial amount of boilerplate. Hilt **reduces the boilerplate code** that is **involved in using Dagger** in an Android application.
### How Hilt works
Hilt automatically generates and provides the following:
- Components for integrating Android framework classes with Dagger that you would otherwise need to create by hand.
- Scope annotations to use with the components that Hilt generates automatically.
- Predefined bindings to represent Android classes such as `Application` or `Activity`.
- Predefined qualifiers to represent `@ApplicationContext` and `@ActivityContext`