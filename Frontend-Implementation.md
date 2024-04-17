The web app side (frontend) of the system mainly consists of querying the [Transcript API](https://github.com/Script-Search/Frontend/wiki/Transcript-API) (one or more times), then parsing and displaying the results to the user. The queries themselves, as well as the details of the results displaying process and additional features, are explained in-depth below.

# API Queries
We split our connections with the backend into (at most) two requests: a URL request, and a search request. This is to easily cover all possible cases wherein the user provides one, both, or neither inputs. In particular,
* if the user provides *both* a URL and a search query, we make a URL request, then include the response in the search query that follows.
* if the user provides *no* URL, but a search query, only a search request is made, and the results are populated on-screen.
* if the user provides a URL, but *no* search query, only a URL request is made, and a on-screen message informs the user of its completion.
* if the user provides *neither* a URL nor a search query, no request is made, and an error message is displayed.

### URL Requests
The URL request simply sends the user-provided URL to the Transcript API, receives a response, and waits a particular amount of time for the relevant database insertions to finish. The response provided by the API contains a field that is used to filter a search request, when present.

### Search Requests
The search request serves to search the transcripts of the appropriate videos for the phrase in question. If this request was preceded by a URL request, the search is narrowed to only the videos relevant to that URL; otherwise, the entire database is searched. The results of this request go through rudimentary parsing before being displayed to the user (described in the next section).

# Results
The search results are populated into a *card* view, separating distinct videos from each other. Each card contains the thumbnail, title, and uploader of the video and can be clicked to activate the *hits* view. Via the hits view, the user sees all matches of their searched query, accompanied by a snippet of context and the timestamped link to that moment in the video. All of this data comes directly from the API, and only minor parsing is needed for things like timestamping links and making sure titles are of reasonable length.

For instance, searching for "Python" will give a card view that looks like this:

![Card View](https://github.com/Script-Search/frontend/assets/142958013/c9025bbf-a344-4e51-8300-5184283be858)

Clicking on a video will bring up an in-browser window that looks like this:

![Hits View](https://github.com/Script-Search/frontend/assets/142958013/d3e7d3a5-cefa-4d2f-8806-9eb49352dd39)


# Additional Features
### Error Handling & Validation
To make our searching feasible, we decided on limitations on word and character lengths for the query, and also opted to ban certain common words and ignore special characters. If the user enters a query breaking any of these rules, a message is displayed on-screen, such as in the following examples:

Entering a search query like "the quick brown fox jumps over the lazy dog" (longer than 5 words) results in the following:

![Word Limit](https://github.com/Script-Search/frontend/assets/142958013/525d0917-75cd-4c51-b13c-a3f74942ded4)

Entering a search query like "the" (too common of a word) results in the following:

![Common Word](https://github.com/Script-Search/frontend/assets/142958013/81405a9d-2715-4c63-8cf9-955744a1934f)

In addition, any errors returned by the backend are handled similarly.

Entering a URL like "www.google.com" results in the following:

![Invalid URL](https://github.com/Script-Search/frontend/assets/142958013/6d075ad9-9193-418b-ba77-70deba8718ec)

### Caching
To improve usability, we implement a simple in-memory cache to store the five most recent URL requests. This is done by simply storing the URLs and the respective response given by the API (which should be fairly small).

When the user enters a query with the same URL, we skip the URL request step entirely, cutting out an extra API request and (more importantly) 10-15 seconds of waiting.

**NOTE:** *This cache is stored client-side, in the script's memory rather than the browser's local storage. As a result, refreshing the page causes the cache to empty, and URL requests will have to be completed at least once more before being cached.*