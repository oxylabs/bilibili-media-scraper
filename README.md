[![BiliBili Media Scraper](https://github.com/oxylabs/bilibili-media-scraper/blob/main/Bilibili-Media-Scraper-banner.png)](https://oxylabs.io/products/web-api/scrape?utm_source=github&utm_medium=referral&utm_content=bilibili-media-scraper&utm_campaign=banner&groupid=877)

<p align="left">
  <a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=bilibili-media-scraper&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%9A%80_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
  <a href="https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=bilibili-media-scraper&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%9A_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
  <a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=bilibili-media-scraper&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%8A_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
  <a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/%F0%9F%92%AC_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
  <a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/%E2%96%B6%EF%B8%8F_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>
</p>

# Web API BiliBili Media Scraper

- [What the Bilibili media scraper does](#what-the-bilibili-media-scraper-does)
- [How the Bilibili video downloader works with Web API](#how-the-bilibili-video-downloader-works-with-web-api)
- [Code example](#code-example)
- [Request parameters](#request-parameters)
- [Output samples](#output-samples)
- [How the scraper for Bilibili media differs from other media scrapers](#how-the-scraper-for-bilibili-media-differs-from-other-media-scrapers)
- [Practical use cases](#practical-use-cases)
- [Why choose Oxylabs](#why-choose-oxylabs)
- [FAQ](#faq)
- [Learn more](#learn-more)
- [Contact us](#contact-us)

## What the Bilibili media scraper does

This repository is a technical, developer-focused overview of the **scraper for Bilibili media** available through the Oxylabs [Web API](https://developers.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=bilibili-media-scraper&groupid=877). It explains what the Bilibili media scraper is, how requests and responses are shaped, when to use it, and how it differs from the other media scrapers in the same API.

In short, it is a **Bilibili video downloader** exposed as a REST endpoint: you send a Bilibili video URL, and the API downloads the video and uploads the file to your own cloud storage bucket. If you want to scrape Bilibili videos at scale, the Web API media scraper wraps the whole process – the download and the upload to storage – behind one API call.

The Bilibili video downloader is served by the general media endpoint `/media` which also handles other platforms such as TikTok:

```http
POST https://webapi.oxylabs.io/v1/async/scrape/media
```

What you get:

- **Video download by URL.** Send a Bilibili video URL and the API downloads the video for you. Maximum video length is 12 hours, and the maximum download time is 1 hour.
- **Delivery to your cloud storage.** The file is uploaded straight to your bucket – Amazon S3, Google Cloud Storage, S3-compatible storage, or TOS.
- **Video quality selection.** Choose `best`, `worst`, or a specific resolution from `144` up to `4320` (8K). The default for Bilibili is `480`.
- **Flexible URL formats.** Common Bilibili URL formats are accepted, so you don't need to clean up links.
- **Async and batch delivery.** Submit one job at a time, or many video URLs in a single batch request.

### Supported Bilibili URL formats

| Content type | URL format |
| --- | --- |
| Video | `bilibili.com/video/{id}` |
| Bangumi | `bilibili.com/bangumi/play/{id}` |

`http://`, `https://`, and `www.` prefixes, as well as query strings, are accepted.

## How the Bilibili video downloader works with Web API

The Bilibili media scraper is asynchronous-only. A video download takes longer than a normal HTTP request should stay open, so you create a job and the result is delivered separately.

1. **Get an API key.** In the [Oxylabs dashboard](https://dashboard.oxylabs.io/en/registration?utm_source=github&utm_medium=referral&utm_content=bilibili-media-scraper&groupid=877), create a Web API instance and generate an API key on it. Every request is authenticated with that key as a Bearer token.
2. **Prepare a storage bucket.** The `storage` parameter is required, because the video file is delivered to your bucket rather than in the response. See [cloud storage setup](https://developers.oxylabs.io/products/web-api/scrape/delivery-modes?utm_source=github&utm_medium=referral&utm_content=bilibili-media-scraper&groupid=877#cloud-storage-upload-storage) for the access each provider needs.
3. **Submit the job.** Send a `POST` request to `/v1/async/scrape/media` with the video URL and storage details. The API replies with `202 Accepted` and a job ID in `metadata.request_id`.
4. **Wait for the job to finish.** Either poll `GET /v1/async/scrape/{request_id}` until `state` is no longer `pending`, or pass a `callback_url` and let the API notify your webhook.
5. **Collect the file.** Once the job is done, the video is in the bucket and folder you specified.

> [!TIP]
> New to Web API? Create an instance in the [Oxylabs dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=bilibili-media-scraper&groupid=877), claim $5 welcome credit, and start for free.

## Code example

Export your API key in the terminal or in your project directory's environment first:

```bash
export OXYLABS_WEB_API_KEY=your_api_key_here
```

### Submit a download job (cURL)

```bash
curl https://webapi.oxylabs.io/v1/async/scrape/media \
  -H "Authorization: Bearer $OXYLABS_WEB_API_KEY" \
  -H 'Content-Type: application/json' \
  -d '{
    "url": "https://www.bilibili.com/video/YOUR_VIDEO_ID",
    "video_quality": "720",
    "storage": {
      "type": "s3",
      "url": "s3://your-bucket-name/bilibili"
    }
  }'
```

### Submit and poll (Python)

Save this as `bilibili_downloader.py` in your project directory. It submits a job, then polls until the job leaves the `pending` state.

```python
import os
import time

import requests

API = "https://webapi.oxylabs.io"
HEADERS = {"Authorization": f"Bearer {os.environ['OXYLABS_WEB_API_KEY']}"}

payload = {
    "url": "https://www.bilibili.com/video/YOUR_VIDEO_ID",
    "video_quality": "720",
    "storage": {
        "type": "s3",
        "url": "s3://your-bucket-name/bilibili",
    },
}

# 1. Submit the job. The API answers with 202 Accepted and a request ID.
job = requests.post(
    f"{API}/v1/async/scrape/media", headers=HEADERS, json=payload, timeout=60
)
job.raise_for_status()
request_id = job.json()["metadata"]["request_id"]
print(f"Job created: {request_id}")

# 2. Poll until the job is no longer pending.
#    A download can take up to 1 hour, so keep the polling interval relaxed.
while True:
    status = requests.get(
        f"{API}/v1/async/scrape/{request_id}", headers=HEADERS, timeout=60
    )
    status.raise_for_status()
    state = status.json()["state"]
    if state != "pending":
        break
    time.sleep(30)

# 3. "done" means the video file has been delivered to your bucket.
print(f"Job finished with state: {state}")
```

### Download videos in bulk (batch)

To download videos from a list of URLs, use the batch route and pass `url` as an array. A single batch request accepts up to 5,000 jobs, and all other fields apply to every job in the batch.

```bash
curl https://webapi.oxylabs.io/v1/async/scrape/batch/media \
  -H "Authorization: Bearer $OXYLABS_WEB_API_KEY" \
  -H 'Content-Type: application/json' \
  -d '{
    "url": [
      "https://www.bilibili.com/video/FIRST_VIDEO_ID",
      "https://www.bilibili.com/bangumi/play/SECOND_ID"
    ],
    "storage": {
      "type": "gcs",
      "url": "bucket_name/bilibili"
    }
  }'
```

There is no batch collection route: each accepted job gets its own `request_id`, and you collect each one individually. Test the storage destination with a single request before you send a batch.

### Use a webhook instead of polling

Add `callback_url` to the request body, and the API will `POST` the job result to your endpoint when the job finishes:

```json
{
  "url": "https://www.bilibili.com/video/YOUR_VIDEO_ID",
  "storage": { "type": "s3", "url": "s3://your-bucket-name/bilibili" },
  "callback_url": "https://your-api.example.com/webhooks-oxylabs"
}
```

## Request parameters

Parameters of `POST /v1/async/scrape/media` for Bilibili:

| Parameter | Type | Description |
| --- | --- | --- |
| `url`\* | string | Bilibili video URL: `bilibili.com/video/{id}` or `bilibili.com/bangumi/play/{id}`. In a batch request, an array of URLs. |
| `storage`\* | object | Where the video file is delivered: `{"type": string, "url": string}`. `type` is `s3`, `s3_gzip`, `s3_compatible`, `gcs`, or `tos`. |
| `video_quality` | string | `best`, `worst`, or a resolution: `144`, `360`, `480`, `720`, `1080`, `1440`, `2160` (4K), `4320` (8K). Default for Bilibili: `480`. |
| `callback_url` | string | Webhook URL for the finished job. Malformed URLs are rejected with `400`. |

\* – mandatory parameter

**Supported modes:** `async` and `batch`. Realtime (synchronous) delivery is not available for this endpoint.

Unrecognized fields in the request body are rejected with `400`, so send only the parameters above.

## Output samples

The video itself is never returned in an API response – it is uploaded to your storage bucket. The API responses describe the job.

### Job accepted (`202 Accepted`)

Submitting a job returns its state, the request as executed, and the request ID:

```json
{
  "state": "pending",
  "params": {
    "url": "https://www.bilibili.com/video/YOUR_VIDEO_ID",
    "output": ["video"],
    "storage": {
      "type": "gcs",
      "url": "bucket_name/bilibili/7529500856513765377.{{ extension }}"
    },
    "callback_url": null,
    "client_notes": null,
    "video_quality": "720"
  },
  "metadata": {
    "timestamp": 1795172895,
    "request_id": "7529500856513765377"
  }
}
```

`params` returns the request with defaults filled in. Note that the echoed `storage.url` has the file name appended to the folder you sent: the request ID, followed by the file extension.

| Field | Type | Description |
| --- | --- | --- |
| `state` | string | `pending` when the job is accepted. |
| `params` | object | The request as executed, with defaults filled in. |
| `metadata.timestamp` | integer | Unix timestamp in seconds. |
| `metadata.request_id` | string | The job ID. Use it to collect the result, and include it in support requests. |

### Job states

`GET /v1/async/scrape/{request_id}` returns the current `state` of the job:

| State | Meaning |
| --- | --- |
| `pending` | The job is queued or running. |
| `done` | The job is finished. |
| `faulted` | The job failed. |

An unknown or expired `request_id` returns `404`.

### Job failed (`faulted`)

A failed job returns an error document alongside the job's `state`, `params`, and `metadata`:

```json
{
  "status": 500,
  "title": "REQUEST_FAILED_AFTER_TOO_MANY_RETRIES",
  "detail": "The request failed after the maximum number of retries. You can try again at no extra cost, as we don't charge you for faulted scrapes.",
  "instance": "6b002a42-ee86f40130df4c42f3bb7dc9",
  "state": "faulted",
  "params": {
    "url": "https://www.bilibili.com/video/YOUR_VIDEO_ID",
    "output": ["video"],
    "storage": {
      "type": "gcs",
      "url": "bucket_name/bilibili/7529500856513765377.{{ extension }}"
    },
    "callback_url": null,
    "client_notes": null,
    "video_quality": "720"
  },
  "metadata": {
    "timestamp": 1795172919,
    "request_id": "7529500856513765377"
  }
}
```

### Media error codes

When a video can't be downloaded, the job reports a media-specific code:

| Code | Status | Description |
| --- | --- | --- |
| `11301` | `MEDIA_UNAVAILABLE` | Video was deleted or no longer exists. |
| `11302` | `MEDIA_PRIVATE` | Video or account is private. |
| `11303` | `MEDIA_GEO_RESTRICTED` | Video is not available in the job's region. |
| `11304` | `MEDIA_UNSUPPORTED` | Not a downloadable video: a photo, slideshow, livestream, or post with no video formats, or a video too long or too large to download. |

The full list is in [Errors & Status Codes](https://developers.oxylabs.io/api-reference/errors-and-status-codes?utm_source=github&utm_medium=referral&utm_content=bilibili-media-scraper&groupid=877#media-specific-errors).

## How the scraper for Bilibili media differs from other media scrapers

Web API has two kinds of media scrapers: the **general `/media` endpoint**, which downloads videos by URL from platforms such as Bilibili and TikTok, and a family of **dedicated YouTube endpoints**, which support wider variety of metadata (video titles, descriptions, search results, etc.).

| | Bilibili (`/media`) | TikTok (`/media`) | YouTube (`/media/youtube` endpoints) |
| --- | --- | --- | --- |
| Video download endpoint | `/v1/async/scrape/media` | `/v1/async/scrape/media` | `/v1/async/scrape/media/youtube/download` |
| Input | `url` – a video URL | `url` – a video URL | `query` – a video ID, not a URL |
| Default `video_quality` | `480` | `720` | `720` |
| Quality options | `best`, `worst`, `144`–`4320` | `best`, `worst`, `144`–`4320` | `best`, `worst`, `144`–`4320` |
| Audio-only or video-only output | – | – | `output`: `audio_video`, `audio`, or `video` |
| Clips | – | – | `start_at` and `end_at` timestamps |
| Audio track selection | – | – | `audio_language` |
| Video metadata | – | – | Video titles, search results, video link, upload date, public engagement metrics, subtitle languages, tags, category, channel, etc. |

## Practical use cases

The Bilibili media downloader is built for pipelines that need the video files themselves, delivered to cloud storage and ready for AI training, analysis, or review.

| Use case | Scraper for Bilibili media |
| --- | --- |
| Video data for AI models | Download bulk video data straight into the bucket your training pipeline reads from. |
| Analysis | Collect Bilibili data you want to analyze – video files – from a list of URLs, without running download infrastructure. |
| Market research | Get specific videos and user generated content in your market niche to your own storage, ready for market research competitive analysis. |
| High-volume collection | Queue up to 5,000 videos per batch request and get notified by webhook as each job finishes. |

## Why choose Oxylabs

- **No download infrastructure to run.** You send a video URL; the download and the upload to storage happen on the API side.
- **Files delivered where you need them.** Cloud delivery supported directly to Amazon S3, Google Cloud Storage, S3-compatible storage, or TOS.
- **Control over quality.** Pick anything from `144` to `4320` (8K), or let the API choose with `best` or `worst`.
- **Built for scale.** Async jobs and batch requests of up to 5,000 URLs, with webhooks so you don't have to poll.
- **Long videos supported.** Videos up to 12 hours long can be downloaded.
- **Clear failure reasons.** Media-specific error codes tell you whether a video is unavailable, private, geo-restricted, or unsupported.
- **One API for more than Bilibili.** The same Bearer authentication and request conventions apply across Web API, which also covers TikTok, YouTube, web search, and web page scraping.

## FAQ

### How do I scrape Bilibili videos with Web API?

Send a `POST` request to `/v1/async/scrape/media` with the video URL and a `storage` destination, then wait for the job to finish. The [code example](#code-example) shows the full flow in cURL and Python.

### Is this a scraper for Bilibili data or a Bilibili video downloader?

Oxylabs Web API Bilibili media scraper downloads Bilibili video files by URL and uploads them to your cloud storage. It does not parse Bilibili pages into structured data.

### Which Bilibili URLs can I use?

`bilibili.com/video/{id}` and `bilibili.com/bangumi/play/{id}`. `http://`, `https://`, and `www.` prefixes and query strings are accepted, so you can pass a video URL as you copied it.

### Why is `storage` required?

Video data extraction is more bandwidth-intense by nature, so video files are delivered to a storage bucket instead of the API response. Supported types are `s3`, `s3_gzip`, `s3_compatible`, `gcs`, and `tos`. Setup steps for each provider are in the [Delivery Modes](https://developers.oxylabs.io/products/web-api/scrape/delivery-modes?utm_source=github&utm_medium=referral&utm_content=bilibili-media-scraper&groupid=877#cloud-storage-upload-storage) documentation.

### What video quality will I get?

`480` by default for Bilibili. Set `video_quality` to `best`, `worst`, or a specific resolution (`144`, `360`, `480`, `720`, `1080`, `1440`, `2160`, `4320`) to change it.

### Are there limits on video length?

Yes. The maximum video length is 12 hours, and the maximum download time is 1 hour.

### What happens when a request fails?

If the video can't be downloaded, the job reports a media-specific error code (`11301`–`11304`) that tells you why – for example, the video is private or geo-restricted. Invalid request bodies, such as a malformed `callback_url` or an unsupported `storage.type`, are rejected with `400` before a job is created.

### Does the scraper for Bilibili return video titles, comments, or other Bilibili data?

No, the Bilibili media scraper delivers video files only, so you can't use it to scrape Bilibili page details. If you need to extract data from a web page, the generic [`/v1/scrape`](https://developers.oxylabs.io/products/web-api/scrape?utm_source=github&utm_medium=referral&utm_content=bilibili-media-scraper&groupid=877) endpoint of the same API fetches a page by URL and can return it as Markdown, HTML, or JSON – see [AI Parsing](https://developers.oxylabs.io/products/web-api/scrape/ai-parsing?utm_source=github&utm_medium=referral&utm_content=bilibili-media-scraper&groupid=877) for data extraction into structured JSON.

### Do I need a separate API key for Bilibili?

No, this scraper for Bilibili uses the same Bearer API key as the rest of Web API, generated on a Web API instance in the dashboard. Keys from other Oxylabs products are not accepted and return `401`.

### What to look for in the best Bilibili video downloader in 2026

The best Bilibili video downloader option often depends on your workload and project needs. However, a useful Bilibili media scraper should offer reliable data access infrastructure with high uptime, wide control over the downloadable video quality, cloud data delivery, and scalability for growing projects.

## Learn more

- [Web API repository](https://github.com/oxylabs/web-api?utm_source=github&utm_medium=referral&utm_content=bilibili-media-scraper&groupid=877) – the main overview of Web API: search, scrape, dedicated scrapers, and AI agent integrations.
- [Media Scrapers documentation](https://developers.oxylabs.io/api-reference/dedicated-scrapers/media-scrapers?utm_source=github&utm_medium=referral&utm_content=bilibili-media-scraper&groupid=877) – the full reference for the `/media` endpoint and the YouTube endpoints.
- [Delivery Modes](https://developers.oxylabs.io/products/web-api/scrape/delivery-modes?utm_source=github&utm_medium=referral&utm_content=bilibili-media-scraper&groupid=877) – async jobs, batch requests, webhooks, and cloud storage setup.
- [Errors & Status Codes](https://developers.oxylabs.io/api-reference/errors-and-status-codes?utm_source=github&utm_medium=referral&utm_content=bilibili-media-scraper&groupid=877) – HTTP status codes and media error codes.

## Contact us

If you have questions or need support, reach out at <support@oxylabs.io>, or use the live chat in the [Oxylabs dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=bilibili-media-scraper&groupid=877). When you report a problem, include the `metadata.request_id` from the response.
