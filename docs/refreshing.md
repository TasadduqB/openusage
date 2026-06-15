# Refreshing

OpenUsage uses a caching mechanism to store snapshots of your usage data. The cache is refreshed at regular intervals to ensure that the data remains up-to-date.

## Caching Behavior

The cache is stored in the `UserDefaults` and is refreshed every minute. If the refresh fails, the stale snapshot is displayed with a warning.

## Handling Stale Data

If the snapshot is older than the refresh interval, it is considered stale and a refresh is attempted. If the refresh fails, the stale snapshot is displayed with a warning.

## Logging

Refresh failures are logged using the `Logger` class.