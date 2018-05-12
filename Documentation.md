# What2Watch

What2Watch is a web based app that allow users to search for a movie. The system can recommend related movies to the user by our algorithm.

[Demo Link](http://165.227.183.89:5051)

## Overview

The system consists of three parts: database where the data is stored, backend server that serve the data to the user, frontend interface that display the result to the user and accept the input from the user.

We implemented the following functions:

- Search for specific movie by its name
- Display the information (e.g. name, actors, short description, genres) to the user
- Recommend related movies by their genres and user's ratings

## Implementation

### Database: Neo4j

We used Neo4j as our database to store all the movies and their relationship. Neo4j is a graph based database that data is stored as vertices and their relationships are stored as edges, therefore, we can easily describe the movie by finding how it connects with other vertices such as genre vertex or actor vertex. Also, this data structure allows us find related movies easily. We are be able to fetch the distance between two movie vertices, and shorter and more path between two movies means that they are more similar.

### Backend Server: Apollo (GraphQL)

To serve the data to the client, we have to implement a dynamic server. We chose GraphQL which supports flexible endpoint to feed these data. Apollo is a GraphQL library which is used commonly. It provides a driver plug-in that can connect with the application layer with the database. We simply added the driver and defined the schema as below.

```graphql
type Movie {
  movieId: ID!
  title: String
  year: Int
  plot: String
  poster: String
  imdbRating: Float
  genres: [String]
  similar(first: Int=3, offset:Int=0): [Movie]
}
type Query {
  moviesByTitle(subString: String!, first: Int=3, offset: Int=0): [Movie]
}
```

We also developed two queries to help user easily get the related movies.

```graphql
MATCH (m:Movie) WHERE m.movieId = $movieId
MATCH (m)-[:IN_GENRE]->(g:Genre)<-[:IN_GENRE]-(movie:Movie)
WITH m, movie, COUNT(*) AS genreOverlap
MATCH (m)<-[:RATED]-(:User)-[:RATED]->(movie:Movie)
WITH movie,genreOverlap, COUNT(*) AS userRatedScore
RETURN movie ORDER BY (0.9 * genreOverlap) + (0.1 * userRatedScore)  DESC LIMIT 3
```

Our recommendation algorithm is going to query specific movie by its id that is provided by the user, then access all movies which have overlap genres with this movie, and calculate the similarity by a weighted sum of the number of genres overlapped and the score rating by the users. We truncated the results to top 3 and returned it back to the client.

### Frontend Interface: React

We used React to implement the frontend client. To use and connect the Apollo backend, we installed the Apollo client and configured it. To search the movie, we ran the following GraphQL query on the client side.

```graphql
query MovieListQuery($title: String!){
    movies: moviesByTitle(subString: $title, first: 10) {
        title
        movieId
        imdbRating
        plot
        poster
        year
        genres
        similar {
            movieId
            poster
            title
        }
    }
}
```

As described in the section, this query may search for movies by its name. The query will return the basic information of the movie (e.g. title, rating, poster, year, genres) and the similar movies.

<img width="814" alt="wx20180511-213053 2x" src="https://user-images.githubusercontent.com/32994023/39952708-9bbabade-5562-11e8-85e9-ceda0bd78cd1.png">

## API Documentation and Usage

### Install Instruction

1. Install the Neo4j server, and fill in the movie data
2. Install NodeJs, YARN
3. Install the dependencies of the server and the client, which can be done by running `yarn install` under the folder `client` and `server`
4. Running the server by `babel src/server.js`
5. Serve the static client by either running `yarn start` or building by `yarn build` then serving the static file by `http-serve`

### API

We used the GraphQL which are highly flexible. The Apollo provides a debugging web tool GraphiQL which can run the query and get the results from the database. You can access the tool by [http://165.227.183.89:5050/graphiql](http://165.227.183.89:5050/graphiql). The schema is defined as above.

<img width="811" alt="wx20180511-213754 2x" src="https://user-images.githubusercontent.com/32994023/39952773-9af82360-5563-11e8-9415-49fd41729ba1.png">

## Contribution

- Keren Wang (wkeren2): Database and Backend, Documentation
- Yunwen Zhu (yunwenz2): Frontend Client, Video