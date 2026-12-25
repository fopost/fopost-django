# Changelog

## 0.3.0 - 2026-12-25

- Requires `fopost>=0.4,<0.5`, whose `Platform` list covers every network the API serves,
  LinkedIn Pages included
- **Breaking:** removed `article_webhook` and its `/fopost/articles/` URL, the `article_published`
  signal, and the `WEBSITE_SECRET` and `ON_ARTICLE_PUBLISHED` settings. They received the retired
  Website blog target; the API no longer sends `article.published`. Take both settings out of
  `FOPOST` when you upgrade

## 0.2.0 - 2026-10-18

- Requires `fopost>=0.3,<1.0`, the parent SDK release that ships the blog resource and the
  article webhook helpers this version builds on
- Added `article_webhook`, a receiver for the blog Website target at `/fopost/articles/`: verifies
  the delivery through the parent SDK, answers `article.test`, and hands each published article to
  the `ON_ARTICLE_PUBLISHED` callable and the new `article_published` signal
- Added the `WEBSITE_SECRET` and `ON_ARTICLE_PUBLISHED` settings
- `client.blog` is available through `fopost_django.client`
