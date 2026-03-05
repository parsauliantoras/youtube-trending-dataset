# YouTube Trending Dataset — Indonesia 🇮🇩

A daily-updated dataset of trending (most popular) videos on YouTube Indonesia, collected from **August 14, 2022** to **March 4, 2026**. The dataset captures a snapshot of the top 50 most popular videos each day, providing a rich longitudinal view of video consumption trends in Indonesia.

## About the Dataset

This dataset is generated using the [YouTube Data API v3](https://developers.google.com/youtube/v3), specifically the `videos.list` method with `chart=mostPopular` and `regionCode=ID`. Each daily snapshot retrieves up to 50 videos along with their metadata, engagement statistics, and content details.

The data is shared in CSV format and is intended for research, analysis, and educational purposes related to Indonesian digital media consumption, content trends, and creator analytics.

## Dataset Schema

| Field | Type | Description |
|---|---|---|
| `trending_date` | TIMESTAMP | The date and time when the video appeared on the trending list (Asia/Jakarta timezone) |
| `trending_no` | INTEGER | The video's rank position on the trending list (1–50) |
| `category_id` | INTEGER | YouTube video category ID (see [Category Reference](#youtube-video-category-ids)) |
| `video_id` | STRING | The unique YouTube video identifier |
| `channel` | STRING | The name of the YouTube channel that published the video |
| `comment_count` | INTEGER | Number of comments on the video at the time of data collection |
| `duration` | TIME | Duration of the video |
| `title` | STRING | The title of the video |
| `tags` | STRING | Comma-separated list of tags associated with the video (may be null if no tags are set) |
| `like_count` | INTEGER | Number of likes on the video at the time of data collection |
| `view_count` | INTEGER | Number of views on the video at the time of data collection |
| `publish_date` | TIMESTAMP | The date and time when the video was originally published |

## Data Collection Period

- **Start date:** 2022-08-14
- **End date:** 2026-03-04 (ongoing)
- **Frequency:** Daily
- **Region:** Indonesia (`ID`)
- **Max videos per day:** 50

## Download the Dataset

The complete dataset (CSV files) is publicly available on Google Drive:

📁 **[YouTube Trending Dataset — Indonesia](https://drive.google.com/drive/folders/1aajPB73PVboHoIsOeyT_fLvrFEOHu92Y?usp=sharing)**

## Data Pipeline

The dataset is built using an automated data pipeline with the following architecture:

1. **Extraction** — A Python script calls the YouTube Data API v3 (`videos.list` with `chart=mostPopular`, `regionCode=ID`) to retrieve the top 50 trending videos along with their statistics, snippet metadata, and content details.
2. **Orchestration** — The script is deployed as a **Google Cloud Function** and scheduled to run daily using **Google Cloud Scheduler**.
3. **Storage** — Raw data is stored in **Google Cloud Storage** as JSON files, then processed and exported to CSV format for public sharing.

## YouTube Video Category IDs

The `category_id` field corresponds to YouTube's standard video category system. Below are the commonly encountered categories in this dataset:

| Category ID | Category Name |
|---|---|
| 1 | Film & Animation |
| 2 | Autos & Vehicles |
| 10 | Music |
| 15 | Pets & Animals |
| 17 | Sports |
| 19 | Travel & Events |
| 20 | Gaming |
| 22 | People & Blogs |
| 23 | Comedy |
| 24 | Entertainment |
| 25 | News & Politics |
| 26 | Howto & Style |
| 27 | Education |
| 28 | Science & Technology |
| 29 | Nonprofits & Activism |

> For a full list of category IDs, refer to the [YouTube API — Video Categories](https://developers.google.com/youtube/v3/docs/videoCategories/list).

## Potential Use Cases

- **Trend analysis** — Identify what types of content trend in Indonesia over time and across seasons (e.g., Ramadan, elections, year-end holidays).
- **Creator analytics** — Discover which channels appear most frequently on the trending list.
- **Engagement research** — Analyze the relationship between views, likes, comments, and trending position.
- **Content strategy** — Understand optimal video duration, publishing time, and tagging strategies for the Indonesian audience.
- **Cultural insights** — Explore how Indonesian digital culture and media consumption evolve over the years.

## Important Notes

### Deprecation of YouTube's Trending Page

On **July 21, 2025**, YouTube officially retired its Trending page and the Trending Now list across all platforms. The Trending page, which had been a platform feature since 2015, was removed due to a significant decline in user visits over the preceding five years. YouTube attributed this to evolving viewer habits — users increasingly discover content through personalized recommendations, search suggestions, Shorts, and community posts rather than a single curated trending list.

YouTube replaced the Trending page with **category-specific charts** under [YouTube Charts](https://charts.youtube.com/), including categories such as Trending Music Videos, Weekly Top Podcast Shows, and Trending Movie Trailers, with more categories planned for the future.

**Impact on this dataset:** As of July 21, 2025, the YouTube Data API's `videos.list` method with `chart=mostPopular` was also updated. Instead of reflecting the former Trending Now list, the `mostPopular` chart now returns videos sourced from category-based charts (Trending Music, Movies, and Gaming). This means that data collected **after July 21, 2025** may differ in composition compared to earlier data — the results are now drawn from category-specific popularity rankings rather than a single unified trending feed. Users of this dataset should take this change into account when performing longitudinal analyses across the pre- and post-deprecation periods.

> **Source:** [YouTube Data API Revision History](https://developers.google.com/youtube/v3/revision_history) and [YouTube Support — Changes to Discovering Trending Content](https://support.google.com/youtube/thread/356702168)

### Data Availability and Completeness

- Some fields such as `comment_count`, `like_count`, and `tags` may contain null values. Comments or likes can be disabled by the video creator, and tags are optional metadata.
- Engagement metrics (`view_count`, `like_count`, `comment_count`) represent the values at the **time of data collection**, not the final or current counts.
- Videos may appear on the trending list across multiple consecutive days with different engagement metrics each time.

## License

This dataset is provided for educational and research purposes. The data is sourced from the publicly available YouTube Data API. Please refer to [YouTube's Terms of Service](https://www.youtube.com/t/terms) and the [YouTube API Terms of Service](https://developers.google.com/youtube/terms/api-services-terms-of-service) for usage guidelines.

## Acknowledgements

- [YouTube Data API v3](https://developers.google.com/youtube/v3) — Data source
- [Google Cloud Platform](https://cloud.google.com/) — Cloud Functions, Cloud Scheduler, Cloud Storage for pipeline infrastructure
