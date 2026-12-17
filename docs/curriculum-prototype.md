# Implemented and simulated curriculum stages

The development server coordinates playlist processing and curriculum generation. The implementation builds a topic ordering and can use a model for curriculum content. Its prototype generates placeholder 384-dimensional values and simulates the clustering stage, so those values are useful for following the UI flow but cannot measure semantic relevance.

When investigating a curriculum result, follow the server events and then inspect the generated topics and prerequisite order. Label that output as prototype curriculum generation when comparing it with a retrieval or clustering system.

## Source files

- [Server processing and curriculum stages](../server/server.ts)
- [Development scripts](../package.json)
