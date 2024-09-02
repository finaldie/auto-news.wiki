## Preparison
* [Required] [Docker](https://www.docker.com/)
* [Required] [Notion Token](https://www.notion.so/my-integrations)
* [Optional] [OpenAI API KEY](https://openai.com/blog/openai-api)
* [Optional] [Google API KEY](https://makersuite.google.com/app/apikey)
* [Optional] [Ollama](https://ollama.com/) service (Open source models)
* [Optional] [Notion Web Clipper](https://chrome.google.com/webstore/detail/notion-web-clipper/knheggckgoiihginacbkhaalnibhilkk) Highly Recommended! 
* [Optional] [Reddit Tokens](https://www.reddit.com/prefs/apps)
* [Optional] [Twitter Developer Tokens](https://developer.twitter.com/en), **Paid Account Only**


## [UI] Create Notion Entry Page

After creating the [Notion Token](https://www.notion.so/my-integrations), go to [Notion](https://www.notion.so/), create a page as the main entry (For example `Readings` page), and enable Notion `Integration` for this page

![image](https://github.com/finaldie/auto-news/assets/1088543/8c09bac2-a292-4151-8d6d-9cf7156806c9)

## [Backend] Create Environment File
Checkout the repo and copy `.env.template` to `build/.env`, then fill up the environment vars:
* `NOTION_TOKEN`
* `NOTION_ENTRY_PAGE_ID`
* `OPENAI_API_KEY`
* [Optional] `REDDIT_CLIENT_ID` and `REDDIT_CLIENT_SECRET`
* [Optional] Vars with `TWITTER_` prefix

Double check `LLM_PROVIDER=xxx`, default is `openai`, we could switch to Google Gemini or Ollama, also fill the values accordingly, e.g.
* *LLM_PROVIDER=openai*:
  * OPENAI_API_KEY=sk-xxx
  * OPENAI_MODEL=gpt-3.5-turbo-0125
* *LLM_PROVIDER=google*:
  * GOOGLE_MODEL=gemini-1.5-flash-latest
  * GOOGLE_API_KEY=xxx
* *LLM_PROVIDER=ollama*
  * OLLAMA_MODEL=llama3
  * OLLAMA_URL=http://<ollama_hostname>:11434

Check `EMBEDDING_PROVIDER=xxx`, default is `openai`, we could switch to HuggingFace or Ollama as the provider, and also modify the `EMBEDDING_MODEL` accordingly (Tips: For Huggingface and Ollama, Make sure the embedding models are pre-downloaded and ready to use). e.g.
* *EMBEDDING_PROVIDER=openai*
  * EMBEDDING_MODEL=text-embedding-ada-002
* *EMBEDDING_PROVIDER=hf*
  * EMBEDDING_MODEL=all-MiniLM-L6-v2
* *EMBEDDING_PROVIDER=ollama*
  * EMBEDDING_MODEL=nomic-embed-text

**Notes:** Replace `<ollama_hostname>` with the actual Ollama service hostname, and make sure the node is accessible.

## [Backend] Deploy Services
Notes: All `make` commands below are executed at the root of the `auto-news` source code folder.

```bash
make deps && make deploy
```

## [Backend] Start Services
```bash
make start
```

Now that the services are running, it will pull sources every hour.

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
- Go to `Reddit_List` page, and fill in the subreddit names
- Go to `Tweet_List` page, and fill in the Tweet screen names (Tips: **Paid Account Only**)

<img src="https://github.com/user-attachments/assets/8a49b9af-c7e9-4592-afad-debb767f9ae9" width=600 />
<img src="https://github.com/user-attachments/assets/bf7f448d-234b-4d1f-b5be-5f958f915d01" width=600 />


## [UI] Set up Notion database views
Go to the Notion `ToRead` database page; all the data will flow into this database later on. Create the database views for different sources to help us organize flows more easily, E.g., Tweets, Articles, YouTube, RSS, etc. You may want to watch this [video](https://www.youtube.com/watch?v=hKFIyfAF4Z4&t=77s) to get an initial idea of how to define your personal database views that you customize yourself.

Now, enjoy and have fun.


## Operations
### [Monitoring] Control Panel
For troubleshooting, we can use the URLs below to access the services and check the logs and data.

| Service | Role            | Panel URL             |
| ---     | ---             | ---                   |
| Airflow | Orchestration   | http://localhost:8080 |
| Milvus  | Vector Database | http://localhost:9100 |
| Adminer | DB accessor     | http://localhost:8070 |

Go to `http://localhost:8080`, and use the default Airflow account and password `airflow` to log in (To change it, modify `_AIRFLOW_WWW_USER_USERNAME` and `_AIRFLOW_WWW_USER_PASSWORD:` in the `docker/docker-compose.yaml` file):

<img src="https://github.com/user-attachments/assets/de8880b0-12df-46fa-9291-7e29aeb05772" width=600 />

Go to `http://localhost:8070`, and use the below default account to sign in to the database accessor (To change it, modify `MYSQL__` env vars from `build/.env` file):

<img src="https://github.com/user-attachments/assets/2a76fc41-8d48-43c1-96fd-29300ab92c88" width=600 />

Go to `http://localhost:9100`, and click `Connect` button to log in to the Milvus vector database management UI

<img src="https://github.com/user-attachments/assets/ed0d24a5-41e1-4efd-b2d3-97598d538a11" width=600 />



### Stop/Restart Services
```bash
# Stop all services
make stop

# Restart all services
make stop && make start
```

### Redeploy `.env` and DAGs
Modify build/.env, then:

```bash
make stop && make deploy && make start
```

### Upgrade to the latest code
```bash
git pull && make stop && make deploy && make start
```

### Rebuild Docker Images
```bash
make stop && make build && make start
```