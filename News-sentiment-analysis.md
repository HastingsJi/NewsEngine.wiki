In this part, the python script first accepts the news text as input. Then it uses the regular expression to find the sentence contain the keyword the user inputs in the search bar. NLTK is used here to parse the paragraphs into sentences. 

Once the interesting set of sentences is found. The <a href="https://github.com/cjhutto/vaderSentiment">vaderSentiment </a>   is used to analyze the sentiment of the sentence. It would generate a compound score which indicates the sentiments of the sentence. 

Combing the scores of the sentences, we can get an overall score of the article towards the keyword. The score is attached to the news object and sent to the frontend using RPC API. 