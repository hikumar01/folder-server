# Folder Server

Drag-and-drop file and folder uploads over your LAN: a small Flask server that streams files up to 10GB
to disk, with duplicate detection and rename/replace/merge/skip conflict handling.

## Requirements

- Python 3.9+ (Flask 3.1)

## Setup (First Time)

```bash
# Install dependencies
pip3 install -r requirements.txt

# Or use virtual environment (recommended)
python3 -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

## Run Server

```bash
./run.sh
```

Or manually:
```bash
python3 server.py
```

Open `http://localhost:8080` here, or the LAN address printed at startup on another device.
Files are saved to `uploads/` next to `server.py`, whatever directory you start it from.

> **Security:** there is no authentication. The server listens on all interfaces (`0.0.0.0`),
> so anyone on the network can upload files and list `uploads/`. Use it only on a trusted
> network. It runs on Flask's development server, which is fine for personal use but not
> meant for the internet.

## Features

- Drag & drop file and folder upload
- Streams uploads to disk in 8KB chunks (memory efficient)
- Handles files up to 10GB
- Duplicate detection: identical files are skipped
- Conflict handling: rename (`file (1).txt`), replace, merge folders or skip
- 5 concurrent uploads

## Configuration

Edit `server.py`:
```python
PORT = 8080                    # Server port
MAX_FILE_SIZE = 10 * 1024**3   # 10GB max
UPLOAD_DIR = os.path.join(BASE_DIR, "uploads")  # Upload location
```

## Browser Support

Folder drag & drop uses `webkitGetAsEntry`, available in current Chrome, Edge, Firefox and Safari.
Browsers without it fall back to single-file upload.

## API

### Upload File
```bash
curl -X POST -F "file=@myfile.txt" -F "path=docs/myfile.txt" -F "strategy=rename" http://localhost:8080/
```
`path` is the destination inside `uploads/` (defaults to the file name). `strategy` is used when
the file already exists: `rename` (default), `replace`, `merge` or `skip`.

### Check for Conflicts
```bash
curl -X POST -H "Content-Type: application/json" -d '{"paths": ["docs/myfile.txt"]}' http://localhost:8080/check-file-conflicts
```

### List Files
```bash
curl http://localhost:8080/list
```

## Troubleshooting

**Flask or dependencies not installed:**
```bash
pip install -r requirements.txt
```

**Port 8080 busy:**
```bash
lsof -ti:8080 | xargs kill -9
```

**Permission denied:**
```bash
python3 -m venv venv && source venv/bin/activate && pip install -r requirements.txt
```

## Architecture

Single Flask app (`server.py`) serving one page (`index.html`). Only `index.html` and `favicon.png`
are served as static files. Each upload is streamed in 8KB chunks to `tmp/<uuid>.tmp`, then moved
into `uploads/`, so memory use does not grow with file size and partial uploads never appear there.

## License

Open source - use as you wish.
