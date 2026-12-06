# 06 — Media

A post may include **up to 20 items**, photos and videos mixed, or only photos, or only videos. A GIF stands alone: if a GIF is present, it is the only item. Accepted still types are JPEG, PNG, GIF and WebP. Accepted video types are MP4 and QuickTime (`.mov`). There is no duration cap in the product.

A video may be up to 16 GiB when it is sent to the computer (X's large-video size for a Premium post). The iPhone importer also budgets 20 MiB for a still, 24 megapixels, and enough free disk plus a margin. Images larger than 5 MiB (and GIFs over that size) are treated as heavy: the iPhone keeps a lighter copy (1280 px, quality 70), not the original. Videos on the iPhone, once the computer has the original, are shown as thumbnails.

The computer uploads stills and chunked video or GIF to X and then creates one post with all of the media ids. When the iPhone is unpaired and publishes itself, a post that mixes photos and videos is a [known issue](../testing/README.md#known-issues): the phone-side publisher sends the videos and does not include the photos. When a computer is paired, that path is not used; the computer publishes the full set.

Some in-app strings and the inbox JSON schema file still describe an older, smaller media limit. The implementation and the tests follow the twenty-item rule above. The public website does not state a numeric media cap; it says the creator can add images or video.
