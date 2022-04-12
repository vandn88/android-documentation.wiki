### Why to use DI
- Classes often require references to other classes. With DI you take the dependencies of a class and provide them rather than having the class instance obtain them itself.
- DI is a good technique for creating scalable and testable Android apps. Use containers as a way to share instances of classes in different parts of your app and as a centralized place to create instances of classes using factories.

### Ways to do DI
- Constructor Injection: pass the dependencies of a class to its constructor. Classes such as activities and fragments are instantiated by the system, so constructor injection is not possible ==> use Field Injection
- Field Injection (or Setter Injection): dependencies are instantiated after the class is created.
 
### Why need DI libarry
- When your application gets larger, you will start seeing that you write a lot of boilerplate code (such as factories). You also have to manage the scope and lifecycle of the containers yourself, optimizing and discarding containers that are no longer needed in order to free up memory. Doing this incorrectly can lead to subtle bugs and memory leaks in your app.
===> use Dagger to automate this process and generate the same code you would have written by hand otherwise. 
- Generally, we use Dagger to create the graph of dependencies of our project, manage them for us and be able to get dependencies from the graph