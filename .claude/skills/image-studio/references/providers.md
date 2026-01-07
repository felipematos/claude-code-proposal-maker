# Image Search Providers

Complete documentation for stock image search providers.

---

## Pexels

**Website:** https://www.pexels.com
**API Docs:** https://www.pexels.com/api/documentation
**Pricing:** Free (200 requests/hour)

### Getting API Key

1. Create account at https://www.pexels.com/join
2. Go to https://www.pexels.com/api/new
3. Fill application details
4. Copy API key

### API Reference

**Base URL:** `https://api.pexels.com/v1`

**Authentication:**
```
Authorization: {PEXELS_API_KEY}
```

**Search Photos:**
```http
GET /search
Parameters:
  - query (required): Search term
  - orientation: landscape, portrait, square
  - size: large, medium, small
  - color: red, orange, yellow, green, turquoise, blue, violet, pink, brown, black, gray, white
  - locale: en-US, pt-BR, es, de, fr, it, ja, ko, pl, ru, sv, id, tr, vi, cs, nl
  - page: Page number (default: 1)
  - per_page: Results per page (default: 15, max: 80)
```

**Response Example:**
```json
{
  "total_results": 10000,
  "page": 1,
  "per_page": 15,
  "photos": [
    {
      "id": 2014422,
      "width": 3024,
      "height": 3024,
      "url": "https://www.pexels.com/photo/...",
      "photographer": "John Doe",
      "photographer_url": "https://www.pexels.com/@johndoe",
      "photographer_id": 1234,
      "src": {
        "original": "https://images.pexels.com/photos/.../original.jpeg",
        "large2x": "https://images.pexels.com/photos/.../large2x.jpeg",
        "large": "https://images.pexels.com/photos/.../large.jpeg",
        "medium": "https://images.pexels.com/photos/.../medium.jpeg",
        "small": "https://images.pexels.com/photos/.../small.jpeg",
        "portrait": "https://images.pexels.com/photos/.../portrait.jpeg",
        "landscape": "https://images.pexels.com/photos/.../landscape.jpeg",
        "tiny": "https://images.pexels.com/photos/.../tiny.jpeg"
      },
      "alt": "Photo description"
    }
  ]
}
```

**Get Curated Photos:**
```http
GET /curated
Parameters:
  - page: Page number
  - per_page: Results per page
```

**Get Specific Photo:**
```http
GET /photos/{id}
```

### License

- Free for commercial and personal use
- No attribution required (but appreciated)
- Cannot sell unmodified copies
- Cannot imply endorsement by Pexels or photographers

---

## Unsplash

**Website:** https://unsplash.com
**API Docs:** https://unsplash.com/documentation
**Pricing:** Free (50 requests/hour demo, unlimited production)

### Getting API Key

1. Create account at https://unsplash.com/join
2. Go to https://unsplash.com/oauth/applications
3. Create new application
4. Accept API guidelines
5. Copy Access Key

### API Reference

**Base URL:** `https://api.unsplash.com`

**Authentication:**
```
Authorization: Client-ID {UNSPLASH_ACCESS_KEY}
```

**Search Photos:**
```http
GET /search/photos
Parameters:
  - query (required): Search term
  - page: Page number (default: 1)
  - per_page: Results per page (default: 10, max: 30)
  - order_by: relevant, latest (default: relevant)
  - collections: Collection IDs to filter
  - content_filter: low, high (default: low)
  - color: black_and_white, black, white, yellow, orange, red, purple, magenta, green, teal, blue
  - orientation: landscape, portrait, squarish
```

**Response Example:**
```json
{
  "total": 10000,
  "total_pages": 1000,
  "results": [
    {
      "id": "abc123",
      "width": 4000,
      "height": 3000,
      "color": "#60544D",
      "blur_hash": "LEHLk~WB01of~qIUaJa#~pMxayNG",
      "description": "Photo description",
      "alt_description": "Alt text",
      "urls": {
        "raw": "https://images.unsplash.com/photo-xxx",
        "full": "https://images.unsplash.com/photo-xxx?q=85&fm=jpg",
        "regular": "https://images.unsplash.com/photo-xxx?w=1080",
        "small": "https://images.unsplash.com/photo-xxx?w=400",
        "thumb": "https://images.unsplash.com/photo-xxx?w=200"
      },
      "links": {
        "self": "https://api.unsplash.com/photos/abc123",
        "html": "https://unsplash.com/photos/abc123",
        "download": "https://unsplash.com/photos/abc123/download",
        "download_location": "https://api.unsplash.com/photos/abc123/download"
      },
      "user": {
        "id": "user123",
        "username": "photographer",
        "name": "Photographer Name"
      }
    }
  ]
}
```

**Get Random Photo:**
```http
GET /photos/random
Parameters:
  - query: Search term
  - orientation: landscape, portrait, squarish
  - count: Number of photos (max: 30)
```

**Track Download (Required):**
```http
GET /photos/{id}/download
```
Note: Must call this endpoint when downloading to give photographers credit.

### License

- Free for commercial and personal use
- No attribution required
- Cannot sell unmodified copies
- Cannot compile photos for redistribution

---

## Pixabay

**Website:** https://pixabay.com
**API Docs:** https://pixabay.com/api/docs/
**Pricing:** Free (100 requests/minute)

### Getting API Key

1. Create account at https://pixabay.com/accounts/register/
2. Go to https://pixabay.com/api/docs/
3. Copy your API key from the documentation page

### API Reference

**Base URL:** `https://pixabay.com/api/`

**Authentication:** Via query parameter `key`

**Search Photos:**
```http
GET /
Parameters:
  - key (required): API key
  - q (required): Search term (URL encoded)
  - lang: Language code (default: en)
  - id: Specific image ID
  - image_type: all, photo, illustration, vector (default: all)
  - orientation: all, horizontal, vertical (default: all)
  - category: backgrounds, fashion, nature, science, education, feelings, health, people, religion, places, animals, industry, computer, food, sports, transportation, travel, buildings, business, music
  - min_width: Minimum width
  - min_height: Minimum height
  - colors: grayscale, transparent, red, orange, yellow, green, turquoise, blue, lilac, pink, white, gray, black, brown
  - editors_choice: true, false
  - safesearch: true, false (default: false)
  - order: popular, latest (default: popular)
  - page: Page number (default: 1)
  - per_page: Results per page (3-200, default: 20)
```

**Response Example:**
```json
{
  "total": 4692,
  "totalHits": 500,
  "hits": [
    {
      "id": 195893,
      "pageURL": "https://pixabay.com/photos/...",
      "type": "photo",
      "tags": "nature, landscape, mountain",
      "previewURL": "https://cdn.pixabay.com/photo/.../150.jpg",
      "previewWidth": 150,
      "previewHeight": 84,
      "webformatURL": "https://pixabay.com/get/.../640.jpg",
      "webformatWidth": 640,
      "webformatHeight": 360,
      "largeImageURL": "https://pixabay.com/get/.../1280.jpg",
      "imageWidth": 4000,
      "imageHeight": 2250,
      "imageSize": 4731420,
      "views": 7671,
      "downloads": 6439,
      "collections": 123,
      "likes": 1,
      "comments": 2,
      "user_id": 48777,
      "user": "username",
      "userImageURL": "https://cdn.pixabay.com/user/..."
    }
  ]
}
```

### Image URL Sizes

| Size | Description |
|------|-------------|
| `previewURL` | 150px wide thumbnail |
| `webformatURL` | 640px max dimension |
| `largeImageURL` | 1280px max dimension |
| `fullHDURL` | 1920px (requires API upgrade) |
| `imageURL` | Original (requires API upgrade) |

### License

- Free for commercial and personal use (Pixabay License)
- No attribution required
- Cannot sell unmodified copies
- Cannot redistribute on other stock platforms

---

## Provider Comparison

| Feature | Pexels | Unsplash | Pixabay |
|---------|--------|----------|---------|
| Free tier | 200/hour | 50/hour (demo) | 100/minute |
| Attribution | Appreciated | Not required | Not required |
| Commercial use | Yes | Yes | Yes |
| Image quality | High | Very high | Mixed |
| Content type | Photos only | Photos only | Photos, vectors, illustrations |
| API simplicity | Simple | Simple | Simple |
| Response speed | Fast | Fast | Fast |
| Search relevance | Good | Excellent | Good |
| Unique content | Good | Excellent | Large variety |

---

## Implementation Notes

### Rate Limiting

All providers have rate limits. Implement exponential backoff:

```python
import time

def search_with_retry(search_func, max_retries=3):
    for attempt in range(max_retries):
        try:
            return search_func()
        except RateLimitError:
            wait_time = 2 ** attempt
            time.sleep(wait_time)
    raise Exception("Max retries exceeded")
```

### Caching

Cache search results to reduce API calls:
- Cache key: `{provider}:{query}:{orientation}:{page}`
- TTL: 1 hour for search results
- Store in `.image-studio/cache/`

### Download Tracking

For Unsplash, always call the download endpoint when downloading:

```python
def download_unsplash(photo):
    # Track download (required by API terms)
    requests.get(photo['links']['download_location'],
                 headers={'Authorization': f'Client-ID {key}'})
    # Then download actual image
    return requests.get(photo['urls']['full']).content
```

### Error Handling

Common error codes:
- 401: Invalid API key
- 403: Rate limit exceeded or access denied
- 404: Resource not found
- 500: Server error (retry with backoff)
