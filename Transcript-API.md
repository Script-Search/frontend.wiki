The transcript API is responsible for taking the user input, parsing the relevant data and interpreting search results for the front end to display to the user.

# The URL Input
This section will cover what the transcript API will do with this input textbox.  
![URL Input box](https://github.com/Script-Search/Frontend/assets/98334390/56414d9d-e3b3-4505-8241-238f9458edb7)

If the URL is a valid YouTube video link, the API will send this link to [Pub/Sub](https://github.com/Script-Search/Frontend/wiki/Pub-Sub).  
If the URL is a valid YouTube playlist link, the API will retrieve the first 250 videos from this playlist and send them all to [Pub/Sub](https://github.com/Script-Search/Frontend/wiki/Pub-Sub).  
If the URL is a valid YouTube channel link, the API will retrieve the first 250 videos from the channel and send them all to [Pub/Sub](https://github.com/Script-Search/Frontend/wiki/Pub-Sub).  
If the URL is not one of the three prior links the following error message will be displayed to the user:  
![Invalid URL](https://github.com/Script-Search/Frontend/assets/98334390/ab766683-8996-4994-9f47-22abdfb88ba9)

The user can provide just the URL with no query.  
In this case, the database will be populated as per the URL provided but no searches will be made.

# The Query Input
This section will cover what the transcript API will do with this input textbox.  
![Query Input box](https://github.com/Script-Search/Frontend/assets/98334390/4f2e62cb-b1ad-4744-8b48-d04ac2079e9d)

The API will use this query to search through our database using [Typesense](https://typesense.org/).  
The database consists of video transcript from the [Pub/Sub](https://github.com/Script-Search/Frontend/wiki/Pub-Sub).

The user is only allowed to search a phrase up to `LIMIT` words, this is to ensure that the searching can be done efficiently.  
If the user exceeds this limit, the following is displayed to the user:  
![Error](https://github.com/Script-Search/Frontend/assets/98334390/4db6f953-99db-47e0-9237-a23eb9d0912e)

# Filtered Results
If the user provides both a channel URL and search query, the results will be restricted to videos uploaded by that channel.  
For example, providing the channel [Jacksepticeye](https://www.youtube.com/@jacksepticeye) and the query `game` will result in:  
![Filtered result](https://github.com/Script-Search/Frontend/assets/98334390/3432f6ca-bda4-4e1e-8eba-f2c22b6bd305)

A similar thing will happen when the user provides both a playlist URL and search query.  
However the filtered results are videos present within the playlist.

Filtered results are also present with the user provides a video URL and a search query.