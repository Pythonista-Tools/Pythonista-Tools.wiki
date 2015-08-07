# Writing blog posts
For GitHub users with write access to this repository, here is how to post to the Pythonista Tools blog using our [Editorial](http://omz-software.com/editorial/index.html) and [Pythonista](http://omz-software.com/pythonista/index.html) blog client system.

## Installation
1. Download the client auto-install script [here](https://gist.github.com/Gerzer/7038e78d57d12cbab860/raw/8a5005c21ecbed34aeea7befc7c9550ed56481aa/getstashptclient.py). The Gist page is [here](https://gist.github.com/Gerzer/7038e78d57d12cbab860).
2. Import or copy-paste the downloaded script into a Pythonista file called `getstashptclient.py` **in your root script library directory**.
3. Run the script in Pythonista. It should automatically download first a program called [StaSh](https://github.com/ywangd/stash) and then install the Pythonista Tools client. If you are prompted to install extra packages, or really anything, **make sure to comply**. **Do not relocate any downloaded files**.
4. Install the Editorial workflow [here](http://www.editorial-workflows.com/workflow/5907929781764096/kqZYHnm0HaI).

## Usage
Write blog posts in Editorial and run the `Send to Pythonista-Tools` workflow to automatically upload them. All blog posts must be **written in regular Markdown** and have **Jekyll front matter metadata before the content**. The front matter format is as follows:
```
---
title: [Capitalized post title]
layout: post
permalink: /blog/[Lowercase post title excluding spaces].html
author: [Your GitHub username]
category: [Please use 'General', 'Tutorials' or 'Project-Feature']
---
```
Make sure to place this metadata, _including_ the dashes, at the **very beginning of the file before anything else**. The Jekyll file naming scheme is **not required**. Just name the file the same as the capitalized post title.