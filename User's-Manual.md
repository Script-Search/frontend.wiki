# The Homepage
When opening our homepage, the use should see the following at the center of the browser:  
![Home page](https://github.com/Script-Search/Frontend/assets/98334390/9dcb0b48-e304-483b-89eb-0417cee10aee)

There are two textboxes for user input:  
* The first textbox will hold the URL that the user provides.  
* The second textbox will hold the query the user wants to search for.

# Providing a URL
Supported types of URLs:
* Video Links
* Playlist Links
* Channel Links

When the user provides one of these links, the application will load the transcripts from these videos into its internal database.

## Restrictions
If the user provides an unsupported URL, the application will display an error message.  
This ensures that only searchable videos are present within the database.

### Valid Video URL Formats
The following is a list of video URL formats that will be accepted
```txt
https://www.youtube.com/watch?v=jNQXAC9IVRw&feature=featured
https://www.youtube.com/watch?v=jNQXAC9IVRw
http://www.youtube.com/watch?v=jNQXAC9IVRw
//www.youtube.com/watch?v=jNQXAC9IVRw
www.youtube.com/watch?v=jNQXAC9IVRw
https://youtube.com/watch?v=jNQXAC9IVRw
http://youtube.com/watch?v=jNQXAC9IVRw
//youtube.com/watch?v=jNQXAC9IVRw
youtube.com/watch?v=jNQXAC9IVRw
https://m.youtube.com/watch?v=jNQXAC9IVRw
http://m.youtube.com/watch?v=jNQXAC9IVRw
//m.youtube.com/watch?v=jNQXAC9IVRw
m.youtube.com/watch?v=jNQXAC9IVRw
https://www.youtube.com/v/jNQXAC9IVRw?fs=1&hl=en_US
http://www.youtube.com/v/jNQXAC9IVRw?fs=1&hl=en_US
//www.youtube.com/v/jNQXAC9IVRw?fs=1&hl=en_US
www.youtube.com/v/jNQXAC9IVRw?fs=1&hl=en_US
youtube.com/v/jNQXAC9IVRw?fs=1&hl=en_US
https://www.youtube.com/embed/jNQXAC9IVRw?autoplay=1
https://www.youtube.com/embed/jNQXAC9IVRw
http://www.youtube.com/embed/jNQXAC9IVRw
//www.youtube.com/embed/jNQXAC9IVRw
www.youtube.com/embed/jNQXAC9IVRw
https://youtube.com/embed/jNQXAC9IVRw
http://youtube.com/embed/jNQXAC9IVRw
//youtube.com/embed/jNQXAC9IVRw
youtube.com/embed/jNQXAC9IVRw
https://youtu.be/jNQXAC9IVRw?t=1
https://youtu.be/jNQXAC9IVRw
http://youtu.be/jNQXAC9IVRw
//youtu.be/jNQXAC9IVRw
youtu.be/jNQXAC9IVRw
```

### Valid Playlist URL Formats
```txt
https://www.youtube.com/playlist?list=PLBRObSmbZluRiGDWMKtOTJiLy3q0zIfd7
```

### Valid Channel URL Formats
```txt
https://www.youtube.com/@jawed
https://www.youtube.com/@jawed/videos
https://www.youtube.com/@jawed/featured
https://www.youtube.com/c/jawed
https://www.youtube.com/channel/UC4QobU6STFB0P71PMvOGN5A
```

# Performing a Query
Once the user performs a query the following would be displayed to the user:  
![Search Results](https://github.com/Script-Search/Frontend/assets/98334390/3bc85590-81f4-45a6-9ff9-d20145da4f09)
This query was performed with the search phrase of **python**.  
Each of the cards displayed will contain the thumbnail of the video, its title and its uploader.  

Once the user clicks on the card the following will be displayed:  
![Card](https://github.com/Script-Search/Frontend/assets/98334390/1555f1d7-ffe3-4bf0-aa71-9b2d298efbe4)  
This view shows a list of occurrences within the video where the search query appears.  
Each list item consists of a timestamp link and the snippet from the video.  
Clicking on a timestamp link will redirect the user directly to the timestamp indicated within the video.

## Restrictions
* Our search ignores case, and queries are matched exactly with portions of the transcript. (i.e. entering the query **the quick brown fox** will search for **the** followed by **quick** followed by **brown** followed by **fox**.) This ensures that phrase order is preserved.
* When providing a channel or playlist link, it must be a direct YouTube link (i.e. 'youtube.com' or 'youtu.be', NOT tinyurls or shortened links).
* We only search the 250 most recent videos in the link provided, and our search will return at most 250 results.
* Only English language transcripts are searched by our application.
* Queries must be 5 words or less and shorter than 75 characters as too many words or characters would cause the search algorithm to slow dramatically.
* Searching common words such as 'the' or 'a' is not allowed.
* Special characters in a query will be ignored except for apostrophes (') and the plus symbol (+) will be converted to the word 'plus' if provided in a query.