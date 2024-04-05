Backend is split between two parts:
- Scraping and indexing YouTube videos and transcript
- Searching through transcripts

To accomplish this, we use a centralized API that routes requests from the frontend.
This way, we are able to distinguish between these two cases properly and support both functionality seamlessly.
This centralized API uses Python and uses a modified version of YT-DLP that enables faster meta-data extraction of videos so that their ids can be piped for potential scraping.

# Scraping

## Transcript API
When a user enters a URL in the frontend (video, playlist, channel), it kickstarts the scraping pipeline within the backend.
The `transcript-api` first determines the relevant info to gather from the URL, either extracting the id from the video or decomposing the playlist/channel videos to create a list of video ids.
Once this is gathered, `transcript-api` pushes the entire list to a Pub/Sub topic and returns a response to the user immediately.

## Cache Checking
Another Cloud Function is triggered to read from the Pub/Sub topic in order to decouple the cache checking *for now*.
Golang is used within this part as the client libraries support more endpoints, allowing us to check multiple ids in just one query AND also allows us to merely check for id existence, saving on precious memory. 

For the ids not present in our Firestore database (which acts like our cache), it pushes lists to another Pub/Sub topic for another cloud function.
During this step, we implement client-side batching to reduce the overall network bandwidth of our system and also to leverage bulk upsert endpoints later down the line.
This client-side batching takes an overall list and splits it into batch lengths of `BATCH_SIZE` to publish to the topic.

In the future, this step could be combined with the transcript-api again as we leverage the firestore's REST API route better.

## YT-URL-Consumer
This Cloud Function is triggered from the Pub/Sub topic from the above in order to be completely decoupled and asynchronous.
This function leverages Golang's concurrency with goroutines in order to spin up lightweight threads that will handle the abundant I/O bound tasks.
For each video id, we must make a request to get some metadata information about the video (using Innertube API).
Then, after retrieving this information we can extract the transcript link and make a request to this.
Finally, we process and sanitize the responses from both requests in order to build out a more readable data schema for our Typesense database.
The results of each batch are published to a final Pub/Sub topic that handles the database syncing.

## Upserting To Databases
Two separate Cloud Functions are triggered from a Pub/Sub topic in this step, each of them handling different database upsertions.
This is to increase the overall fault-tolerance of the system and keep both components decoupled.
Both of the Cloud Functions preprocess the incoming data minimally before using their respective client library (Firestore or Typesense) in order to do a bulk upsert, saving more cpu and network bandwidth instead of one at a time.
This syncs both databases essentially in parallel and prepopulates the results in the database before searching occurs.

**As of writing this in 4/5/2024, this entire process takes ~6-7 seconds for 250 videos**

# Searching
The searching algorithm relies heavily upon [Typesense](https://typesense.org/) as the basis.  
The system is structured with the following components:
- Typesense Client: Responsible for initialization and communication with the Typesense API.
- Search Typesense: Executes search queries and processes search results.
- Find Indexes: Identifies indexes of words or phrases within transcript data.
- Mark Word: Marks occurrences of words within sentences using `<mark>` tags.
- Initialization Functions: Initializes the Typesense client and ensures readiness for search operations.

## Individual Components
1. Typesense Client Initialization  
The `init_typesense()` function initializes the Typesense client with the necessary connection parameters, such as the host URL, port, and API key.
It ensures that the client is created only once and is ready for subsequent operations.

2. Search Operation  
The `search_typesense()` function executes search queries on the transcript data stored in Typesense.
It constructs the search query based on provided parameters and retrieves search results.

3. Find Indexes  
The `find_indexes()` function identifies the indexes of specific words or phrases within the transcript data.
It distinguishes between single-word queries and multi-word queries and employs different strategies for each.

4. Mark Word  
The `mark_word()` function marks occurrences of a word within a sentence by wrapping them in `<mark>` tags.
It employs regular expressions with word boundaries to find and replace occurrences, ensuring case insensitivity.