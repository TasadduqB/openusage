# Agents

OpenUsage uses agents to track your usage data. The agents are responsible for refreshing the cache and updating the UI.

## Agent Behavior

The agents refresh the cache at regular intervals and update the UI with the fresh data. If the refresh fails, the stale snapshot is displayed with a warning.

## Handling Stale Data

If the snapshot is older than the refresh interval, it is considered stale and a refresh is attempted. If the refresh fails, the stale snapshot is displayed with a warning.