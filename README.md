<a name="overview"></a>
<img src="docs/readme-hero.svg" width="100%" alt="Rehan · Portfolio and API · React · FastAPI · MongoDB">

<p align="center"><a href="https://sahil-ali-java-portfolio.compassionatehorn32.chatgpt.site"><strong>Portfolio ↗</strong></a> &nbsp; ✦ &nbsp; <a href="https://www.linkedin.com/in/sahilansari0002/"><strong>LinkedIn ↗</strong></a></p>

**Rehan** · A React portfolio includes dedicated About, Projects and Contact routes. A separate FastAPI service exposes status records backed by MongoDB.

| Explore | What to look for |
| :--- | :--- |
| [`App.js`](frontend/src/App.js) | Review the page routes. |
| [`mockData.js`](frontend/src/data/mockData.js) | Inspect the sample content. |
| [`server.py`](backend/server.py) | Check the status endpoints and database configuration. |

## Run locally

Use Yarn Classic 1.22.22 for the frontend, as pinned in [package.json](frontend/package.json).

```sh
git clone https://github.com/sahilansari0002/rehan.git
cd rehan
cd frontend
yarn install --frozen-lockfile
yarn start
```

For the optional status API, open a second terminal in `backend`. Use a Python virtual environment, install `requirements.txt`, set `MONGO_URL` and `DB_NAME` for a local database and run `uvicorn server:app --reload`.

<a href="https://www.linkedin.com/in/sahilansari0002/"><img src="docs/readme-connect.svg" width="100%" alt="Connect with Sahil Ali on LinkedIn"></a>
