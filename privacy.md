Privacy Policy — Mod Duplicate Assistant (sexyselfiemodhelper)

Effective Date: 2026-12-08

This Privacy Policy describes how Mod Duplicate Assistant ("the App"), a moderator utility built on Reddit's Developer Platform (Devvit), accesses, processes, and stores data when installed in a subreddit.

1. Who Can Use the App

The App is strictly restricted to verified moderators of the subreddit where it is installed. Regular Reddit users cannot access the dashboard or its API endpoints.

2. Information Accessed and Processed

When a new image or GIF post is submitted to an installed subreddit (or when a moderator manually checks a post), the App:

Reads the post ID and creation timestamp from Reddit.
Temporarily fetches the post's image or GIF preview thumbnail in server memory from Reddit's media CDN (i.redd.it, preview.redd.it, external-preview.redd.it, external-i.redd.it, a.thumbs.redditmedia.com, b.thumbs.redditmedia.com, thumbs.redditmedia.com) solely to compute compact, non-reconstructible 64-bit perceptual hashes. The downloaded image bytes are immediately discarded after hashing and are never saved.
Verifies active moderator permissions via the Reddit API when a user opens the dashboard.
Fetches post titles, author usernames, upvote scores, and media URLs live on demand from the Reddit API while a moderator views the dashboard.
3. Information Stored

All persistent data is stored exclusively inside Reddit's managed Devvit Redis storage, isolated per subreddit installation. The App stores only:

Reddit post IDs and post creation timestamps.
Non-reconstructible 64-bit perceptual hashes (dHash / pHash values) for indexed images.
Moderation workflow state (flagged duplicate pairs, confirmed duplicate pairs, reviewed false-positive pairs, and threshold tuning feedback).
Subreddit configuration settings chosen by moderators.

What the App does NOT store: The App does not store images, thumbnails, post titles, usernames, email addresses, IP addresses, or any other personally identifiable information (PII).

4. Data Sharing and External Transfers
The App does not transmit, sell, rent, or share any user or subreddit data with external third-party websites, servers, or services.
All HTTP requests are strictly limited to reading post media from Reddit's own media CDN hosts listed above.
5. Data Retention and Deletion
Automatic Deletion on Post Removal: Because the App does not store usernames or personally identifiable information, individual user profiles are not tracked in storage. When a post is deleted by its author on Reddit, the App's onPostDelete trigger automatically deletes that post's stored perceptual hashes, date-index entry, and any pending duplicate flags (enabled by default via the purgeHashesOnAuthorDelete setting).
App Uninstallation: Subreddit moderators may uninstall the App at any time through Reddit's subreddit settings, which immediately stops all data processing and removes the App's subreddit installation data.
6. Changes to This Policy

This Privacy Policy may be updated as the App evolves. Updated versions will be posted at this URL with a revised effective date.

7. Contact

For questions about this Privacy Policy, contact the developer on Reddit at u/atthem77.
