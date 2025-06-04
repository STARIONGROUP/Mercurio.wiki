Mercurio provides RabbitMQ integration with common implementation of Messaging Client. This common implementation of messaging client reduce the need of code duplication on microservices implementation that requires to interacts with RabbitMQ.
It also eases the setup of ConnectionFactory and also to register multiple ConnectionFactory setup, using the IRabbitMqConnectionProvider.

The wiki will provide information about core functionalities of the library with code snippets per supported exchange type.

Notes: Each code example for exchange type will expect to have at least 2 micro-services (A and B) that used the code provided in the [Dependency Injection](https://github.com/STARIONGROUP/Mercurio/wiki/Dependency-Injection) to register required services. Moreover, it uses an _IServiceProvider_ but it could directly be injected from the **DI**
