### 8. Functional Programming (prove that you have covered all functional definitions in your code as:
- only final data structures

All the data structures used in the project are final. For example, all [models](https://github.com/itrajanovska/movie-recommendation-system/tree/master/app/src/main/java/edu/beuth/movies/models) in the system use only final properties.

- (mostly) side effect free functions

All functions in the project are side effect free. Examples: [here](https://github.com/itrajanovska/movie-recommendation-system/blob/9df067df9262f667e1337010847a4a204e04ebd6/app/src/main/java/edu/beuth/movies/services/recommender/MovieRecommenderGrpcClient.kt#L31), [here](https://github.com/itrajanovska/movie-recommendation-system/blob/9df067df9262f667e1337010847a4a204e04ebd6/app/src/main/java/edu/beuth/movies/services/impl/TheMovieDbServiceImpl.kt#L26), [here](https://github.com/itrajanovska/movie-recommendation-system/blob/9df067df9262f667e1337010847a4a204e04ebd6/app/src/main/java/edu/beuth/movies/services/impl/TheMovieDbServiceImpl.kt#L38), [here](https://github.com/itrajanovska/movie-recommendation-system/blob/9df067df9262f667e1337010847a4a204e04ebd6/app/src/main/java/edu/beuth/movies/services/impl/TheMovieDbServiceImpl.kt#L43), [here](https://github.com/itrajanovska/movie-recommendation-system/blob/9df067df9262f667e1337010847a4a204e04ebd6/app/src/main/java/edu/beuth/movies/services/impl/TheMovieDbServiceImpl.kt#L67), [here](https://github.com/itrajanovska/movie-recommendation-system/blob/9df067df9262f667e1337010847a4a204e04ebd6/app/src/main/java/edu/beuth/movies/services/impl/TheMovieDbServiceImpl.kt#L102), [here](https://github.com/itrajanovska/movie-recommendation-system/blob/9df067df9262f667e1337010847a4a204e04ebd6/app/src/main/java/edu/beuth/movies/services/impl/MovieServiceImpl.kt#L13).

- the use of higher order functions

Example usage: [here](https://github.com/itrajanovska/movie-recommendation-system/blob/9df067df9262f667e1337010847a4a204e04ebd6/app/src/main/java/edu/beuth/movies/services/impl/TheMovieDbServiceImpl.kt#L38). The [createRequestToken()](https://github.com/itrajanovska/movie-recommendation-system/blob/9df067df9262f667e1337010847a4a204e04ebd6/app/src/main/java/edu/beuth/movies/services/impl/TheMovieDbServiceImpl.kt#L26) method can be used as a token provider in `generateAllowAccessDetails(tokenProvider: () -> String)`.

- functions as parameters and return values

As seen [here](https://github.com/itrajanovska/movie-recommendation-system/blob/9df067df9262f667e1337010847a4a204e04ebd6/app/src/main/java/edu/beuth/movies/services/TheMovieDbService.kt#L8), the generateAllowAccessDetails function takes in a function as a parameter, and the createRequestToken function is used as the default token provider.

- use clojures / anonymous functions

