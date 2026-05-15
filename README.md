# Event RSVP Board

A small RSVP app that can be embedded in a post, event page, or announcement. It keeps a shared seat count through DSGo app storage while the user interaction stays fully sandboxed.

## Bridge surface

- `dsgo.site.info()` for host-aware copy.
- `dsgo.storage.app.get/set()` for the shared reserved-seat counter.
- No external origins.

## Why this example exists

It demonstrates a common "form plus lightweight persistence" pattern without granting write access to WordPress content.

## Live

https://designsetgo.dev/apps/event-rsvp-board

## Deploy

```bash
designsetgo apps deploy examples/event-rsvp-board --site https://designsetgo.dev
```
