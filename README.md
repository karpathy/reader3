# reader 3

![reader3](reader3.png)

A lightweight, self-hosted EPUB reader that lets you read through EPUB books one chapter at a time. This makes it very easy to copy paste the contents of a chapter to an LLM, to read along. Basically - get epub books (e.g. [Project Gutenberg](https://www.gutenberg.org/) has many), open them up in this reader, copy paste text around to your favorite LLM, and read together and along.

This project was 90% vibe coded just to illustrate how one can very easily [read books together with LLMs](https://x.com/karpathy/status/1990577951671509438). I'm not going to support it in any way, it's provided here as is for other people's inspiration and I don't intend to improve it. Code is ephemeral now and libraries are over, ask your LLM to change it in whatever way you like.

## Usage

The project uses [uv](https://docs.astral.sh/uv/). So for example, download [Dracula EPUB3](https://www.gutenberg.org/ebooks/345) to this directory as `dracula.epub`, then:

```bash
uv run reader3.py dracula.epub
```

This creates the directory `dracula_data`, which registers the book to your local library. We can then run the server:

```bash
uv run server.py
```

And visit [localhost:8123](http://localhost:8123/) to see your current Library. You can easily add more books, or delete them from your library by deleting the folder. It's not supposed to be complicated or complex.

## Docker

Run the project fully in Docker. These commands assume you are in the repository root (where `Dockerfile` lives) and you have a host folder with your EPUBs.

- Build image:
  - `docker build -t reader3 .`

- Start server (maps host `./library` to container `/data` and serves on `8123`):
  - `docker run -d --name reader3 -p 8123:8123 -e BOOKS_DIR=/data -e PORT=8123 -v "$PWD/library":/data reader3`

- Register an EPUB (creates `<name>_data` next to the EPUB in your host `library` folder):
  - `docker run --rm -e BOOKS_DIR=/data -v "$PWD/library":/data reader3 uv run reader3.py /data/your-book.epub`

- Windows (PowerShell) path example with spaces:
  - `docker run --rm -e BOOKS_DIR=/data -v "C:\\Users\\<you>\\path\\library":/data reader3 uv run reader3.py "/data/Your Book.epub"`

- Open the app:
  - `http://localhost:8123`

### Using Docker Compose (optional)

If you prefer Compose, create a `docker-compose.yml` like below and run `docker compose up -d`:

```yaml
services:
  reader3:
    build:
      context: .
    ports:
      - "8123:8123"
    environment:
      - BOOKS_DIR=/data
      - PORT=8123
    volumes:
      - ./library:/data
```

- Register a book with Compose:
  - `docker compose run --rm reader3 uv run reader3.py "/data/Your Book.epub"`

Notes:
- The server scans `BOOKS_DIR` for folders ending in `_data` containing `book.pkl`.
- After registering, refresh the Library page to see the book.
- If you reprocess a book and cached content appears, restart the container or delete the old `<name>_data` folder and re-run registration.

## License

MIT