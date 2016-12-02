The section discusses the methods applied in the analytic and computational aspects

# Twitter Data Pull
We have been looking for ways to extract tweets which did not fall inside our primary dataset from HumaityRoad. Twitter API cannot be used in a straightforward sense to dig tweets older than a week (or 10 days) and there are extremely indirect ways to do that which would take as much time as doing it manually. Instead, what we could do is use a script to parse tweets that are searchable using the Twitter search from the web browswer. Using some specific keywords allows you to search tweet by location and timeframe. This allowed me to get about 33,0000 geotagged tweets from Nepal two weeks before and two weeks after the earthquake.

You can try it yourself here: https://twitter.com/search-advanced?lang=en

This is a significantly larger subset than the 4000 Nepal geotagged tweets we extract from the database made available to us by HumanityRoad. In addition, we also have the before and after data now.

These tweets which I obtained were from about 3000 users. Recently, I have learnt that the tweets which are publicly searchable using Twitter may not be the complete set but they do constitute most of them. I also have a frequency table which shows that during the one month period, there is a spike on tweeting activity on the eve of the earthquake and it drops quite a lot thereafter. I cannot attach it to you right now because I am not in a place with good internet right now. 

Since this is still not a big enough sample size (users only occasionally tweet with geotagging on and the tweets captured are only the geotagged ones, we cannot confirm regular their tweeting activity ), we wanted to pull the timeline from each user we captured in our 33,000 database and gather how frequently they tweeted in general during that one month period and compare their tweeting activity before and after to get a more definitive account of the impact of the earthquake. We intended to use this to conduct further analysis. We could also run clustering on this database and see if the clusters look like the quakemap data.

Unfortunately, it seems that Twitter blocked me from obtaining tweets using this method after I obtained a 100,000 or more tweets from the first hundred or so users. I was not able to search tweets older than 10 days anymore. This blockade seemed to only go away in the last week so I want to run this script again and meter it so it does not hit the same problem again.

I have tried a couple of other ways to find factors that could indicate the strength or health of the communication network in Nepal but this is the one of the more concrete things I have done. Let me know if you have any questions.