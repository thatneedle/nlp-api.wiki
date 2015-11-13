# NLP API for retail - Documentation.


ThatNeedle cloud based API an is accurate and fast natural language processing API for retail.
It takes in an unstructured text query and gives you neatly structured data (in json).
It is capable of recognizing thousands of popular brands, retail items, their attributes. 
The output is neatly categorized into a heirarchy.  It goes much deeper than the usual  NER (named entity recognition)/entity extraction, WSD (word sense disambiguation), categorization, tagging, classification etc. And no extra training or NLP niche knowledge is required.  

Deep learning NLP is just an API call away!

ThatNeedle NLP API can serve as an ideal cloud based tool for big data scientists, data architects, semantic search solution providers, realtime natural language processing, large scale NLP etc



You don't have to deal with setting up expensive backend for CNN, RNN , Hadoop etc. It is handled neatly and quickly in the cloud.
No configuration or training is required by developers. You can just make the http call and reap the benefits of clear NLP. This could be a potential alternative to Alchemy API or a substitute for similar text analysis API. It is designed to be a search query analysis layer that is lean and fast. (~10ms per average query).

##Getting Started with NLP API

1) Signup for the [NLP API](http://www.thatneedle.com/signup)    
2) Copy the key and start using the API.
  
  
You need to make a POST call to (http://thatneedle.com/thatneedle.com_nlpfilters) with the following 2 parameters:   
`        sentdata[a]=yourAPIkey  `  

`        sentdata[q]=Your Natural Language Query  `


##Examples
a) Command line access via curl:  
 
      curl -d 'sentdata[a]=yourAPIkey&sentdata[q]=Your Natural Language Query' http://thatneedle.com/thatneedle.com_nlpfilters

## Sample output  
The output of the natural language query is neatly organized into an appropriate hierarchy and formatted into a json string. For example:  the query "red phone with 2gb ram"

      {"item": "phone", "other_attr": ["red"], "ram": ["2 gb"]}  


##Authentication
Authenticate your account when using the API by including your secret API key in the request. You can find your API key in the developer dashboard. Do not share your secret API keys. 
