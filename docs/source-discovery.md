# Source registration and discovery

For a researcher-supplied original, use [private registration](#private-snapshot) directly. No public URL, blog access or external lookup is needed. The following discovery notes apply only to public posts.

## What we could verify

On 2026-12-13 the cloud proxy denied the HTTPS connection to [the blog](https://reflexoesdofilosofo.blog.br/). The initial homepage check and the PA-002 checks of `/robots.txt`, `/feed/`, `/sitemap.xml` and `/wp-json/` all returned **403 during CONNECT**. No HTTP response from the site reached this workspace. The publisher's policy, platform, endpoints and article contents remain unknown. No post or export was obtained.

The paths below are discovery candidates. The references describe standard formats and platform features. They do not establish which services this blog runs.

## Options and limits

| Route | How to verify with permitted access | Limits for research |
| --- | --- | --- |
| Public article | Follow a link provided by the publisher. Check the title, author if shown, canonical URL and paragraph in context. | Edits can move a locator. Record the access date and recheck the cited version. |
| RSS or Atom | Look for a subscription link or an HTML `rel="alternate"` link of type `application/rss+xml` or `application/atom+xml`. Verify a post entry and its permalink. [WordPress feed examples](https://developer.wordpress.org/advanced-administration/wordpress/feeds/) include multiple feed types. | A comments feed, excerpt or recent-only list may omit the argument. Confirm wording against the article or authorized copy. |
| Sitemap | Check the publisher's `Sitemap` entry in `robots.txt` or a linked [sitemap or index](https://www.sitemaps.org/protocol.html). Use a post's `<loc>` to find the article. | An index may point to more sitemaps. A URL and optional modification date provide neither the argument nor permission to reuse it. |
| Public API | Check the site's published API links and documentation. If WordPress is confirmed and the public index advertises the [posts route](https://developer.wordpress.org/rest-api/reference/posts/), request one known published post by ID at `/wp-json/wp/v2/posts/{id}`. | The route may be disabled or fields truncated. Match the permalink, modification date and rendered text. Stop if authentication is required. |
| Manual export | Ask the publisher for one approved post as plain text or Markdown with headings and paragraph breaks intact. A site administrator can select material from [WordPress Tools → Export](https://wordpress.org/documentation/article/tools-export-screen/) or a [Blogger backup](https://support.google.com/blogger/answer/41387?hl=en), if applicable. | Full archives may include private drafts, comments, user data or unrelated posts. Have the administrator extract and redact the chosen item before sharing. No administrator access is needed by the lab. |

## Handoff to the reviewer

Request the title, author if known, canonical URL, publication or revision date if available, stable post or export ID, and scope of permitted use. Record the date received or accessed and assign a private source ID. For an export without a platform ID, assign a local item ID and version. Confirm whether the text may be retained, quoted or shared with a model separately. A public link alone does not grant all three permissions.

Respect site terms, robots directives and rate limits. Stop on a denial or challenge. Do not switch proxies, impersonate users or reuse credentials. If access or permission remains unclear, record **block**. A synthetic rehearsal cannot satisfy the [acceptance criteria](research-protocol.md#acceptance-criteria).

## Private snapshot

For any mode, register the source **outside the repository** in the [private record](experiment-record.md). Record local ID, version, provisional title, author, subject, provenance, receipt date, authorized readers and retention period. Mark URL and publication date inapplicable for an unpublished original. Keep permission evidence with separate fields for retention, quotation, processing in the selected service, and public disclosure. Deny release unless specifically authorized.

If only metadata is available, mark the bytes and digests pending. Do not reconstruct the text, search for it or hash the title. Before proceeding, a human must confirm the exact privately delivered version and permission to retain it. Follow the applicable service and device privacy requirements.

1. Preserve the exact approved snapshot or export bytes as an immutable version in private storage outside the checkout. Use a write-protected original with version history. Assign a source ID and version. Keep any later edits as new versions.
2. Prepare a single UTF-8 plain-text passage in Portuguese. Preserve headings and paragraph boundaries, use a single labeled section if there is no heading, add stable paragraph identifiers and document extraction, encoding and any formatting changes. Freeze the exact numbered passage supplied to every role as a second file. Map each locator back to the original.
3. Compute a SHA-256 digest of each file as bytes. Record the two 64-character hexadecimal digests with their respective versions. A digest detects a change relative to the recorded copy. It cannot establish authorship or permission.
4. Before distribution and again at review, recompute both hashes against the original private manifest, check permissions and resolve each locator. On mismatch, missing evidence or expired permission, block use. Preserve the expected digest while investigating. A changed input requires a new version and trial.

On a phone, use a trusted offline file checksum utility with SHA-256, or have an authorized operator verify the files locally before transfer and again after copying to the device. Never paste text into a web hashing service. Verify the files themselves, including line endings. Check pasted text and paragraph labels against the verified file separately. File hashes cannot verify what a chat service ultimately receives.

For example, in a private Linux directory with the two files named as below, create the manifest once. Preserve it separately from editable copies. The second command verifies both files against that manifest.

```sh
sha256sum -- snapshot.bin passage.txt > SHA256SUMS
sha256sum --check SHA256SUMS
```

Keep the files, manifest, filled prompts and completed record private. Follow the authorized retention deadline. Public edits never silently replace a trial's evidence.
