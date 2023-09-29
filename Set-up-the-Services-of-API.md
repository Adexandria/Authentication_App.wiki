## API Services
> **Note**
> The services used in API follows [SOLID](https://www.dotnettricks.com/learn/designpatterns/solid-design-principles-explained-using-csharp)principles. It is recommended you learn [SOLID](https://www.dotnettricks.com/learn/designpatterns/solid-design-principles-explained-using-csharp) principles before you proceed

- Set up the database layer using the ORM (Object relational mapper) of choice.
- Set up the database schema and tables
- Set up the User service using any architectural pattern of your choice. The pattern used is called **Repository pattern**. This is a domain-driven design pattern that keeps persistence concerns outside of the system’s domain model. The repository acts as a connector between the domain layer and the db. layer.

> **Note**
> Always use one domain model per repository.

- Set up the Password Manager.
- Set up the Authentication service to set up the functions to generate access tokens. The access token contains Claims (These includes information about the user), expiry date and security key.

### Register Services
Once you've configured all the services, the next step is to perform service registration through Dependency Injection. **Dependency Injection** (DI) is the process of introducing the required object (dependency) of a class into another class that relies on it. For instance, if we have a class called A and it requires class B to create a new instance of A, we can achieve this by injecting class B into class A.

#### Service Lifetimes

There are three lifetimes that can be use in DI. These lifetimes helps to define the lifecycle of instances or objects in the application.

- **Transient:** The service is created each time they are requested.  For instance we have Class A that depends on class B. A new instance of class A and B will be created. if class c depends on class B. when a new instance of C is created, a new class B is also created.

   ```csharp
      services.AddTransient<IExampleTransientService, ExampleTransientService>();
   ```

- **Scoped**: Services are created in each request. For example, We have class A and class C that depends on class B. If class A and B has been instantiated, the same instance of B will be used in instantiate class C. The lifecycle of Class B is dependent of Class A and C. so if the class A and C gets disposed, class b will also be disposed.

   ```csharp
      services.AddScoped<IExampleScopedService, ExampleScopedService>();
   ```

- **Singleton**: Services are created once for the lifetime of the application. For example, when a class B is created it is used through out the lifetime of the application. it gets disposed when the application stops running or crashes.

   ```csharp
      services.AddSingleton<IExampleSingletonService, ExampleSingletonService>();
   ```

Register the API services based on their lifetime