# Architecture of API
The API architecture includes:

### **1. Services:**

Services in your API architecture play a crucial role in handling various aspects of the application's functionality. Here's a breakdown of what each type of service may involve:

- **EF Core Service**: This service interacts with the Entity Framework Core (EF Core) to perform database operations. It typically includes methods for querying, inserting, updating, and deleting data from the database. It abstracts the underlying database operations, allowing other parts of the application to work with data in a more structured manner.

- **Repositories**: Repositories are often used in conjunction with EF Core services. They act as an intermediary layer between the database and the rest of the application. Repositories provide a well-defined interface for data access, allowing you to encapsulate data retrieval and manipulation logic. They can help improve code organization and testability.

- **Authorisation Requirements Implementation**: In the context of authentication and authorization, this service is responsible for enforcing access control rules. It may involve checking user roles, permissions, or claims to determine whether a user has the required rights to perform a specific action or access certain resources. Implementing authorization requirements helps protect sensitive parts of your application.

### **2. Models:**

Models are the core data structures in the application. In the API architecture, there are two types of models:

- **Domain Models**: These models represent the core entities and behaviors of your application. They typically reflect the real-world objects the application deals with. These models define the structure of your database tables and are used for data storage and retrieval.
- **Data Transfer Objects (DTOs)**: DTOs are lightweight objects used for transferring data between different layers of your application, such as between the API controllers and services. They are designed to carry only the necessary data for a specific operation, which can help reduce over-fetching or under-fetching of data. DTOs can also be used to shape the data before sending it to clients, enhancing API efficiency and security.

### **3. Controllers:**

Controllers serve as the entry point for incoming HTTP requests in your API. They play a pivotal role in managing the interaction between the API consumers (typically clients or users) and the underlying services. Here's what controllers typically encompass:

- **Request Handling**: Controllers define action methods that respond to specific HTTP requests (e.g., GET, POST, PUT, DELETE). These methods are responsible for processing incoming data, invoking the relevant services, and returning appropriate responses.
- **Model Binding**: Controllers handle model binding, which involves mapping incoming request data (e.g., JSON, form data, query parameters) to the corresponding action method parameters or DTOs. This allows for easy access to user-provided data.
- **Routing**: Routing is configured in controllers to determine which action method should be executed based on the incoming request's URL and HTTP verb. This mapping is crucial for directing requests to the correct endpoint.
- **Response Generation**: Controllers are responsible for constructing and sending HTTP responses back to clients. This includes serializing data into the appropriate format (e.g., JSON) and setting response status codes


