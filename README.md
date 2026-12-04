# Movies Back-End

The Node.js back-end API for the [FlickPix movies app](https://github.com/oussama-alaoui/movies_app).

> Structure note: the code currently lives in a single `backend/` folder, with one file per operation. Endpoint list is taken from the actual filenames in `backend/`.

## Endpoints (from `backend/`)

| File | Purpose |
|---|---|
| `get_all_movies.js` | List all movies |
| `get_movie.js` | Get a single movie |
| `get_movie_byName.js` | Search a movie by name |
| `get_videos_link.js` | Get video/streaming links for a movie |

## Getting started

```bash
cd backend
npm install   # if a package.json is present locally
```

## ⚠️ Known cleanup follow-ups

- `node_modules/` is committed inside `backend/` — it is now covered by `.gitignore`, but removing it from history is a local follow-up (`git filter-repo`).
- There is no root `package.json` yet — adding one at the repo root would make the project runnable in one step.

## License

MIT — see [LICENSE](LICENSE).
