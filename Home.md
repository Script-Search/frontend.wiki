# Introduction

With the exponential growth of online video platforms like YouTube, the accessibility and consumption of video content have surged dramatically. YouTube has an average of over 500 hours of video content uploaded every minute (GMI Blogger, 2021). Amidst this vast ocean of video data, the challenge of efficiently retrieving specific information within video content has become increasingly pressing.

Traditional methods of video search heavily rely on metadata and manually generated annotations. However, these approaches often fall short in accurately capturing the nuances and details present in video content. Keyword-based search, for instance, may overlook relevant information due to the limitations of metadata and the inability to account for context within the video.

This highlights the importance of accurately searching transcripts, as transcripts provide a textual representation of the spoken content within videos. Unlike metadata, transcripts offer a more comprehensive and detailed overview of the video's content, including dialogue, narration, and other spoken elements. By leveraging transcript data, it becomes possible to enhance the search experience by enabling users to locate specific information with greater accuracy and efficiency.

In light of these challenges and the growing demand for efficient video content retrieval and analysis, there is a compelling need for innovative tools and systems that leverage transcript data to offer a more accurate and comprehensive search experience for users.

## Case Scenarios
Alfred is an older man with memory issues. He is able to remember phrases from a YouTube video he’s watched somewhat recently, but he’s unable to remember the exact title and image of the video. To find it he’ll have to comb through the videos he’s watched before and narrow it down, but this would take too much time. It would help to have a search to speed up to queries.

Dhruv Patel is a legendary competitive programmer who watches a lot of videos going over code forces competitions. To prepare for an upcoming contest he wants to practice dynamic programming again. The codeforces videos that often appear only have the competition name and problem letters (CodeForces Round 921 Div 2. A B C D E), so it is difficult to see what approach was used. It would be nice if he had another filter to see what phrases were used in videos.

David Nguyen is trying to get better at the English language. He often watches YouTube videos to try and get the right pronunciation of certain words, but he would like to view a variety of speakers to see if he’s truly saying it correctly. It would help if he could search in other videos to see how words/phrases are pronounced to speed up his learning process.

## Goals and Constraints
Goals while creating this app is optimizing search performance, balancing speed and accuracy of search queries. Additionally, searches should be flexible, returning results despite potential user misspellings or partially correct phrases. Ideally, to provide the most functionality, searching should include on-the-fly searching from user provided URL(s) OR word/phrase search YouTube wide. Matched videos need some way of sorting, filtering, and ranking.

One constraint of this project is that it needs to be designed, implemented, and evaluated in a single 15-week semester. During the implementation phase we may need to pivot away from ideas as we run into issues, and during evaluation we may realize we need to scrap entire features entirely. Some other issues related to the cloud architecture include the scalability required to store large volumes of transcript data, along with the cloud services cost tradeoffs. Finally, we’ll need to work around the YouTube API, dealing with potential throttling that may occur from calling routes in short bursts.

## Solution Summary
Our solution is to store YouTube transcripts and create a website allowing users to search the stored transcripts. In addition, we plan to create a Google Chrome extension and a mobile application to work directly with the YouTube app. These will make it easy for anyone to use the application in a variety of ways. One of the existing challenges in implementing a system like this is efficiently storing transcripts, which we could solve by using Firebase or another service such as Typesense. Additionally we will allow users to add some filters to narrow the scope of the search.

## Evaluation Summary
To demonstrate the functionality of the system, speeches made by government officials or politicians that are made available on YouTube will be placed within the database. Testing will include comprehensive unit testing to ensure individual components work as intended, integration testing to verify the interaction between different modules, and user acceptance testing to evaluate the system's performance in real-world scenarios.
Additionally, usability will be evaluated through user studies conducted on individuals who are unfamiliar with the project. These studies will provide valuable insights into how easily understood and navigable the system is from an outside perspective. This comprehensive approach to testing and evaluation will ensure that the system meets both functional requirements and user expectations.