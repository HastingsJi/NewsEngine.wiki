The Data pipeline first asks <a href="https://newsapi.org/">News API</a>  for news sources. 

The News Monitor receives the API results and uses the news titles to remove the duplicated news. Each title is mapped to a specific hash code stored in Redis. Hashcode and Redis are introduced here to reduce the memory use and facilitate the process speed. Then the processed data is transmitted to rabbit message queue. 

The Web Scraper gets the message from the message queue and scrapes the content of the news from the original news URL. The package <a href="https://github.com/codelucas/newspaper">Newspaper3k</a> is used here for article scraping & curation. Once the content is collected. The web scraper adds the text to the news object and sends the object to another rabbit message queue. 

The News Deduper gets the message from the message queue and compares the incoming news with the stored news in the database. TF-IDF is used here to compare the similarity between two articles. If the similarity is lower than the threshold, the incoming news will be stored in the database. 

