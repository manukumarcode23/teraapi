# TeraBox API Conversion

This project is a Python-based conversion of the TeraBox Cloudflare Worker. It provides an API endpoint to process TeraBox sharing links and retrieve file/folder information using a rotating cookie pool.

## Features
- Python 3.11 with Flask (Async)
- Rotating cookie pool for load balancing
- Dynamic jsToken extraction
- Support for multiple TeraBox domains

## API Usage
- **Endpoint**: `/api/process`
- **Parameter**: `url` (The TeraBox sharing URL)
- **Example**: `GET /api/process?url=https://teraboxshare.com/s/17VZYpYUzNeVuqOJZMY_STw`
