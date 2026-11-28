# Deploy

<Where the hosted copy runs and what data it may hold.>

## Branches

| Branch | Purpose | Deploys? |
| --- | --- | --- |
| `main` | Integration | <yes / no> |
| `<deploy-branch>` | Hosted copy | yes |

## Services

| Service | What it runs | Build command | Start command | Health check |
| --- | --- | --- | --- | --- |
| `<api-service>` | API | `<command>` | `<command>` | `<path>` |
| `<web-service>` | Web | `<command>` | `<command>` | `<path>` |

## Variables

| Variable | Service | Value or source | Secret? |
| --- | --- | --- | --- |
| `<NAME>` | `<service>` | <value or where it comes from> | yes / no |

Never commit secret values; keep them in the host's variable store.

## Check a deploy

1. <Health check URL answers.>
2. <Main screen loads.>
3. <One write works end to end.>

## Rollback

<How to go back to the previous deploy.>
