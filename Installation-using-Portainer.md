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

First of all, go to [Notion](https://www.notion.so/), create a page as the main entry (For example `Readings` page), and enable Notion `Integration` for this page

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

**Notes:** Replace `<ollama_hostname>` with the actual Ollama service hostname, and make sure the node is accessible.

Once finished, we will have a ready to go environment file at `build/.env` in the root of the auto-news.

## Install as Portainer Stack
Open Portainer page, left panel go to `Stack` -> `Add Stack`

![image](https://github.com/finaldie/auto-news/assets/1088543/7be9aa05-a219-4d93-a86b-410c46a44014)

Assign a Stack name, then Upload `docker compose` file and `.env` file:

![image](https://github.com/finaldie/auto-news/assets/1088543/2747a355-b0b2-4dd9-b20e-9633e2af736e)

* [docker compose file](https://github.com/finaldie/auto-news/blob/main/docker/portainer/docker-compose.yaml)
* Environment file: `build/.env` (created in the previous step)

Last, click `Deploy the stack` button to deploy:
![image](https://github.com/finaldie/auto-news/assets/1088543/225fee3b-593f-4c04-9029-10c537424a37)

The services will be all ready in a few minutes.

![image](https://github.com/finaldie/auto-news/assets/1088543/b89d6aa3-7fdb-4554-9dc4-a7aafdb3c226)

And go back to Notion main entry page, we will see the following sub-pages are created:

![image](https://github.com/finaldie/auto-news/assets/1088543/e6aea636-1a26-4d53-843f-a842c9100074)

## Post Setup
- [Setup RSS/Reddit list](https://github.com/finaldie/auto-news/wiki/Docker-Installation#ui-set-up-notion-tweetrssreddit-list)
- [Setup Notion Database Views](https://github.com/finaldie/auto-news/wiki/Docker-Installation#ui-set-up-notion-database-views)

Open the `ToRead` page, Enjoy and have fun :)