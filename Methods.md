The section discusses the methods applied in the analytic and computational aspects

# Twitter Data Pull
We have been looking for ways to extract tweets which did not fall inside our primary dataset from HumanityRoad. Twitter API can be used to retrieve old tweets if they fall inside a 7-10 day period. Searching for tweets older than that is not possible and there are very indirect ways of doing it in such a case. Instead, what can be done is to use a script to parse tweets that are searchable using the Twitter search from the web browser. By using specific keywords, one can narrow down time, location, and add other filters. This can be done by the following the link [here].(https://twitter.com/search-advanced?lang=en)

A script to download tweets in such a manner already exists and has been used to acquire data for our analysis and is made available by Jefferson Henrique over [here.](https://github.com/Jefferson-Henrique/GetOldTweets-python)

After downloading the files associated in GetOldTweets-python, do the following:
> import sys

> sys.path.append('C:..../GetOldTweets-python-master') #add the downloaded directory 

> import got3 #import module for Python3

> tweetCriteria = got3.manager.TweetCriteria().setQuerySearch('near:"Kathmandu" within:400mi').setSince("2015-04-> 11").setUntil("2015-05-09")

This will download tweets around Kathmandu in a 400mile radius in the one month period around the earthquake.
Next, we store this tweets in a Pandas database as follows

>T_id=[(i.id,i.permalink,i.username,i.text,i.date,i.retweets,i.favorites,i.mentions,i.hashtags,i.geo) for i in got3.manager.TweetManager.getTweets(tweetCriteria)]

>import pandas as pd

>df = pd.DataFrame(T_id,columns=['TweetId','permalink','Username','Text','Date','Retweets','Favorites','Mentions','Hashtags','Geo'])


Using this script allowed us to get roughly 33,0000 tweets geotagged in Nepal at a time interval that was around two weeks before and after the earthquake. This is a significantly larger subset than the 4000 Nepal geotagged tweets we extracted from the database made available to us by HumanityRoad. In addition, we also have obtained the data belonging to a timeframe earlier than the earthquake which was not the case.

These tweets were obtained from about 3000 users. While this database may not have 100% of tweets that fall within parameters; sometimes not all tweets show up in search; this still would be the most comprehensive dataset we can obtain under our present capacity and limitations. 

A larger set of tweets can be obtained by understanding that we could use the geotagged tweets to fetch non-geotagged tweets from the timeline of the users that were already captured in our database. While the location information is missing from such tweets, if we take the assumption that the users did not move around, we can consider such tweets for analysis. This assumption can be checked by looking at the variability in location of the users we captured in our tweets.
Thus, we pulled entire timelines from the users captured in the previous database stretching 2 weeks before and after the earthquake. ~260K tweets were obtained using this method.
