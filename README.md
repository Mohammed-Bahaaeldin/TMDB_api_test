# TMDB API – Postman Collection

A Postman collection for exploring and making GET requests to **The Movie Database (TMDB) API v3**. It contains example requests for retrieving movie, television, genre, credit, and person information.

## Overview

The collection targets the TMDB API base URL:

```text
https://api.themoviedb.org/3
```

It includes 11 requests covering:

- Retrieving movie details by movie ID
- Searching for movies and TV shows
- Retrieving movie and TV-show details by ID
- Retrieving movie credits
- Listing popular and now-playing movies
- Listing movie genres
- Discovering movies by genre
- Retrieving person details

All requests in the exported collection use the `GET` method.

## Collection contents

| Request | Endpoint | Purpose |
|---|---|---|
| Get movie 550 | `GET /movie/550` | Retrieve details for the movie with ID `550` (Fight Club in the saved example response). |
| Search film 'Inception' | `GET /search/movie` | Search for movies using the query `inception`; requests English-language results. |
| Search tv show 'breaking bad' | `GET /search/tv` | Search for TV shows using the query `breaking bad`; requests English-language results. |
| Search by ID | `GET /movie/969681` | Retrieve details for the movie with ID `969681`. |
| search /for credits | `GET /movie/969681/credits` | Retrieve cast and crew credits for the movie endpoint shown in the request. |
| search popular | `GET /movie/popular` | Retrieve popular movies, with language and page query parameters. |
| search tv show by id | `GET /tv/{{tv_show_id}}` | Retrieve TV-show details using the `tv_show_id` collection variable. |
| Get Movie Genres List | `GET /genre/movie/list` | Retrieve the list of movie genres. |
| Discover Movies by Genre | `GET /discover/movie` | Discover movies filtered by genre and sorted by popularity. |
| Get Now Playing Movies | `GET /movie/now_playing` | Retrieve movies currently listed as now playing. |
| Get Person Details | `GET /person/1892` | Retrieve details for the person with ID `1892`. |

The exported collection also contains saved example responses for these requests. The saved responses show HTTP `200` status codes; these are historical examples included in the export, not a guarantee that future executions will return the same results.

## Prerequisites

- [Postman](https://www.postman.com/downloads/)
- A TMDB account and API credentials with access to the API
- Network access to `api.themoviedb.org`

## Setup

1. Download or clone this repository.
2. Open Postman.
3. Select **Import** and choose the exported `TMDB_api` collection JSON file.
4. Configure the authentication and collection variables described below.
5. Open a request and select **Send** to execute it.

## Authentication and configuration

The collection uses bearer-token authentication at the collection level and contains a request-specific example with API-key and bearer-token headers.

For a safer and more maintainable setup, use Postman variables rather than committing credentials:

| Variable | Purpose |
|---|---|
| `bearer_token` | TMDB API Read Access Token used by the collection-level bearer authentication. |
| `obsession_movie_id` | Movie ID placeholder referenced by the credits request's saved original request. |
| `tv_show_id` | TV-show ID used by the TV details request. |
| `person_id` | Person ID variable included in the collection. |
| `json_web_token_0h7b` | Secret-marked token variable present in the exported collection. |

Set credential variables in a private Postman environment or local collection configuration. Do not commit real API keys or access tokens to version control.

> **Credential hygiene:** The exported collection contains an API-key value directly in the `Get movie 550` request header. Treat any credential that has been shared publicly as exposed: revoke or rotate it in TMDB, then replace it with a Postman variable. The README intentionally does not reproduce the credential.

## Running requests

### Run an individual request

1. Open the imported collection in Postman.
2. Select the request you want to execute.
3. Confirm that the required variables and authentication are configured.
4. Select **Send**.
5. Review the HTTP status, response headers, and JSON response body.

### Run the collection

Use Postman's collection runner to execute the requests in sequence. Requests may depend on valid authentication and, where applicable, valid ID values.

## Validation currently present

The collection includes a collection-level Postman test that checks whether the response status code is `200`:

```javascript
pm.test("Status code is 200", function () {
    pm.response.to.have.status(200);
});
```

The exported request-level test scripts are empty where present. No assertions for response schema, required fields, data types, search-result contents, or database state are defined in the exported collection. Accordingly, this collection should be described as an API request and basic HTTP status-validation collection, rather than as a comprehensive automated test suite.

## Scope and limitations

This collection currently contains GET requests and a basic HTTP `200` status assertion. The export does not show request-body testing, negative or boundary scenarios, response-schema validation, chained workflows, or a broader set of automated assertions.

The saved response examples are useful as reference data, but live API responses can change over time.

## API reference

- [TMDB API Documentation](https://developer.themoviedb.org/docs)
- [TMDB API](https://www.themoviedb.org/)

---

*This collection is intended for API exploration and practice with Postman and the TMDB API.*
