## Things and Web Resources

Type | Handler | Create Args | Title | Stream
---- | ------- | ----------- | ----- | -------
Text | `text/plain` | `content` | first line of content | -
Image | `image/*` | | "Image", "Photo" + date | -
Website | `text/html` | | URL | x
Video | `video/*` | | meta | x
Youtube | URL includes "Youtube" | `video_id`? | meta | x
Audio | `audio/*` | | meta | x
Feed | `application/xml+atom`, `application/xml+rss`, `<link rel="alternate">` in HTML | | meta | -
Collection | ^ | ^ | "Collection" + meta | ^
Document | `application/pdf` | | meta | -
Calendar | `text/calendar` | | meta | -

 * data URLs are converted to http URLs and stored as files on the server
 * *Stream* means that content data is streamed directly to the clients. Later, the stream could be multiplexed by the server, so that every display is guaranteed to receive the same content (hard to do / not possible for Website, Youtube).
 * non-*stream* things "cache" their content (data) and refresh it in regular intervals

## Object Caching / Events

 * When an object is destroyed and removed from the cache, all registered event listeners die too.
 * `ObjectRedis` could fire an `object_cached` / `object_loaded` event. This could be a good place to register event listeners (again).
