# skunkads-data

SkunkAds' Data

## Promoting Advertisement
- Adhere to [SkunkAds' Guidelines](https://skunkplatform.netlify.app/ads/guidelines)
- Submit a Pull Request or an Issue

## Information
All advertisements are stored in `ads.json`.

### Schema
```json
[
  {
    "image_url": [
      "[https://picsum.photos/id/237/600/400](https://picsum.photos/id/237/600/400)",
      "[https://picsum.photos/id/238/600/400](https://picsum.photos/id/238/600/400)"
    ],
    "title": "Example",
    "page_url": "[https://example.com](https://example.com)"
  },
  {
    "image_url": "[https://placehold.co/600x400/181b20/38bdf8?text=Banner+Ad+2](https://placehold.co/600x400/181b20/38bdf8?text=Banner+Ad+2)",
    "title": "Second Example",
    "page_url": "[https://example.com/2](https://example.com/2)"
  }
]

```

### Fields

| Field | Type | Description |
| --- | --- | --- |
| `image_url` | `string | string[]` | Direct, permanent URL (or array of URLs) to the ad image |
| `title` | `string` | Short title or label for the advertisement |
| `page_url` | `string` | Destination URL when the ad is clicked |

```
