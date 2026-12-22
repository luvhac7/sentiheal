# SentiHeal AWS Architecture

![SentiHeal AWS Architecture](images/aws-architecture.svg)

[High-resolution PNG diagram](images/aws-architecture.png)

## Deployment Status

This diagram describes an optional backend that can be deployed from
`infra/template.yaml`; it is not currently provisioned. The repository's GitHub Actions
workflow builds and publishes the static frontend only. GitHub Pages (or a separately
configured Netlify site) does not deploy the AWS resources.

The template does not create a database, persist chat transcripts, detect crises, notify
contacts, dispatch emergency services, or create cross-account backups.

## Overview

When deployed, this serverless design connects the React/TypeScript single-page
application to an authenticated Amazon Bedrock chat backend through Cognito, AppSync,
and Lambda. The Lambda handler is stateless and sends only the current message to the
model; no conversation history is persisted by the application.

## Components

| Component | Resource / Config | Responsibility |
| --- | --- | --- |
| **GitHub Actions** | `.github/workflows/deploy.yml` | Installs dependencies, runs backend unit tests, builds `dist/`, and deploys to GitHub Pages. |
| **GitHub Pages / Netlify** | `dist/`, `netlify.toml` | Hosts the static Vite SPA bundle. |
| **Amazon Cognito User Pool** | `SentiHealUserPool` | Email sign-up, verification, account recovery, and strong password policy (12+ chars, upper, lower, number, symbol). |
| **Cognito User Pool Client** | `SentiHealUserPoolClient` | Public web client (`GenerateSecret: false`) using `ALLOW_USER_SRP_AUTH` and `ALLOW_REFRESH_TOKEN_AUTH`. |
| **AWS AppSync** | `SentiHealGraphQLApi` | Cognito-authorized GraphQL API exposing `Query.apiStatus` and `Mutation.sendMessage`. |
| **AWS Lambda** | `ChatResolverFunction` | Node.js 22.x resolver (512 MB, 25s timeout, reserved concurrency cap) validating input and invoking Bedrock. |
| **Amazon Bedrock** | `ConverseCommand` | Generates concise responses using the configured `BEDROCK_MODEL_ID` (`maxTokens: 300`, `temperature: 0.3`). |
| **AWS IAM** | `AppSyncLogsRole`, `ChatResolverInvokeRole` | Scoped least-privilege roles for CloudWatch logging, Lambda invocation, and `bedrock:InvokeModel`. |
| **Amazon CloudWatch Logs** | AppSync + Lambda log groups | Error-level AppSync logs (`ExcludeVerboseContent: true`) and structured Lambda JSON error logs. |
| **AWS X-Ray** | `XrayEnabled: true` | Distributed request tracing across AppSync operations. |
| **AWS SAM / CloudFormation** | `infra/template.yaml` | Defines and provisions all AWS resources and stack outputs. |

## Request & Deployment Flow

1. **GitHub Actions → GitHub Pages** — Builds and publishes the static frontend artifact (`dist/`).
2. **GitHub Pages → SentiHeal Web UI** — Delivers the React 18 / TypeScript / Vite application to the browser.
3. **SentiHeal Web UI → Authentication** — Signs users in via AWS Amplify against Amazon Cognito using SRP and obtains a JWT ID token.
4. **SentiHeal Web UI → AWS AppSync** — Sends `Mutation.sendMessage` with the message payload and Cognito ID token in the `authorization` header.
5. **Authentication → AWS AppSync** — Validates the JWT signature and claims against the Cognito User Pool.
6. **AWS AppSync → AWS Lambda** — Routes the mutation through the `ChatResolver` unit resolver using `ChatResolverInvokeRole`.
7. **AWS Lambda → Amazon Bedrock** — Enforces the 2,000-character limit and calls `ConverseCommand` with the server-side model ID and system prompt.
8. **AppSync / Lambda → Amazon CloudWatch Logs** — AppSync writes error-level logs with verbose content excluded. The Lambda writes a fixed event marker, request ID, and provider error name on model failure; it does not log the message.
9. **AWS AppSync → AWS X-Ray** — Records trace segments for GraphQL API calls.
10. **AWS SAM / CloudFormation → AWS Account** — Provisions and updates the stack defined in `infra/template.yaml`.

## SAM Parameters

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `BedrockModelId` | `String` | Required | Foundation model ID enabled in the deployment account and region. |
| `ChatMaxConcurrentExecutions` | `Number` | `5` | Reserved concurrency limit (`1–20`) for `ChatResolverFunction`. |

## Stack Outputs

| Output | Description |
| --- | --- |
| `GraphQLUrl` | AppSync GraphQL endpoint (`VITE_APPSYNC_GRAPHQL_URL`). |
| `UserPoolId` | Cognito User Pool ID (`VITE_COGNITO_USER_POOL_ID`). |
| `UserPoolClientId` | Cognito Web Client ID (`VITE_COGNITO_USER_POOL_CLIENT_ID`). |
| `Region` | Deployment AWS region (`VITE_AWS_REGION`). |

## Deployment Commands

```bash
sam build --template-file infra/template.yaml
sam deploy --guided --template-file .aws-sam/build/template.yaml --capabilities CAPABILITY_IAM
```

To remove the stack and its provisioned resources:

```bash
sam delete --stack-name <stack-name>
```

## Safety and Data Handling

- Cognito stores the email address used to create an account. SentiHeal has no
  self-service account deletion; an AWS administrator must remove the account or user
  pool.
- The frontend requires explicit consent before cloud-chat requests. The browser sends
  only the current message; the Lambda code does not retain chat transcripts.
- Mood, CBT, family, and safety-plan UI state is local/sample data and is not stored in
  AWS by this template.
- Crisis resources are direct, user-initiated links. The app does not perform risk
  assessment, emergency monitoring, notification, or dispatch.
- This design is not a HIPAA or clinical-compliance certification. Do not send real
  health information or identifying details in chat.
- The template does not provide per-user rate limits, bot/abuse controls, cost alarms,
  or a production incident-response process. Add and test those controls before public
  deployment.
