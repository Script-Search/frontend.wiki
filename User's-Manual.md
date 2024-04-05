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
The following is a list of video URL formats that will be accepted.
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
In order to perform a query, the user must type text into one or both of the provided text boxes. There are two specific searches that the user can perform:
1. If the user enters only a query, our entire database of videos will be searched for that query.

**Query:**

![onlyQuery](https://github.com/Script-Search/Frontend/assets/85811520/f92bbcdc-b46b-473d-9bc5-9506ed0d23d5)


**Results:**

![onlyQueryResults](https://github.com/Script-Search/Frontend/assets/85811520/3363fb86-7ab3-43f9-9945-b812c38c60c2)


***

2. If the user enters both a link and a query, the videos from the channel/playlist specified will be added to our database and searched for the user’s query.

**Query:**

![linkAndQuery](https://github.com/Script-Search/Frontend/assets/85811520/13522d72-2964-4721-9d02-f402fcded9c2)

**Results:**

![linkAndQueryResults](https://github.com/Script-Search/Frontend/assets/85811520/a4c6008a-e1bb-4b77-a911-2993f953db34)

As shown above, each of the cards displayed contains the thumbnail of the video, its title and its uploader.  

Once the user clicks on the card the following will be displayed:  
![modal](https://github.com/Script-Search/Frontend/assets/85811520/864e3cf3-26da-47ab-a6b4-7f3d95b3f98b)

This view shows a list of occurrences within the video where the search query appears. Each list item represents one occurrence of the query in the video. It consists of a timestamped YouTube link and a snippet from the transcript at that timestamp, with the queried word bolded. Clicking on a timestamped link will redirect the user directly to the video at that timestamp.

To close out of this menu, the user can press the "Close" button, click outside of the popup, or press the "Escape" key.

## Restrictions
* Our search ignores case, and queries are matched exactly with portions of the transcript. (i.e. entering the query **the quick brown fox** will search for **the** followed by **quick** followed by **brown** followed by **fox**.) This ensures that phrase order is preserved.
* When providing a channel or playlist link, it must be a direct YouTube link (i.e. 'youtube.com' or 'youtu.be', NOT tinyurls or shortened links).
* We only search the 250 most recent videos in the link provided, and our search will return at most 250 results.
* Only English language transcripts are searched by our application.
* Queries must be 5 words or less and shorter than 75 characters as too many words or characters would cause the search algorithm to slow dramatically.
* Searching common words such as 'the' or 'a' is not allowed.
* Special characters in a query will be ignored except for apostrophes (') and the plus symbol (+) will be converted to the word 'plus' if provided in a query.