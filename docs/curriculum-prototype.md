# Implemented and simulated curriculum stages

The development server coordinates playlist processing and curriculum generation. The implementation builds a topic ordering and can use a model for curriculum content. Its prototype generates placeholder 384-dimensional values and simulates the clustering stage, so those values are useful for following the UI flow but cannot measure semantic relevance.

When investigating a curriculum result, follow the server events and then inspect the generated topics and prerequisite order. Label that output as prototype curriculum generation when comparing it with a retrieval or clustering system.

## Source files

- [Server processing and curriculum stages](../server/server.ts)
- [Development scripts](../package.json)

## What a restart means for an analysis

The prototype keeps playlists, videos, segments, topics and gaps in maps inside the running server. An analysis receives an ID that the status and gaps endpoints use to look up its records. These records have the lifetime of the server process. After restarting the server, submit the fixture again and use the new ID.

If the UI has an old analysis open after a rebuild, check with a new request before diagnosing its progress display. The [server module](../server/server.ts) contains both the in-memory stores and the API routes.
