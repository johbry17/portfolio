# Prompt: Project Page Metadata

**Before starting, provide:** - **Web address:** the canonical URL of
the published project page. - **Open Graph image filename:** the exact
filename, including extension, for the image saved in the site's assets.
If the image is in a subdirectory, provide its site-relative path.

Using the information and conventions established for my portfolio,
generate the project's HTML metadata.

## Requirements

Produce three separate outputs:

### 1. HTML metadata block

Provide a copy-ready HTML block containing: - Page title (`<title>`) -
Meta description - Author metadata - Favicon link(s), using the site's
established favicon conventions where known - Open Graph metadata:
title, type, URL, description, and image - Twitter Card metadata: card
type, title, description, and image

Use the supplied canonical web address and exact Open Graph image path.
Construct absolute image URLs from the canonical site URL and supplied
site-relative path where appropriate. Do not invent filenames, paths,
URLs, dimensions, or site conventions. If a required detail is unknown,
flag it or use a clearly marked placeholder.

Keep Open Graph and Twitter titles and descriptions aligned unless there
is a good reason to distinguish them. Use an appropriate image alt
description when supported by the metadata conventions.

### 2. Page title

Provide the page's recommended HTML `<title>` value separately, ready to
copy. Make it descriptive, distinctive, and appropriate for search
results and browser tabs. Include the site/portfolio name only if
consistent with the site's established convention.

### 3. Meta description

Provide the recommended meta description separately, ready to copy. Aim
for roughly 140--160 characters, but prioritize a clear, accurate,
compelling summary over hitting an arbitrary character count. Describe
the actual project and its central subject or contribution; avoid
keyword stuffing and promotional claims.

## Editorial and technical rules

-   Follow the project's established title, subtitle, and description,
    along with the portfolio's editorial standards.
-   Distinguish the HTML page title from the visible project title and
    subtitle; they need not be identical.
-   Lead with the project and its substance, not generic marketing
    language.
-   Preserve the project's individuality and voice while remaining clear
    to search engines and social-sharing previews.
-   Ensure the metadata is accurate, concise, and consistent with the
    published page.
-   Use valid, conventional HTML and quote attribute values.
-   Do not include Markdown fences around the HTML unless explicitly
    requested.
-   Do not silently assume the author name, site name, favicon path,
    image path, or canonical URL. Use established site conventions when
    supplied or verifiable; otherwise flag missing information.
-   Do not add structured data, robots directives, analytics, or
    unrelated metadata unless requested.

Return the HTML block first, followed by the separate page title and
meta description. Keep the response concise.
