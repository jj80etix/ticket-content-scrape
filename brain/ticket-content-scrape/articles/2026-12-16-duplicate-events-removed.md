---
title: "Duplicate Events Removed"
author: "Dan Martin"
source: "https://news.pollstar.com/feed/"
url: "https://news.pollstar.com/2026/12/16/duplicate-events-removed/"
type: article
date: 2026-12-16
tags: []
---

# Duplicate Events Removed

## Summary

Pollstar's database team removed a number of duplicate events identified in its events database; removed records remain retrievable via the API using the `includeDeleted` option on supported endpoints.

### Key Points
- Pollstar removed duplicate event records from its database.
- Deleted events are excluded from default API responses going forward.
- They remain accessible via the `includeDeleted` parameter on supported endpoints (e.g., Get Updated Events).

## Transcript

We have identified a number of duplicate events within the database that have now been removed.

If necessary, these events can still be retrieved via the API by setting the *inludeDeleted* option in the request URL for supported endpoints such as [Get Updated Events](https://svc.pollstar.com/index.html#/Events/get_event_updated)

By default these events will no longer be returned, unless the *includeDeleted* option is specified.

Tags
