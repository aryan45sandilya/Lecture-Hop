# Check the prototype curriculum locally

For the code path behind this check, see the [walkthrough](curriculum-prototype.md).

1. Run the API and UI using the README commands. Use a small publicly accessible example playlist with a known topic order.
2. Record the emitted progress stages, topic names, and resulting curriculum order. Compare each prerequisite with the ordering in the output.
3. If the optional provider is unavailable, record whether the prototype fallback ran. Avoid comparing placeholder vector values across runs.

## Expected result

The exercise verifies the playlist-to-curriculum path and shows which stages are simulated. A usable ordering is observable from the curriculum itself, while placeholder vectors provide no embedding-quality measurement.

## References

- [Processing stages](../server/server.ts)
