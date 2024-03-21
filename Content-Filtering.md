Users can define the filtering threshold to tune whether they want to see:
* Either more content but may contain less relevant content
* Or less content but highly relevant content

# Reddit Filtering Threshold
For each category we defined in the Index-Reddit, we can tune the threshold from the environment file `build/.env`

```bash
# In build/.env
...
# Value Format: Category:threshold[,Category2:threshold2,...]
REDDIT_FILTER_MIN_SCORES=Game:4.5,AI:5
```

After modification, restart the service:
```bash
make init && make stop && make deploy && make start
```

# Twitter Filtering Threshold (Requires Paid Account)
For each Tweet list we defined in the Index-Tweets, we can tune the threshold from the environment file `build/.env`

```bash
# In build/.env
...
# Value Format: ListName:threshold[,ListName2:threshold2,...]
TWITTER_FILTER_MIN_SCORES=Famous:4.5,AI:5
```

After modification, restart the service:
```bash
make init && make stop && make deploy && make start
```