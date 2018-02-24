This project aims to collect news data from mainstream news websites. It is designed to be automated and distributed. After the data acquisition, the system should be able to further clean and visualize the data. 

As user types in the keyword, the date range, the application searches the database and return the news with news image, title, and description. Besides, NewsEngine also generates two labels for each news, one is the news source, another one is the sentiment score, the higher the score is, the more positive the news is. Clicking the news card will open a new window which directs you to the news website where it gets published.  

### Typical Usage Scenario:
1. user sign up/ log in
2. type the keywords of interest in search bar
3. select the date range
4. browse the content and analysis results 


![Alt Text](https://github.com/HastingsJi/NewsEngine/blob/master/Docs/demo.gif)
##### Possible Error Cases:
1. Database injection
2. Can't find related news

### System Archtecture
![](https://github.com/HastingsJi/NewsEngine/blob/master/Docs/architecture.jpg)

The Frontend part uses react as the framework and redux to store data from the search bar, data picker, and news's analysis results.

The nodejs serves as a middleman to request API and receive the API response for the frontend to render. 

The python backend searches the database according to the API requests and returns the corresponding news. The NLP service analyzes the selected news and attache the analysis result to the news. 

Data pipeline aims to collect the news from various sources and store them into the database for further uses. 
