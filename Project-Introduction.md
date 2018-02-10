This project aims to collect news data from mainstream news websites. It is designed to be automated and distributed. After the data acquisition, the system should be able to further clean and visualize the data.

Typical Usage Scenario:
1. user sign up/ log in
2. type the keywords of interest in search bar
3. browse the content 
------------------------------------------------
1. user sign up/ log in
2. type the celebrity into the search bar
3. system return corresponding information about the celebrity eg. number of related news in a range of time, how many are positive news.

Possible Error Cases:
1. Database injection
2. Can't find related news

**Technical Stack**

Frontend: react

Backend: nodeJS, python

API: newsAPI 

Database: redis, mongodb

![](https://github.com/HastingsJi/JD_Project/blob/master/flowchat.png)

Future Work:

Apply bloom filter to dedupe

Use selenium to test frontend, coverage tool to test backend and database

Add user register, login function

De-couple and deploy different services to AWS.