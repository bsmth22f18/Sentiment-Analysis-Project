Social Media Sentiment Analysis.

This repository contains my semester project on Twitter Sentiment Analysis, where I analyzed tweets to classify them as positive, negative, or neutral based on sentiment.

Introduction:
 In today's digital age, social media has become a powerful platform for expressing opinions and emotions. Analyzing social media sentiment can provide valuable insights into public opinion, brand perception, and market trends. This project aims to collect tweets or social media posts using an API, perform sentiment analysis using a sentiment analysis library, store and analyze the sentiment scores using pandas, and create visualizations to understand the overall sentiment trends.

Objectives:
The main objective of this project is to develop a sentiment analysis system that collects social media posts through an API, analyzes their sentiment using a sentiment analysis library, stores the sentiment scores in a pandas DataFrame, and creates visualizations to gain insights into the overall sentiment trends. The project aims to provide a comprehensive analysis of public sentiment on a particular topic or brand on social media platforms.

Methodology:
1. Data Collection:
   - Utilize and use an appropriate API (e.g., Tweepy API) to collect a large volume of social media posts related to the desired topic .
2. Sentiment Analysis:
   - Choose a sentiment analysis library (e.g.  TextBlob, Scikit-learn) to perform sentiment analysis on the collected social media posts.
   - Preprocess the text data by removing stopwords, special characters, and performing tokenization.
   - Apply the sentiment analysis library to assign sentiment scores (positive, negative, neutral) to each post.
  
3. Data Storage and Analysis:
   - Use the pandas library to store the sentiment scores in a DataFrame.
   - Calculate aggregate sentiment metrics (e.g. percentage sentiment score) to gauge the overall sentiment.

4. Visualization:
   - Utilize data visualization libraries (e.g., Matplotlib) to create informative visualizations.
   - Generate  bar graphs, pie charts to illustrate the sentiment trends over time or other relevant dimensions.
   - Create word clouds to showcase frequently occurring positive or negative keywords associated with the topic or brand.

Libraries that we used:
	Tweepy
	Text-blob
	Pandas
	Numpy
	CountVectorizer (Scikit-learn)
	Matplotlib
	Wordcloud



Proposed Features:
1. A Python script that collects social media posts using an API, performs sentiment analysis, and stores sentiment scores in a pandas DataFrame.
2. Visualizations depicting sentiment trends and patterns using appropriate data visualization libraries.
3. A report summarizing the sentiment analysis results.
4. A presentation highlighting the key findings and recommendations.
5.Stored data and saved to a local CSV file.

Conclusion:
The proposed project aims to analyze social media sentiment by collecting tweets or social media posts, performing sentiment analysis, and visualizing the sentiment trends. By leveraging APIs, sentiment analysis libraries, and data manipulation tools like pandas, this project will provide a comprehensive sentiment analysis solution.

