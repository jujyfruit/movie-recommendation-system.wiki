
### 5. Continous Delivery (show me your pipeline in e.g. Jenkins and Travis-CI)
Travis-CI is used - the config is located [here](https://github.com/itrajanovska/movie-recommendation-system/blob/master/.travis.yml), the Travis-CI page is [here](https://travis-ci.org/itrajanovska/movie-recommendation-system).
![travis dashboard](https://user-images.githubusercontent.com/44849389/52539915-e657f300-2d83-11e9-99db-821008a70e70.png)

### 7. DSL (Create a small DSL Demo example snippet in your code even if it does not contribute to your project)

The code is located [here](https://github.com/itrajanovska/movie-recommendation-system/blob/master/dsl/Dsl.kt). As an example, a DSL is created for a student object that consists of name, index, address and multiple subject grades.


### 8. Functional Programming (prove that you have covered all functional definitions in your code as:
- only final data structures

All the data structures used in the project are final. For example, all [models](https://github.com/itrajanovska/movie-recommendation-system/tree/master/app/src/main/java/edu/beuth/movies/models) in the system use only final properties.

- (mostly) side effect free functions

All functions in the project are side effect free. Examples: [here](https://github.com/itrajanovska/movie-recommendation-system/blob/master/app/src/main/java/edu/beuth/movies/services/recommender/MovieRecommenderGrpcClient.kt#L31), [here](https://github.com/itrajanovska/movie-recommendation-system/blob/master/app/src/main/java/edu/beuth/movies/services/impl/TheMovieDbServiceImpl.kt#L26), [here](https://github.com/itrajanovska/movie-recommendation-system/blob/master/app/src/main/java/edu/beuth/movies/services/impl/TheMovieDbServiceImpl.kt#L38), [here](https://github.com/itrajanovska/movie-recommendation-system/blob/master/app/src/main/java/edu/beuth/movies/services/impl/TheMovieDbServiceImpl.kt#L43), [here](https://github.com/itrajanovska/movie-recommendation-system/blob/master/app/src/main/java/edu/beuth/movies/services/impl/TheMovieDbServiceImpl.kt#L67), [here](https://github.com/itrajanovska/movie-recommendation-system/blob/master/app/src/main/java/edu/beuth/movies/services/impl/TheMovieDbServiceImpl.kt#L102), [here](https://github.com/itrajanovska/movie-recommendation-system/blob/master/app/src/main/java/edu/beuth/movies/services/impl/MovieServiceImpl.kt#L13).

- the use of higher order functions

Example usage: [here](https://github.com/itrajanovska/movie-recommendation-system/blob/master/app/src/main/java/edu/beuth/movies/services/impl/TheMovieDbServiceImpl.kt#L38). The [createRequestToken()](https://github.com/itrajanovska/movie-recommendation-system/blob/master/app/src/main/java/edu/beuth/movies/services/impl/TheMovieDbServiceImpl.kt#L26) method can be used as a token provider in `generateAllowAccessDetails(tokenProvider: () -> String)`.

- functions as parameters and return values

As seen [here](https://github.com/itrajanovska/movie-recommendation-system/blob/master/app/src/main/java/edu/beuth/movies/services/TheMovieDbService.kt#L8), the generateAllowAccessDetails function takes in a function as a parameter, and the createRequestToken function is used as the default token provider.

In the function [here](https://github.com/itrajanovska/movie-recommendation-system/blob/master/app/src/main/java/edu/beuth/movies/services/TheMovieDbService.kt#L6) a function is returned as a parameter.

- use clojures / anonymous functions

Usage examples: [here](https://github.com/itrajanovska/movie-recommendation-system/blob/master/analytics/grpc/recommender_servicer.py#L26), [here](https://github.com/itrajanovska/movie-recommendation-system/blob/master/app/src/main/java/edu/beuth/movies/models/FavouriteMoviesResponse.kt#L7).

