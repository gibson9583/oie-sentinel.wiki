[Sentinel home](https://github.com/gibson9583/oie-sentinel/wiki) / **Log monitors** · Available in Sentinel 1.3.0

A Log monitor watches new events in the engine log. It can tell you about a single event, a burst of errors or an expected message that never arrived. It counts across nodes and has no channel scope.

**Access** · You need **Manage Monitoring** and no channel restrictions to create or change a Log monitor. Users with channel restrictions cannot see these monitors, their alerts or log capture status.

[Heartbeat example](#catch-a-missing-heartbeat) · [Choose a result](#choose-a-result) · [Route alerts](#route-alerts) · [Check delivery](#check-delivery) · [Troubleshooting](#troubleshooting)

## Catch a missing heartbeat

Suppose a source logs the message `FEED_HEARTBEAT` once a minute at Info level under the logger `js-connector`. You want one open problem if the feed goes quiet for ten minutes.

1. Open **Sentinel → Monitors → New monitor**. Choose **Log** for **Kind**. Sentinel selects **Log lines** for **Type**. A saved monitor keeps its kind.
2. Name it **Missing feed heartbeat**, select **High** severity and leave **Min consecutive breaches** at **1**. Keep **Evaluate this monitor** checked.
3. Set **Minimum level** to **Info**, **Logger name prefix** to `js-connector` and **Pattern** to `^FEED_HEARTBEAT$`. Substitute the logger and exact message your feed emits.
4. Choose **At most**, set **Number of lines** to **0** and **Window (seconds)** to **600**. Select **Problem** and **When the condition goes away**.
5. Leave **Include matched items in alerts** off and choose **Create monitor**. [Route the alert](#route-alerts) if you want delivery outside Sentinel.

![The heartbeat monitor checks for zero matching lines over 600 seconds and clears when the condition goes away](https://raw.githubusercontent.com/gibson9583/oie-sentinel/v1.3.0/docs/screenshots/log-monitor.png)

**Verify the result** · Use a test feed. Log monitors have no preview and never scan old log files. Allow one collector interval after saving or enabling, then confirm that the test feed emits its heartbeat. Pause only the test heartbeat for a full ten-minute window. Once the collector and evaluator process that window, check **Problems**. Resume the heartbeat and confirm the problem clears when Sentinel evaluates the recovery.

> **Choose a distinctive message.** Any matching logger on any participating node can satisfy this monitor. If several feeds emit the same heartbeat, give each one a unique marker so a healthy feed cannot hide a silent one.

## Choose a result

| Goal | Match | When | Result |
| --- | --- | --- | --- |
| Record successful deployments | Info · `deploy` · `Ready for traffic` | Each occurrence | Notification |
| Report a lookup failure | Error · `transformer` · `Lookup timed out` | Each occurrence | Notification |
| Escalate a burst of database errors | Error · `db-connector` · `(?i)timeout` | At least 5 in 300 seconds | Problem |
| Detect a missing heartbeat | Info · `js-connector` · `^FEED_HEARTBEAT$` | At most 0 in 600 seconds | Problem |

**Notification** records a one-off event. With **Each occurrence**, Sentinel creates up to 100 individual notifications per monitor, per node, per collector interval and groups the rest into a summary. With **At least** or **At most**, Sentinel sends once when the condition becomes true. It must become false before it can trigger again. Saving or enabling the monitor resets that state.

**Problem** stays open and supports acknowledgment, repeats and escalation. **Each occurrence** with a problem means at least one match in the window. Choose how it clears.

- **When the condition goes away** closes it after a qualifying recovery.
- **When a person resolves it** keeps it open for manual review.
- **After a set time** counts **Clear after** seconds from the last evaluation where the condition was true.

You can resolve a problem manually in all three modes.

### How a line matches

The level must meet or exceed **Minimum level**. The logger name must start with the optional prefix. The optional pattern is a Java regular expression. Sentinel searches the first 4,096 characters of the message and of the exception summary separately. Anchors apply to each field. A line matching both counts once.

For example, `^FEED_HEARTBEAT$` matches the entire message. Use `FEED_HEARTBEAT` without anchors if your script adds a timestamp or feed name. A blank pattern accepts every event that passes the other filters.

## Route alerts

Open **Sentinel → Actions → New action**. Name the action, select a destination and configure its delivery settings. Under **Conditions**, choose **+ Add condition**.

- For one monitor, set **Monitor = Missing feed heartbeat**. Use **IN** to select several monitors.
- For all Log monitors, set **Monitor type = Log lines**, as shown below.

![Action conditions selecting Monitor type, equals, Log lines](https://raw.githubusercontent.com/gibson9583/oie-sentinel/v1.3.0/docs/screenshots/log-routing.png)

All conditions must match. A channel, channel group or channel tag condition excludes Log alerts. An action with no conditions or only a severity filter continues to handle channel alerts. Each escalation target must explicitly include Log alerts too.

For the heartbeat example, choose **Problem + resolve** under **Fires** to receive both the incident and its recovery. **On resolve** alone cannot send a one-off notification. Save the action and verify delivery with a controlled event. For a Channel action, keep the destination's own log messages outside the monitor pattern to prevent an alert loop.

## Check delivery

Open **Notifications**, filter by monitor and date, and select a row. Date filters use your browser's time zone. **Held back** means Sentinel recorded the notification but suppressed dispatch. Check schedules, parent monitor suppression and whether the monitor is enabled.

![One lookup timeout on engine-east, followed by a successful dispatch two seconds later](https://raw.githubusercontent.com/gibson9583/oie-sentinel/v1.3.0/docs/screenshots/log-matches.png)

**Matches** shows the count and source. **Action Dispatches** shows each attempted delivery. The sample above has matched text enabled. A notification needs no acknowledgment or resolution. For an ongoing incident, open **Problems** instead.

### Decide whether to keep log text

**Include matched items in alerts** is off by default. Enabling it can store up to ten recent lines, each truncated to 1,000 characters. The text is unmasked and may contain message data. Check the audience and retention settings first.

Email bodies and the `${matches}` template token can include that text. Webhook, SNS and Channel payloads use `matches`. The Channel source map also exposes `sentinelMatches`. Turning the option off hides retained text and omits it from new sends. Stored copies age out under raw-sample and resolved-alert retention.

## Troubleshooting

![Dashboard status for engine-east showing capture active, an empty queue and no dropped lines](https://raw.githubusercontent.com/gibson9583/oie-sentinel/v1.3.0/docs/screenshots/log-capture.png)

The **Dashboard** reports log capture on the node serving the page. In a cluster, check each node or use the Prometheus metrics below.

| Symptom | What to check |
| --- | --- |
| No matches | Confirm the engine actually emits the line at the selected level. Check the logger prefix and anchors. Lines before the first collector run are outside the monitor. |
| Missing-heartbeat alert is late | A new monitor needs a full window of coverage from every live node. Incomplete coverage cannot prove that a heartbeat was absent. Check the log hook, matcher and dropped lines. |
| Event appears but nobody received it | Inspect **Action Dispatches** and **Held back**. Check that the action names Log, has no channel condition and uses the right firing mode. |
| Queue fills or drops rise | Narrow the logger prefix, raise the minimum level or simplify the expression. Check **Settings → Log queue capacity**. For noisy events, use a threshold to reduce notification volume. |

Prometheus exposes `sentinel_log_queue_depth`, `sentinel_log_queue_capacity`, `sentinel_log_lines_dropped_total`, `sentinel_log_matcher_alive` and `sentinel_log_appender_attached`.

*Screenshots use sample data.* [Detailed timing and retention rules](https://github.com/gibson9583/oie-sentinel/blob/v1.3.0/README.md#log-monitors-watch-the-engine-log) · [1.3.0 upgrade guide](https://github.com/gibson9583/oie-sentinel/blob/v1.3.0/docs/releases/1.3.0.md#upgrading)
