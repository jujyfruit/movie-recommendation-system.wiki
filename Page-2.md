### 1. UML (at least 3 diagrams)

The following diagram shows the separate building blocks of the application and how they interact with each other.
The Web Application is written in Kotlin and Java. The analytics engine is written in Python.
The 2 services interact with each other via [gRPC](https://grpc.io/) calls.
![services diagram](https://user-images.githubusercontent.com/44849389/52539616-ad6a4f00-2d80-11e9-9ded-ed6ecdc0b35f.png)

This UML class diagram shows the basic entities used in the application.
![movie recommendation - UML Class Diagram](https://user-images.githubusercontent.com/44849389/52539509-223c8980-2d7f-11e9-97cb-862b9d494f2a.png)

This UML activity diagram shows the basic flow by which the user selects his/her favourite movie and the way the recommendations are calculated.
![movie recommendation - UML Activity Diagram](https://user-images.githubusercontent.com/44849389/52534729-6874f700-2d45-11e9-98a4-8b384819d7c1.png)

This UML sequence diagram displays the interaction of the back-end objects that is needed for the movie calculations to be calculated.
![movie recommendation - UML sequence diagram](https://user-images.githubusercontent.com/44849389/52534731-6a3eba80-2d45-11e9-8fa3-bb1ef6d5e5f7.png)

This UML sequence diagram displays the interaction of the back-end objects that is needed in order to load the user's favourite movies in [TheMovieDb](https://www.themoviedb.org/). 
![select reference movies - UML sequence diagram](https://user-images.githubusercontent.com/44849389/52534732-6ca11480-2d45-11e9-8678-ebdc248a9f7f.png)


### 2. Metrics (at least two. Sonarcube would be great)

Sonarqube is used to calculate various metrics. Also there's a [travis-ci config](https://github.com/itrajanovska/movie-recommendation-system/blob/master/.travis.yml#L6) set up in order to continuously do the sonarqube analysis. The results can be seen in the [sonarcloud.io dashboard](https://sonarcloud.io/dashboard?id=itrajanovska-github).
In the screenshot below it can be seen that there' no code duplications, no code smells, no bugs and 19% code test coverage.
![sonarcloud dashboard](https://user-images.githubusercontent.com/44849389/52539808-b2300280-2d82-11e9-8ade-b69e977fd63b.png)


### 3. Clean Code Development (at least 5 points you can show me)

**principle - Don't Repeat Yourself (DRY)**

![Code duplication metric](https://user-images.githubusercontent.com/44849389/52536144-ee4d6e00-2d56-11e9-8bce-fbaf96cc5931.png)
In [TheMovieDbServiceImpl](https://github.com/itrajanovska/movie-recommendation-system/blob/master/app/src/main/java/edu/beuth/movies/services/impl/TheMovieDbServiceImpl.kt) class there's a `getApiPath` function that calculates the full api path for an endpoint. This method is reused 4 times throughout the class.

**Favor Composition over Inheritance (FCoI)**

Composition is used throughout the project, for example in [MovieServiceImpl](https://github.com/itrajanovska/movie-recommendation-system/blob/master/app/src/main/java/edu/beuth/movies/services/impl/MovieServiceImpl.kt), [TheMovieDbServiceImpl](https://github.com/itrajanovska/movie-recommendation-system/blob/master/app/src/main/java/edu/beuth/movies/services/impl/TheMovieDbServiceImpl.kt) and [HomeController](https://github.com/itrajanovska/movie-recommendation-system/blob/master/app/src/main/java/edu/beuth/movies/views/home/HomeController.kt).
Class inheritance is not used anywhere in the project.

**Single Responsibility Principle (SRP)**

[TheMovieDbServiceImpl](https://github.com/itrajanovska/movie-recommendation-system/blob/master/app/src/main/java/edu/beuth/movies/services/impl/TheMovieDbServiceImpl.kt) is used only for communicating with the TheMovieDB API.
[HomeController](https://github.com/itrajanovska/movie-recommendation-system/blob/master/app/src/main/java/edu/beuth/movies/views/home/HomeController.kt) is used only for routing the front-end requests to the back-end services.
[MovieServiceImpl](https://github.com/itrajanovska/movie-recommendation-system/blob/master/app/src/main/java/edu/beuth/movies/services/impl/MovieServiceImpl.kt) is used only for loading movies data from the database.


**Interface Segregation Principle (ISP)**

All back-end services are modelled by interfaces. The client code that uses them only uses the interface and is not aware of the concrete implementations. Example interfaces: [MovieService](https://github.com/itrajanovska/movie-recommendation-system/blob/master/app/src/main/java/edu/beuth/movies/services/MovieService.kt), [TheMovieDbService](https://github.com/itrajanovska/movie-recommendation-system/blob/master/app/src/main/java/edu/beuth/movies/services/TheMovieDbService.kt), [MovieRecommender](https://github.com/itrajanovska/movie-recommendation-system/blob/master/app/src/main/java/edu/beuth/movies/services/recommender/MovieRecommender.kt).
Example usage of the interfaces: [HomeController](https://github.com/itrajanovska/movie-recommendation-system/blob/master/app/src/main/java/edu/beuth/movies/views/home/HomeController.kt#L17).


**Dependency Inversion Principle**

The project leverages [Spring Framework's inversion of control container](https://docs.spring.io/spring/docs/3.2.x/spring-framework-reference/html/beans.html) in order to implement the DI principle. Example usage dependency inversion: [HomeController](https://github.com/itrajanovska/movie-recommendation-system/blob/master/app/src/main/java/edu/beuth/movies/views/home/HomeController.kt#L17).


**Automated unit tests**
 
[SpockFramework](http://spockframework.org/) is used to write unit tests for the various services. Example test classes: [HomeControllerTest](https://github.com/itrajanovska/movie-recommendation-system/blob/master/app/src/test/groovy/edu/beuth/movies/HomeControllerTest.groovy), [MovieServiceImplTest](https://github.com/itrajanovska/movie-recommendation-system/blob/master/app/src/test/groovy/edu/beuth/movies/MovieServiceImplTest.groovy), [TheMovieDbServiceImplTest](https://github.com/itrajanovska/movie-recommendation-system/blob/master/app/src/test/groovy/edu/beuth/movies/TheMovieDbServiceImplTest.groovy). The test are run automatically during each build on Travis-CI ([here](https://github.com/itrajanovska/movie-recommendation-system/blob/master/.travis.yml#L14) is the command with which the tests are called during the Travis build). Also, the [Jacoco](https://github.com/jacoco/jacoco) plugin is used to generate a test code coverage report automatically.


### 4. Build Management with any Build System as Ant, Maven, Gradle, etc.

Gradle is used as a build management tool, the config is located [here](https://github.com/itrajanovska/movie-recommendation-system/blob/master/app/build.gradle).


<br/>

The next documentation points are located in [Page 3](https://github.com/itrajanovska/movie-recommendation-system/wiki/Page-3).
