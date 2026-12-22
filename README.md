# SentiHeal

A mental-wellness interface prototype with an optional serverless chat backend built
with **React 18**, **TypeScript**, **AWS AppSync**, **Amazon Cognito**, **AWS Lambda**,
and **Amazon Bedrock**.

> SentiHeal is not a healthcare provider, medical device, or crisis service. The AWS
> backend described below is optional and is not deployed by the GitHub Pages workflow.
> Do not send health details in chat.

## Features

- **Supportive chat** — Cognito-authenticated Bedrock responses when the backend is
  deployed and configured. Local sample replies are available only when
  `VITE_DEMO_MODE=true`; otherwise an unconfigured cloud chat is disabled.
- **Mood tracker** — Local UI state and sample data; entries are not saved to an account.
- **CBT exercises** — Example reflection and grounding activities, not a treatment plan
  or clinician-reviewed care.
- **Emergency support** — Direct U.S. call/text links and official resource sites. The app
  does not detect crises, notify contacts, or dispatch emergency services.
- **Family Connect** — Sample profiles and local-only controls; invitations and updates
  are not sent to anyone.
- **Voice support** — Microphone UI only; speech recognition is not connected.

## Screenshots

These are UI captures with illustrative content. They do not demonstrate live backend
services, clinical monitoring, data persistence, or privacy/compliance controls.

<p align="center">
  <img src="https://github.com/user-attachments/assets/b53fb75c-70a5-4c14-a86f-9341829223c9" width="48%" alt="SentiHeal screenshot 1" />
  <img src="https://github.com/user-attachments/assets/443753b8-342b-4b42-9f0b-3e508cdcdb2c" width="48%" alt="SentiHeal screenshot 2" />
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/c083e652-de9d-4de0-a886-757e06c4e403" width="48%" alt="SentiHeal screenshot 3" />
  <img src="https://github.com/user-attachments/assets/b7f55b5b-4faa-4964-88f5-c09ddf971941" width="48%" alt="SentiHeal screenshot 4" />
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/bb604c80-17be-406f-b3c4-829ac31144db" width="48%" alt="SentiHeal screenshot 5" />
  <img src="https://github.com/user-attachments/assets/467ee12a-13a6-4bb5-b97c-c8220bf3414b" width="48%" alt="SentiHeal screenshot 6" />
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/77a8aad1-1e98-4adf-91dc-25c6625b7ce8" width="48%" alt="SentiHeal screenshot 7" />
  <img src="https://github.com/user-attachments/assets/21a64ea9-ccd4-49a9-80bf-a01f314552fa" width="48%" alt="SentiHeal screenshot 8" />
</p>

## AWS Architecture

![SentiHeal AWS Architecture](docs/images/aws-architecture.svg)

[View the high-resolution PNG](docs/images/aws-architecture.png).

See [docs/aws-architecture.md](docs/aws-architecture.md) for component details, GraphQL schema, IAM configuration, and request lifecycle.

### Architecture Flow

| Step | Flow | Description |
| --- | --- | --- |
| **1** | GitHub Actions → GitHub Pages | Runs backend tests (`npm run test:backend`), builds the Vite bundle (`npm run build`), and deploys `dist/` to GitHub Pages. |
| **2** | GitHub Pages → SentiHeal Web UI | Serves the React/TypeScript single-page application to the user's browser (also supports Netlify via `netlify.toml`). |
| **3** | SentiHeal Web UI → Authentication | Authenticates users against the Amazon Cognito User Pool using SRP (`ALLOW_USER_SRP_AUTH`) and retrieves a JWT ID token. |
| **4** | SentiHeal Web UI → AWS AppSync | Sends the `sendMessage` GraphQL mutation with the user's message and Cognito ID token in the `authorization` header. |
| **5** | Authentication → AWS AppSync | AppSync verifies the Cognito User Pool JWT before allowing access to `Query.apiStatus` or `Mutation.sendMessage`. |
| **6** | AWS AppSync → AWS Lambda | Invokes `ChatResolverFunction` (Node.js 22.x) through `ChatResolverInvokeRole` using a direct Lambda unit resolver. |
| **7** | AWS Lambda → Amazon Bedrock | Validates the message (max 2,000 chars) and calls Bedrock `ConverseCommand` with `maxTokens: 300` and `temperature: 0.3`. |
| **8** | AppSync / Lambda → CloudWatch Logs | Records AppSync error-level logs (`ExcludeVerboseContent: true`) and Lambda failure metadata (`event=bedrock_chat_failed`, `requestId`, `errorName`). |
| **9** | AWS AppSync → AWS X-Ray | Captures distributed request traces (`XrayEnabled: true`) across GraphQL execution. |
| **10** | AWS SAM / CloudFormation → AWS Account | Provisions Cognito, AppSync, IAM roles, Lambda, and Bedrock permissions from `infra/template.yaml`. |

The architecture is a deployment reference, not a running cloud environment. The
template includes no database, transcript persistence, automated crisis workflow, SNS
notifications, or cross-account backup.

## Safety and Data Handling

- Cloud chat sends the current message through AppSync and Lambda to Bedrock after
  sign-in and explicit consent; the API does not save chat transcripts.
- Cognito stores the email used to sign up. SentiHeal has no in-app account deletion;
  an AWS administrator must remove the account or user pool.
- Mood, CBT, family, and safety-plan screens use sample or in-memory state and are not
  connected to a care team.
- Crisis-resource links open the user's dialer or messaging app; the user must choose to
  contact the service. The app does not monitor emergencies.
- No HIPAA, clinical-validation, end-to-end-encryption, or legal-compliance claim is
  made. Do not enter real health information or identifying details into chat.
- The template does not include per-user throttling, bot/abuse controls, or cost alarms;
  add and test those controls before public deployment.

## Tech Stack

| Layer | Technology |
| --- | --- |
| Frontend | React 18, TypeScript, Vite 5, Tailwind CSS, shadcn/ui, Radix UI |
| Auth Client | AWS Amplify v6 (`@aws-amplify/ui-react`, `aws-amplify/auth`) |
| Authentication | Amazon Cognito User Pools (email sign-up, SRP, 12+ char password policy) |
| API | AWS AppSync GraphQL (`Query.apiStatus`, `Mutation.sendMessage`) |
| Compute | AWS Lambda (Node.js 22.x, 512 MB, 25s timeout, reserved concurrency limit) |
| Generative AI | Amazon Bedrock (`@aws-sdk/client-bedrock-runtime` Converse API) |
| Security | AWS IAM least-privilege roles (`AppSyncLogsRole`, `ChatResolverInvokeRole`, `bedrock:InvokeModel`) |
| Observability | Amazon CloudWatch Logs, AWS X-Ray |
| Infrastructure | AWS SAM / AWS CloudFormation (`infra/template.yaml`) |
| Hosting & CI/CD | GitHub Actions (`.github/workflows/deploy.yml`), GitHub Pages, Netlify (`netlify.toml`) |

## Project Structure

```text
sentiheal/
├── .github/workflows/deploy.yml    # Build, test, and GitHub Pages deploy pipeline
├── backend/chat/
│   ├── index.mjs                   # Lambda resolver handler (Bedrock Converse API)
│   ├── index.test.mjs              # Node.js built-in test runner unit tests
│   └── package.json
├── docs/
│   ├── aws-architecture.md         # Detailed AWS architecture reference
│   └── images/
│       ├── aws-architecture.svg    # Vector AWS architecture diagram
│       └── aws-architecture.png    # High-resolution raster diagram (2x)
├── infra/
│   └── template.yaml               # AWS SAM / CloudFormation template
├── src/
│   ├── components/
│   │   ├── AIChat.tsx              # Cognito auth + chat UI
│   │   ├── CBTExercises.tsx        # CBT grounding & reflection tools
│   │   ├── EmergencySupport.tsx    # Crisis support links
│   │   ├── FamilyConnect.tsx       # Family contact profiles UI
│   │   ├── MoodTracker.tsx         # Mood logging & charts
│   │   └── ui/                     # shadcn/ui primitives
│   ├── lib/
│   │   ├── aws.ts                  # Amplify / Cognito configuration
│   │   └── chat-api.ts             # AppSync GraphQL client
│   └── pages/
│       └── Index.tsx               # Main application view router
├── .env.example
├── netlify.toml
├── package.json
└── vite.config.ts
```

## Prerequisites

- **Node.js 20+** and **npm**
- **AWS CLI** and **AWS SAM CLI** (for backend deployment)
- An AWS account with Amazon Bedrock model access enabled in the target region

## Local Setup

```bash
git clone https://github.com/luvhac7/sentiheal.git
cd sentiheal
npm ci
cp .env.example .env.local
npm run dev
```

## Scripts

```bash
npm run dev            # Start Vite development server
npm run test:backend   # Run Lambda handler unit tests (node --test)
npm run build          # Build production static bundle into dist/
npm run preview        # Preview the production build locally
npm run lint           # Run ESLint across the repository
```

## Backend Deployment (AWS SAM)

1. Build and deploy the SAM stack:

   ```bash
   sam build --template-file infra/template.yaml
   sam deploy --guided --template-file .aws-sam/build/template.yaml --capabilities CAPABILITY_IAM
   ```

2. Enter the stack name, AWS region, `BedrockModelId`, and optional `ChatMaxConcurrentExecutions` (default `5`, range `1–20`).

3. Capture the CloudFormation stack outputs:

   | Stack Output | Frontend Variable |
   | --- | --- |
   | `Region` | `VITE_AWS_REGION` |
   | `GraphQLUrl` | `VITE_APPSYNC_GRAPHQL_URL` |
   | `UserPoolId` | `VITE_COGNITO_USER_POOL_ID` |
   | `UserPoolClientId` | `VITE_COGNITO_USER_POOL_CLIENT_ID` |

## Environment Configuration

Configure these variables in `.env.local` for local cloud integration or under **GitHub → Settings → Secrets and variables → Actions → Variables** for GitHub Pages builds:

| Variable | Description | Default |
| --- | --- | --- |
| `VITE_DEMO_MODE` | Set `true` for local sample replies or `false` for AWS backend | `true` |
| `VITE_AWS_REGION` | AWS region from SAM output `Region` | — |
| `VITE_APPSYNC_GRAPHQL_URL` | AppSync endpoint from SAM output `GraphQLUrl` | — |
| `VITE_COGNITO_USER_POOL_ID` | Cognito User Pool ID from SAM output `UserPoolId` | — |
| `VITE_COGNITO_USER_POOL_CLIENT_ID` | Cognito Web Client ID from SAM output `UserPoolClientId` | — |

These `VITE_*` values are public frontend identifiers, not credentials. Never put AWS
access keys or other secrets in frontend variables.

## GraphQL API

```graphql
schema {
  query: Query
  mutation: Mutation
}

type Query {
  apiStatus: String!
}

input ChatInput {
  message: String!
}

type ChatResponse {
  reply: String!
}

type Mutation {
  sendMessage(input: ChatInput!): ChatResponse!
}
```

Both operations require a valid Amazon Cognito User Pool JWT in the `authorization` header.

## CI/CD

Pushes to `main` (or manual `workflow_dispatch` triggers) run `.github/workflows/deploy.yml`:

1. Checks out the repository and configures Node.js 20.
2. Runs `npm ci`, `npm run test:backend`, and `npm run build` with `VITE_*` repository variables.
3. Enables GitHub Pages, uploads `dist/`, and deploys it.

Add a repository Actions secret named `PAGES_TOKEN` with Pages write access so the
workflow can enable Pages when it has not been enabled yet. The deployment itself uses
the workflow's `GITHUB_TOKEN`.

Netlify deployment is also configured via `netlify.toml` with SPA fallback routing to `/index.html`.
