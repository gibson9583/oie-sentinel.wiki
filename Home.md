# OIE Sentinel

Monitor channel activity and engine logs from the **OIE Web Administrator**. Sentinel can send alerts by email, webhook, AWS SNS or a channel.

## New in 1.3.0 · Log monitors

[Set up your first Log monitor →](https://github.com/gibson9583/oie-sentinel/wiki/Log-monitors)

Catch a missing heartbeat, track a burst of database timeouts, or record each successful deployment. **Notifications** keeps a history of one-off events. **Problems** tracks incidents through acknowledgment and resolution.

![Sentinel Notifications with deployment notices, lookup failures and one held-back alert, using sample data](https://raw.githubusercontent.com/gibson9583/oie-sentinel/v1.3.0/docs/screenshots/log-notifications.png)

## Operator guides

- [Install Sentinel](https://github.com/gibson9583/oie-sentinel#install) on OIE 4.6.0 or 4.7.0.
- [Upgrade to 1.3.0](https://github.com/gibson9583/oie-sentinel/blob/v1.3.0/docs/releases/1.3.0.md#upgrading) with a database backup and coordinated restart.
- [Choose a channel monitor](https://github.com/gibson9583/oie-sentinel#features) for inactivity, volume, errors, queues or deployment state.
- [Check monitoring permissions](https://github.com/gibson9583/oie-sentinel#permissions) before granting access to engine-wide logs.

[Release notes](https://github.com/gibson9583/oie-sentinel/blob/v1.3.0/docs/releases/1.3.0.md) · [Downloads](https://github.com/gibson9583/oie-sentinel/releases) · [Report an issue](https://github.com/gibson9583/oie-sentinel/issues)
