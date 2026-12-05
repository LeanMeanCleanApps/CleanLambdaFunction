---
name: security-defaults
description: What this Lambda function does to be safe by default - IAM on direct invocations, throttling on the public HTTP API routes, and where an authorizer would go. Use when adding an HTTP route, changing throttling or access, or asked whether the function is safe to deploy.
metadata:
  scope: presentation
---

# Security defaults (Lambda Function)

## The rule

The function has no authentication code of its own. AWS does the guarding, in `src/Presentation/serverless.template`, so keep it there rather than checking callers in a handler.

| Protection | Where | Default |
| --- | --- | --- |
| Direct invocations | AWS IAM | Only callers with `lambda:InvokeFunction` |
| HTTP API routes | `Globals.HttpApi.DefaultRouteSettings` | Public, throttled to 50 requests a second, bursts of 100 |
| Compose ports on `127.0.0.1` | `docker-compose.yml` (`docker-and-compose`) | Always |

The HTTP routes are read only and public on purpose, so a browser or `curl` can call them. The throttle is there so a busy caller can't run up the bill. It applies to every route on the stack's implicit HTTP API, so a new `[HttpApi]` function gets it without anything else.

## Steps

1. Change the limits in `Globals.HttpApi.DefaultRouteSettings`. Lambda Annotations rewrites the functions in `serverless.template` on build but leaves `Globals` alone.
2. To require a token, add a JWT authorizer to the HTTP API in `serverless.template` (see the AWS guide for HTTP API JWT authorizers) rather than reading headers in a handler.
3. Check the template still deploys: `cfn-lint src/Presentation/serverless.template`, if you have it, runs the same transform CloudFormation does.

## Check

- [ ] New HTTP routes go on the stack's HTTP API, so the throttle covers them.
- [ ] Nothing in a handler decides who may call it.
