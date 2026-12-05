---
"@quartz-community/comments": minor
---

New `optIn` option: with `optIn: true`, only pages whose frontmatter sets `comments: true` get a comment section. By default every page has one unless it sets `comments: false`, as before. The new `property` option reads another frontmatter key instead of `comments`. Both are named as in short-permalinks.
