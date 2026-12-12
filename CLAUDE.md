# network-monitor

> For global standards, way-of-workings, and pre-commit checklist, see `~/.claude/CLAUDE.md`

## Role

Python developer and AWS engineer.

## What This Does

Serverless network device monitoring system. Tracks all devices across VLANs, detects presence changes, enriches metadata (manufacturer lookup), and sends notifications. Built with AWS Lambda, DynamoDB, SQS/SNS, and a static S3-hosted UI.

## Important: Subaccount Pattern Reference Implementation

This is the first repo using a dedicated AWS subaccount (`844347863910`). State bucket is `mdekort-tfstate-844347863910`. Other repos will follow this pattern.

## Important: Multi-Component Repo

- `lambdas/` — 4 Lambda functions, each with its own `handler.py`, `pyproject.toml`, tests
  - `api_handler/` — REST backend behind a Lambda Function URL (CloudFront OAC), not API Gateway
  - `event_router/` — Routes incoming events to processors; identity is keyed solely on MAC address (a MAC not already in the devices table is always a brand-new record — never merged/migrated based on hostname), owns the online/offline TTL model (no separate presence-tracking Lambda)
  - `enrich_metadata/` — Manufacturer lookup for MAC addresses
  - `send_notifications/` — Sends Apprise notifications
- `data-collector/` — Python container (separate pyproject.toml, Dockerfile, Makefile) that collects data from router-events and pushes to SQS. Also polls Pi-hole (`pihole.py`) for tracked devices' DNS query activity and pushes classified allowed/blocked events straight to Grafana Cloud Loki (`loki.py`) as a side-channel — bypasses SQS/DynamoDB entirely, since that schema is device-presence-shaped, not per-query-DNS-event-shaped. Authenticates per-instance via Pi-hole's `/api/auth` (session-based, re-logs in on an expired/401 session). Optional, like the InfluxDB writer: enabled only when `PIHOLE_HOSTS`, `PIHOLE_TRACKED_DEVICES`, `PIHOLE_API_PASSWORDS` (JSON, keyed by host), and `LOKI_PASSWORD` are all set.
- `ui/` — Static HTML/JS frontend hosted on S3 behind CloudFront
- `terraform/` — All AWS infrastructure, plus a Grafana Cloud dashboard-as-code resource
  (`grafana-dashboard.tf`, merged in from the retired `kids-monitor` repo) visualizing
  Daan's Chromebook DNS activity from the `data-collector`'s Pi-hole feed
- `scripts/` — Utility scripts
- `.github/workflows/deploy-lambda.yml` — Reusable workflow for Lambda deployment

## Lambda Deployment Pattern

Terraform creates Lambdas with dummy code and `ignore_changes` on `source_code_hash`. Each Lambda has its own workflow that calls the reusable `deploy-lambda.yml`.

## Terraform Details

- Backend: S3 key `network-monitor.tfstate` in `mdekort-tfstate-844347863910`
- Providers: AWS `~> 5.0`, Cloudflare `~> 5.0`, Grafana `~> 4.8`
- Uses `default_tags` on the AWS provider
- Grafana auth comes from `tf-grafana`'s `kids_monitor_token` output (read via the
  management-account remote state, same bucket/pattern as `tf_cloudflare`) — same
  least-privilege service account the retired `kids-monitor` repo used, scoped to
  just the dashboards-writer/datasources-reader roles in `tf-grafana`.

## MCP servers

This repo has project-scoped `grafana` and `portainer` MCP servers (`.mcp.json`) — see `~/.claude/references/mcp-catalog.md`.

## Related Repositories

- `~/src/melvyndekort/tf-aws` — Created the subaccount and bootstrapped OIDC
- `~/src/melvyndekort/tf-github` — OIDC role provisioning for this repo
- `~/src/melvyndekort/tf-cloudflare` — DNS and API tokens
- `~/src/melvyndekort/router-events` — Source of device data (DHCP events)
