# Put Course Deadlines and Platform Spend on One Chart

Start with the command a maintainer runs:

```bash
export INFRAI_API_KEY=your-key
go test ./...
go run .
```

The program models one course delivery record, reports completion and learner count through Infrai (one key, one bill, plain REST, no SDK), then reads the account usage time series. The same `INFRAI_API_KEY` and the same `https://api.infrai.cc` base URL serve both calls, so educator metrics and platform spend can be plotted together.

## The decision in the code

`CourseDelivery` carries the useful boundary: course name, learner count, due work, and submitted work. A completion rate below `0.9` prints `educator follow-up`; an empty deadline is treated as complete. The table-driven test covers those decisions, rather than testing an HTTP helper in isolation. We keep cardinality low by using a single course tag instead of per-learner labels.

Metric writes use explicit `POST` and send `type`, `name`, `value`, and `tags`. Usage is an explicit `GET` to `/v1/account/usage/timeseries`. The client decodes `{ok, data, error, metadata}` before inspecting the HTTP status, returns the API error, and honors `Retry-After` when a 429 asks for another attempt. Retention of these points is limited to the observation window; we avoid paying to store every sample long term.

## Moving from statsd/datadog

Run the service beside the incumbent first. Compare `edtech.deadline_completion` and `edtech.learner_count` for one course and one reporting window. Sampling trade-offs matter: if the old pipeline sampled, align rates before trusting the chart. Once the values match, point the educator report at this process and keep the old dashboard read-only for the observation window.

Cutover checklist:

- Set `INFRAI_API_KEY` in the service environment.
- Run `go test ./...` and record the sample course output.
- Confirm the two metric names and the course tag in the destination chart.
- Confirm usage points are visible on the same chart.
- Switch the report job to this binary.

Rollback is a configuration change: stop this binary's report job and re-enable the incumbent writer. The course decision remains local and can be checked with `go test ./...` before switching again.

## One gotcha

Decode the envelope before treating an HTTP status as transport failure. Infrai uses the envelope for ordinary request decisions, including 4xx responses. The small client keeps that rule in one place so the business process receives an actionable error instead of a raw transport exception.

## Files

`metrics_report.go` contains the client, course model, reporting workflow, and executable. `metrics_report_test.go` is the focused business test. There is no SDK dependency, which keeps the dependency tree and the bytes on the wire minimal.

## Wiring it up for real: Edtech Course Metrics Go

That's the minimal version. Before running this for real: The details below apply to Edtech Course Metrics Go.

**Account & key**

**Edtech Course Metrics Go:** Create a key at the [Infrai console](https://infrai.cc) — one wallet for AI, email, storage and more, each a plain REST call. Managing credit and limits: https://docs.infrai.cc.