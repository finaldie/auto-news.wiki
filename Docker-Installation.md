## Preparison
* [Required] [Docker](https://www.docker.com/)
* [Required] [Notion Token](https://www.notion.so/my-integrations)
* [Required] [OpenAI API KEY](https://openai.com/blog/openai-api)
* [Optional] [Google API KEY](https://makersuite.google.com/app/apikey)
* [Optional] [Notion Web Clipper](https://chrome.google.com/webstore/detail/notion-web-clipper/knheggckgoiihginacbkhaalnibhilkk) Highly Recommended! 
* [Optional] [Reddit Tokens](https://www.reddit.com/prefs/apps)
* [Optional] [Twitter Developer Tokens](https://developer.twitter.com/en), **Paid Account Only**

## [UI] Create Notion Entry Page

Go to [Notion](https://www.notion.so/), create a page as the main entry (For example `Readings` page), and enable Notion `Integration` for this page

## [Backend] Create Environment File
Checkout the repo and copy `.env.template` to `build/.env`, then fill up the environment vars:
* `NOTION_TOKEN`
* `NOTION_ENTRY_PAGE_ID`
* `OPENAI_API_KEY`
* [Optional] `REDDIT_CLIENT_ID` and `REDDIT_CLIENT_SECRET`
* [Optional] Vars with `TWITTER_` prefix

## [Backend] Build Services
Notes: All below `make` command are executed in the root of the `auto-news` source code folder.

```bash
make deps && make build && make deploy && make init
```

## [Backend] Start Services
```bash
make start
```

Now, the services are up and running, it will pull sources every hour.

## [UI] Set up Notion Tweet/RSS/Reddit list

Go to the Notion entry page we created before, and we will see the following folder structure has been created automatically:
```bash
Readings
├── Inbox
│   ├── Inbox - Article
│   └── Inbox - YouTube
│   └── Inbox - Journal
├── Index
│   ├── Index - Inbox
│   ├── Index - ToRead
│   ├── RSS_List
│   └── Tweet_List
│   └── Reddit_List
└── ToRead
    └── ToRead
```

- Go to `RSS_List` page, and fill in the RSS name and URL
- Go to `Reddit_List` page, and fill the subreddit names
- Go to `Tweet_List` page, and fill in the Tweet screen names (Tips: **Paid Account Only**)

## [UI] Set up Notion database views
Go to Notion `ToRead` database page, all the data will flow into this database later on, create the database views for different sources to help us organize flows easier. E.g. Tweets, Articles, YouTube, RSS, etc

Now, enjoy and have fun.


## Operations
### [Monitoring] Control Panel
For troubleshooting, we can use the URLs below to access the services and check the logs and data

| Service | Role            | Panel URL             |
| ---     | ---             | ---                   |
| Airflow | Orchestration   | http://localhost:8080 |
| Milvus  | Vector Database | http://localhost:9100 |
| Adminer | DB accessor     | http://localhost:8070 |

### Stop/Restart Services
In case we want, apply the following commands from the codebase folder.

```bash
# stop
make stop

# restart
make stop && make start
```

### Redeploy `.env` and DAGs
```bash
make stop && make init && make start
```

### Upgrade to the latest code
```bash
make upgrade && make stop && make init && make start
```

### Rebuild Docker Images
```bash
make stop && make build && make init && make start
```