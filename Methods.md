The section discusses the methods applied in the analytic and computational aspects

# Twitter Data Pull
We have been looking for ways to extract tweets which did not fall inside our primary dataset from HumanityRoad. Twitter API cannot be used in a straightforward sense to dig tweets older than a week (or 10 days). Instead, what can be done is to use a script to parse tweets that are searchable using the Twitter search from the web browser. By using specific keywords, one can narrow down time, location, and add other filters. This can be done by the following the link [here].(https://twitter.com/search-advanced?lang=en)

A script to download tweets in such a manner already exists and has been used to acquire data for our analysis and is made available by Jefferson Henrique over [here.](https://github.com/Jefferson-Henrique/GetOldTweets-python)

Using this script allowed us to get roughly 33,0000 tweets geotagged in Nepal at a time interval that was around two weeks before and after the earthquake. This is a significantly larger subset than the 4000 Nepal geotagged tweets we extracted from the database made available to us by HumanityRoad. In addition, we also have obtained the data belonging to a timeframe earlier than the earthquake which was not the case.

These tweets were obtained from about 3000 users. While this database may not have 100% of tweets that fall within parameters; sometimes not all tweets show up in search; this still would be the most comprehensive dataset we can obtain under our present capacity and limitations. 


I also have a frequency table which shows that during the one month period, there is a spike on tweeting activity on the eve of the earthquake and it drops quite a lot thereafter. 

Since this is still not a big enough sample size (users only occasionally tweet with geotagging on and the tweets captured are only the geotagged ones, we cannot confirm regular their tweeting activity ), we wanted to pull the timeline from each user we captured in our 33,000 database and gather how frequently they tweeted in general during that one month period and compare their tweeting activity before and after to get a more definitive account of the impact of the earthquake. We intended to use this to conduct further analysis. We could also run clustering on this database and see if the clusters look like the quakemap data.

Unfortunately, it seems that Twitter blocked me from obtaining tweets using this method after I obtained a 100,000 or more tweets from the first hundred or so users. I was not able to search tweets older than 10 days anymore. This blockade seemed to only go away in the last week so I want to run this script again and meter it so it does not hit the same problem again.

I have tried a couple of other ways to find factors that could indicate the strength or health of the communication network in Nepal but this is the one of the more concrete things I have done. Let me know if you have any questions.