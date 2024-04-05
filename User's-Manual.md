# The Homepage
When opening our homepage, the use should see the following at the center of the browser:  
![Home page](https://github.com/Script-Search/Frontend/assets/98334390/36de7492-61f2-4c5d-970c-be5a23f7fedd)


There are two textboxes for user input.  
The first textbox will parse URL's that the user will provide.  
Currently the supported links are YouTube video, channel or playlist links.  
The second textbox will perform the query the user inputs.

# Providing a URL
As mentioned earlier, the supported URLs are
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
The User **_CANNOT_** search for more than **5** words at a time to ensure efficiency.  
Too many words would cause the search algorithm to slow dramatically.  
Additionally the search algorithm prioritizes that order of the words within the query.  
As an example is **the quick brown fox**.  
The search algorithm will search for **the** followed by **quick** followed by **brown** followed by **fox**.  
This ensures that phrase order is preserved.  