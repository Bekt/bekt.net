## bekt.net

Personal website.

## Development

Requires [Hugo](https://gohugo.io/installation/) (`brew install hugo`).

```sh
$ hugo server   # http://localhost:1313
```

## Writing

Add a Markdown file to `content/posts/`, named `YYYY-MM-DD-slug.md`, with front matter:

```yaml
---
title: My Post
url: /p/my-post/
tags: [foo]
---
```

## Stack

- Namecheap - domain registrar
- Cloudflare - DNS + hosting
- GitHub - code
- Hugo - site generation (`hugo --gc`, output in `public/`)
