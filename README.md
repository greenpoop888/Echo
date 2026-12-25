# Echo

A full-stack friendship discovery web application that introduces users to one compatible person per day through profile-based matching, mutual consent, and asynchronous messaging.

Instead of presenting an unlimited list of potential friends, Echo uses a scheduled matching process to curate a daily recommendation. Users complete a profile questionnaire, review their suggested match, and independently decide whether to accept or pass. A mutual acceptance creates a friendship and unlocks the messaging experience in the frontend.

> **Project status:** Echo is a four-person academic team project and a functional proof of concept. The current `main` branch includes an Angular frontend, Node.js REST API, MongoDB persistence, Firebase Google sign-in, an in-process daily scheduler, S3 image uploads, and Azure deployment workflows. It is intended for learning and demonstration, not unrestricted production use.

## Overview

Echo has four primary user-facing features:

- **Account and profile management:** Sign in with Google, complete a structured questionnaire, edit personal information, and upload a profile picture.
- **Daily friend discovery:** Receive up to one recommendation per matching run based on shared answers and interests, availability, and recent pass history.
- **Mutual consent:** Independently like or pass on a recommendation. A mutual like creates a friendship.
- **Messaging:** Browse friends and their latest messages, retrieve conversation history, and send text messages through REST endpoints.

The project explores a practical trade-off between computing compatibility on demand and maintaining precomputed similarity scores, as well as scheduling, data consistency, and integrating services across cloud providers.

## Architecture

```mermaid
flowchart LR
    User[User] --> Web[Angular Web App]
    Web -->|Google sign-in| Firebase[Firebase Authentication]
    Web -->|REST requests using application user ID| API[Express API]
    API --> DB[(MongoDB)]
    API -->|Presigned PUT URL| Web
    Web -->|Direct image upload| S3[(Amazon S3)]
    API -->|User model hooks| Score[Similarity Score Calculation]
    Score --> DB
    Cron[node-cron Daily Scheduler] --> Match[Matching Service]
    Match --> DB

    subgraph Azure[Azure App Service deployment]
        API
        Score
        Cron
        Match
    end
    Actions[GitHub Actions] -->|Build and deploy| Azure
```

The Angular browser build can be served by Express from `server/dist/client/browser`, so the UI and API can share an origin. The scheduler runs inside the Node.js application rather than as an independent cloud service.

### Request and data flow

1. The Angular frontend signs a user in through Firebase Authentication using Google as the identity provider.
2. The frontend sends the Firebase UID and basic account attributes to the Express API. The API looks up or creates the corresponding MongoDB user and returns the application profile.
3. Profile updates are persisted in MongoDB. Mongoose model hooks initiate similarity-score recalculation when updates include matching-related fields.
4. A daily cron job queries users, their existing friendships, recent pass decisions, and stored scores to build one-to-one recommendations.
5. Users respond independently. On mutual acceptance, the API updates the match result, adds each user to the other's friends list, and initializes the conversation with an empty message record.
6. The messaging page retrieves friends and paginated messages through REST requests. For profile pictures, the API generates a time-limited S3 upload URL, allowing the browser to send the file directly to S3.

> **Security boundary:** The frontend implements Firebase sign-in, but the existing Express API does not verify Firebase ID tokens. Authentication in the browser is not equivalent to backend authentication or authorization. See [Known Limitations and Next Steps](#known-limitations-and-next-steps).

## Tech Stack

| Layer | Technologies | Role |
| --- | --- | --- |
| Frontend | Angular 20.3, TypeScript 5.9, RxJS 7.8, Bootstrap 5.3 | Profile, matching and messaging UI |
| Backend | Node.js, Express 5.1 | REST API and static frontend hosting |
| Database | MongoDB, Mongoose 8.19 | Document models, queries, persistence and model hooks |
| Authentication | Firebase Web SDK 11.10, Google sign-in | Client-side account authentication |
| Scheduling | node-cron 4.2 | Daily matching at midnight Pacific time |
| File storage | Amazon S3, AWS SDK for JavaScript v2 | Presigned profile-picture uploads |
| API documentation | Swagger UI, swagger-jsdoc, OpenAPI 3.0 | Interactive REST API reference |
| Testing | Jest 30, Supertest, Jasmine, Karma | Backend route tests and Angular test tooling |
| Deployment | GitHub Actions, Azure App Service, Node.js 22 | Automated application deployment configuration |

Versions reflect the dependency ranges and workflow configuration checked into the repository, rather than a guarantee of the versions currently deployed.

## Key Features

### Account and profile management

- Sign in and sign out using Firebase Google Authentication.
- Create an application user on first successful account lookup and direct new users to profile completion.
- Maintain a profile with location, language, occupation, personality, interests, biography, preferences and other personal attributes.
- Use an Angular reactive form to edit profile information.
- Upload profile pictures directly to S3 with a presigned URL generated by the API.

### Similarity scoring

- Compute and store compatibility scores for pairs of users.
- Give each matching scalar answer one point, and give one point if the users share at least one interest.
- Use a consistent ordering of the two MongoDB user IDs when upserting a score.
- Recalculate scores involving a user when relevant profile fields are supplied in an update, rather than intentionally recomputing every pair during each daily job.

### Daily matching

- Trigger the matching job at midnight in `America/Los_Angeles` using `node-cron`.
- Select the highest-scoring available candidate for each user in sequence.
- Keep an in-memory set of users already matched during the run.
- Exclude the user themselves, existing friends and candidates whom the current user passed on within the previous seven days.
- Persist the generated matches with pending responses; users without eligible scored candidates may receive no recommendation.

### Mutual consent and friendship

- Display the recommended user's profile and common interests or preferences.
- Record each user's response independently as `pending`, `like` or `pass`.
- Update the overall match result to `success` when both users like each other, or to `failed` when a user passes.
- Add successful matches to both users' friend lists.
- Present friends as available messaging contacts in the frontend.

### Messaging

- List friends with their most recent message and message time.
- Retrieve conversation history between two users in both directions.
- Paginate history using a default page size of 20 messages and display each returned page chronologically.
- Send text messages through a REST API and update the sender's interface optimistically.

Messaging is intentionally implemented as a lightweight message board, not a real-time chat system. New incoming messages are retrieved on API fetches rather than pushed over a WebSocket connection.

## Data Model

The application uses four primary Mongoose models. All include timestamps.

| Model | Main fields | Responsibility |
| --- | --- | --- |
| `User` | `_id`, `uid`, `email`, `name`, profile fields, `interests[]`, `friends[]` | Account identity, matching preferences and friendship references |
| `SimilarityScore` | `user1`, `user2`, `score` | Stored compatibility between a canonical pair of users |
| `Match` | `user1`, `user2`, `user1Response`, `user2Response`, `matchResult` | Daily recommendation and mutual-consent status |
| `Message` | `senderId`, `receiverId`, `content` | Individual stored messages |

```mermaid
erDiagram
    USER ||--o{ SIMILARITY_SCORE : "participates in"
    USER ||--o{ MATCH : "participates in"
    USER ||--o{ MESSAGE : "sends or receives"
    USER }o--o{ USER : "friends"
```

The pair-ordering convention is applied by application code. The current score schema does not declare a unique compound index on `user1` and `user2`, so database-enforced uniqueness is a future improvement. Daily matches are identified by user references and creation timestamps rather than a dedicated daily run identifier.

MongoDB was a course requirement. Document-based storage is useful for user profiles containing arrays and varied attributes, while the relationships among matches, messages and friends also provide a meaningful opportunity to evaluate relational storage and transactional guarantees.

## REST API

The following routes are mounted by `server/server.js`:

| Method | Endpoint | Purpose |
| --- | --- | --- |
| POST | `/api/auth/verify_user` | Find or create an application user from submitted Firebase account attributes |
| GET | `/api/auth/user/:uid` | Retrieve a user by Firebase UID |
| GET | `/api/user/:_id` | Retrieve a profile by MongoDB ID |
| PUT | `/api/user/:_id` | Update a profile |
| GET | `/api/user/friend-list/:_id` | Return friends with latest-message metadata |
| GET | `/api/match/:_id` | Retrieve today's recommendation and shared profile attributes |
| PATCH | `/api/match/:_id` | Submit a like or pass response |
| GET | `/api/message` | Retrieve paginated messages using `user1Id`, `user2Id`, `page` and `limit` query parameters |
| POST | `/api/message` | Create a message using `senderId`, `receiverId` and `content` |
| GET | `/api/upload/presigned-url` | Generate an S3 upload URL using `fileName` and `fileType` query parameters |

Interactive documentation is served at `/api-docs`. The checked-in Swagger configuration advertises port 3000, while the current Express default is 8080; select or update the server URL to match the running instance.

These are prototype interfaces. The user identifiers provided by the client are not verified identities, and the routes must not be exposed to untrusted users before server-side authorization is added.

## Getting Started

### Prerequisites

- Node.js 22 and npm (matching the deployment workflows).
- A local MongoDB instance or an isolated development database.
- A Firebase project with a registered web app and Google Authentication enabled.
- Optional: an AWS account, S3 bucket, and scoped credentials for profile-image uploads.
- Optional: an Azure App Service environment for cloud deployment.

> **Security and cost warning:** Never use an existing production or shared database for local development or seeding. The checked-in server and seed script currently contain a database URI fallback; remove that fallback locally, make the connection string required, and rotate any credentials that were committed before sharing or deploying this repository. Do not commit `.env` files, AWS secrets, database passwords, or Firebase service-account credentials. AWS and Azure resources may incur charges.

### Repository layout

```text
.
├── .github/
│   └── workflows/          # Two Azure App Service deployment workflows
├── client/                 # Angular application
│   ├── angular.json
│   ├── package.json
│   └── src/
│       ├── app/
│       │   ├── components/ # Shared header
│       │   ├── guards/     # Client-side authentication guard
│       │   ├── pages/      # Auth, profile, home, match and chat pages
│       │   └── shared/     # Authentication and file-upload services
│       ├── assets/
│       └── environments/   # API URL and Firebase web configuration
├── server/                 # Express application
│   ├── cron/               # Scheduled daily matching service
│   ├── models/             # Mongoose schemas and similarity hooks
│   ├── routes/             # Authentication, user, match, message, upload
│   ├── dummy_data/         # Development seed fixtures
│   ├── dist/client/        # Checked-in browser build served by Express
│   ├── tests/
│   │   ├── routes/         # Mocked API route tests
│   │   └── production/     # Tests targeting a deployed Azure instance
│   ├── jest.config.js
│   ├── package.json
│   ├── seed.js
│   ├── server.js
│   └── swagger.js
├── package.json            # Root installation/build and start scripts
└── README.md
```

### Install dependencies

Clone the repository using an account with access:

```bash
git clone https://github.com/greenpoop888/Echo.git
cd Echo

# Install each package explicitly. Skip the root postinstall build until configured.
npm ci --ignore-scripts
npm --prefix server ci
npm --prefix client ci
```

The repository has separate root, server and client package manifests and lockfiles. The root package supplies AWS SDK v2, while the server package contains backend dependencies. Install both. The existing root `npm run install:all` command also installs dependencies, but its root installation triggers a frontend build before configuration.

### Configure the backend

Create a `.env` file at the repository root:

```dotenv
MONGO_URI=mongodb://127.0.0.1:27017/echo_dev
PROD_PORT=8080

# Required only when using the S3 upload feature.
AWS_REGION=<your-bucket-region>
S3_BUCKET_NAME=<your-development-bucket>
AWS_ACCESS_KEY_ID=<your-development-access-key>
AWS_SECRET_ACCESS_KEY=<your-development-secret-key>
```

Use temporary or tightly scoped credentials for development. The existing S3 client reads credential environment variables; workload identity or an appropriate IAM role is preferable for future deployment.

### Configure Firebase

Create a Firebase web application, enable Google as a sign-in provider, and allow the local/deployed application origins in the project's authentication settings.

Populate the checked-in placeholder configuration in `client/src/environments/environment.ts` with your own Firebase web configuration:

```typescript
export const environment = {
  production: true,
  apiUrl: '/api',
  firebase: {
    apiKey: '<firebase-web-api-key>',
    authDomain: '<project-id>.firebaseapp.com',
    projectId: '<project-id>',
    storageBucket: '<firebase-storage-bucket>',
    messagingSenderId: '<sender-id>',
    appId: '<app-id>'
  }
};
```

Firebase web configuration is distinct from private Admin SDK credentials. Do not place service-account credentials or AWS keys in frontend source.

### Run the application locally

#### Option A: Single-origin build

The current source uses a relative API URL (`/api`). A single-origin deployment avoids needing a separate Angular development proxy. Build the frontend and copy the generated browser assets into the directory that Express actually serves.

Run these commands from the repository root:

```bash
npm --prefix client run build

# Bash / Git Bash: refresh the served browser assets.
mkdir -p server/dist/client/browser
cp -R client/dist/client/browser/. server/dist/client/browser/

npm start
```

For PowerShell, replace the two copy commands with:

```powershell
New-Item -ItemType Directory -Force server/dist/client/browser | Out-Null
Copy-Item -Path client/dist/client/browser/* -Destination server/dist/client/browser -Recurse -Force
```

Open <http://localhost:8080> for the application and <http://localhost:8080/api-docs> for the Swagger UI.

The build-copy step is necessary because the Angular build output and Express static directory are different in the checked-in configuration. For a clean deployment, remove stale generated assets in the deployment staging directory before copying the new build.

#### Option B: Separate frontend and backend development servers

Start the backend with automatic restart:

```bash
npm --prefix server run dev
```

In the `client/` directory, create a local development-only file named `proxy.conf.json`:

```json
{
  "/api": {
    "target": "http://localhost:8080",
    "secure": false,
    "changeOrigin": true
  }
}
```

Then start Angular with that proxy:

```bash
cd client
npm start -- --proxy-config proxy.conf.json
```

Open <http://localhost:4200>. The proxy is a suggested local setup; a proxy file is not currently checked in. The old root README refers to a root `dev` script, but the current root package only defines `start`, `postinstall` and `install:all`.

### Configure image uploads

The upload endpoint generates a signed S3 `PUT` request that expires after 300 seconds. Object keys are placed under `profile-pictures/`. The browser uploads directly to S3 using the file's content type and then stores the returned object URL in the profile.

For this feature to work:

- Configure the S3 bucket and scoped upload credentials in the root `.env`.
- Configure bucket CORS to permit `PUT` from the chosen frontend origin.
- Establish an explicit image-read strategy. The current frontend uses the returned ordinary S3 URL, so objects need to be readable through that URL or the application must be changed to use an authorized retrieval path.

Do not broadly enable public access just to make image display work. For a production implementation, choose a private bucket with authorized delivery or a deliberately scoped public image distribution, with file type, size and ownership validation.

### Seed development data

The seed script uses fixtures under `server/dummy_data/` and can generate sample users, scores, matches and messages.

> **Destructive operation:** `server/seed.js` deletes the contents of the User, SimilarityScore, Match and Message collections before loading fixtures. Run it only after verifying that `MONGO_URI` points to a disposable database and removing the hardcoded fallback. It is not a production migration.

```bash
node server/seed.js
```

The normal server starts its scheduler after connecting to MongoDB. A daily matching run also deletes existing match records from the current day before generating new matches; avoid running multiple app instances or rerunning the seed/job against real user data.

### Deploy to Azure

Two GitHub Actions workflows are checked in:

| Workflow | Build environment | Target |
| --- | --- | --- |
| `.github/workflows/main_echoproject.yml` | Ubuntu, Node.js 22 | Azure Web App, EchoProject |
| `.github/workflows/main_echoprojectwins.yml` | Windows, Node.js 22 | Azure Web App, EchoProjectWins |

Both are configured to trigger on pushes to `main` and manual dispatch. They install root dependencies, invoke root build/test scripts if present, upload an artifact, authenticate to Azure using OIDC, and deploy via `azure/webapps-deploy`.

For a reproducible deployment, adapt the existing workflows or build a staging artifact that:

1. Installs root, server and client dependencies.
2. Supplies the correct Firebase web configuration before building the frontend.
3. Builds Angular and copies the browser output into `server/dist/client/browser`.
4. Runs the isolated test suites explicitly.
5. Configures `MONGO_URI`, port and optional S3 settings in App Service application settings; ensure the application listens on the port expected by the host (the current source reads `PROD_PORT`, not `PORT`).
6. Starts the Express application using the root `npm start` command and verifies the frontend, API and scheduler.
7. Uses an explicit deployment environment, scoped credentials and one elected scheduler instance.

The checked-in workflows do not currently perform all of these steps: root `build` and `test` scripts are absent, server dependencies are not explicitly installed by the workflow, and there is no explicit copy of fresh Angular output to the served directory. The repository contains a checked-in browser build, which can otherwise become stale. Cloud resources, live deployments and successful workflow execution are not assumed to be available.

## Technical Challenges

### Precomputing similarity scores

An initial design could compare every user's questionnaire answers with all other users each day. Echo instead persists scores and updates the affected pairs on profile changes, based on the expectation that users change their matching preferences infrequently.

The implementation in `server/models/User.js` uses the following matching fields:

```text
state, language, occupation, mbti, interests, personality,
food, vibe, music, movie, weather, friendQuality
```

Each equal scalar field contributes one point. The interests array contributes one point if its intersection with the other user's interests is nonempty, regardless of how many interests overlap. For example, matching language, music preference, and at least one interest contributes three points. The current equality comparison may count two missing scalar values as equal; explicitly excluding unanswered fields is a useful refinement.

For each other user, the application orders the two IDs and performs a score upsert:

```javascript
await SimilarityScore.findOneAndUpdate(
  { user1: userA._id, user2: userB._id },
  { score: compatibility.score },
  { upsert: true, new: true, runValidators: true }
);
```

The post-save and post-update hooks initiate recalculation asynchronously. A profile update containing a matching field can trigger recalculation even if that field's value has not changed; the hooks do not guarantee completion before the API response.

With N users and Q questionnaire fields, one full recalculation for a changed user requires roughly O(NQ) comparisons, plus up to N - 1 pair-document writes. Materializing every pair requires N(N - 1)/2 records: at 100,000 users that is approximately five billion records. Precomputation is therefore a deliberate trade-off between repeated read-time computation, write amplification and storage.

### Building one-to-one daily recommendations

The implementation in `server/cron/dailyMatch.js` uses a greedy algorithm:

1. Load users and determine the current day's start and the seven-day lookback.
2. Delete existing matches created today.
3. Visit the loaded users sequentially, skipping IDs already present in the matched-user set.
4. Find eligible candidates by excluding the current user, existing friends, already matched users and recent candidates the current user passed on.
5. Retrieve stored pair scores and choose the candidate with the highest score.
6. Add both users to the set, collect the match, and insert the generated batch after the loop.

The set prevents repeat assignments within a single successful execution. It does not coordinate multiple scheduler instances. The underlying user and score queries have no explicit sort order, so ties are resolved by the first eligible result encountered, not a guaranteed alphabetical order.

This greedy selection is straightforward and prioritizes compatibility for the current user, but it does not guarantee a globally optimal matching. For example, the highest individual edge can leave two other users with a weak or unavailable match. A deterministic tie-break, fairness constraints, or maximum-weight matching could be evaluated against the product goal.

The cron schedule explicitly uses Pacific time; the date-boundary calculations use JavaScript's local server time. A production implementation should make the scheduler, match queries and run dates use the same explicit business timezone.

### Handling mutual consent

The `Match` model stores two independent response fields and an aggregate result. The API first saves the user's response and reloads the match to assess whether the two responses form a successful match.

| User A | User B | Intended result |
| --- | --- | --- |
| Pending | Pending | Pending |
| Like | Pending | Pending |
| Pending | Like | Pending |
| Like | Like | Success; create friendship |
| Pass | Any | Failed |
| Any | Pass | Failed |

These states describe the intended interaction, not an enforced terminal-state machine. The implementation performs separate writes for the response, aggregate result, friend lists and initial message, without a transaction. Concurrent requests or partial failures can leave these records inconsistent, and repeated requests can repeat side effects.

A future implementation should enforce allowed transitions, use conditional atomic updates, make friendship initialization idempotent, and use a small transaction where updates span several documents. It should not assume that a large daily batch and an individual consent transaction require the same recovery strategy.

### Decoupling image uploads from the API

Rather than sending profile-image bytes through Express, Echo asks the backend to issue a presigned S3 URL. The browser then uploads directly to the storage service. This reduces backend bandwidth and avoids handling file persistence inside the web server.

The URL is scoped to an object key, operation and expiry, but the existing signing route does not verify the caller's identity or ownership. A production version would enforce those checks, constrain upload size and content, generate safe object keys, validate uploaded files, and restrict IAM permissions.

### Keeping messaging simple

Real-time communication was not the primary goal of this academic project. The implementation uses REST queries and paginated message history instead of persistent WebSocket connections or continuous polling. This lets the application demonstrate the core discovery-to-friendship workflow with fewer moving parts, while accepting that a recipient will not immediately receive newly sent messages without another fetch.

A real-time extension could use authenticated WebSocket connections and persistent message IDs, while keeping MongoDB as the durable source of conversation history. Reconnection, authorization and message deduplication would need explicit handling.

## Testing & CI/CD

### Current test utilities

- Jest and Supertest route tests under `server/tests/routes/` cover user, match and message API scenarios with mocked Mongoose models.
- Jest is configured with global coverage thresholds of 70% for branches, functions, lines and statements. This is a target, not a claim that the current code meets it.
- Production-facing tests under `server/tests/production/` contain requests to an existing Azure URL, including a test that writes a message.
- Angular includes Jasmine/Karma test tooling and component/app spec files.
- Swagger documents the REST endpoints for manual exploration.
- GitHub Actions contains automated Azure deployment configurations as described above.

The application has primarily been validated through manual feature testing alongside the checked-in tests. No passing test count, current coverage percentage, deployment result, or load-test result is asserted here.

### Run isolated backend and frontend tests

The Express server skips the MongoDB connection, scheduler and listen call when `NODE_ENV=test`, allowing Supertest to exercise the exported app.

Run only the mocked route suite by default:

```bash
npm --prefix server test -- --runInBand tests/routes
```

To collect local route-test coverage:

```bash
npm --prefix server run test:coverage -- --runInBand tests/routes
```

Run the Angular test runner and build:

```bash
npm --prefix client test -- --watch=false --browsers=ChromeHeadless
npm --prefix client run build
```

A compatible Chrome/Chromium installation is needed for Karma's ChromeHeadless launcher.

> Do not run the entire backend Jest suite against the checked-in production test configuration: it targets an external deployment and may mutate data. Move these tests to an isolated staging environment or replace the hardcoded target with a configurable, disposable test environment before executing them.

### Recommended CI pipeline

1. Install dependencies with lockfiles and validate configuration using a disposable database and test credentials.
2. Run backend model and route tests, isolated MongoDB integration tests, and Angular application-specific tests.
3. Test daily matching with controlled inputs: no users, odd user counts, equal scores, existing friends, pass history, missing scores and concurrent execution.
4. Test consent transitions, concurrent likes, transaction failures and repeated requests.
5. Build the Angular application, prepare a clean deployment artifact, and smoke-test against a dedicated staging environment.
6. Deploy only after passing checks, with environment approvals and a documented rollback procedure.

## Known Limitations and Next Steps

The following items are proposed improvements, not functionality already delivered by the current repository.

### Authentication, authorization and privacy

- Verify Firebase ID tokens in Express using the Firebase Admin SDK. Derive the acting user's UID from verified claims rather than trusting client-provided IDs.
- Enforce profile ownership, match membership, and friendship-based authorization on message reads and writes. Validate allowed response values and prevent unauthorized state changes.
- Restrict user data returned from endpoints, validate request payloads, add rate limits, and configure restrictive production CORS and HTTPS.
- Remove credential fallbacks, rotate previously committed secrets, isolate cloud environments, and move sensitive settings to secure deployment configuration.
- Authenticate and authorize presigned uploads, validate file sizes and types, and establish a controlled image-access policy.

### Matching and score scalability

- Recalculate only when effective matching field values change. Track dirty users and coalesce updates before a batch, since scores are consumed primarily by the daily matching process.
- Use a canonical pair key and generate only affected unordered pairs. Avoid double-computing a pair when both users changed in the same batch.
- Explore incremental scoring from prior and final field values and indexed candidate groups. A field change should affect only pairs whose contribution changed; repeated updates must be idempotent.
- Evaluate candidate filtering or indexing strategies that avoid materializing every possible pair at larger scale.
- Add a unique compound index on `(user1, user2)` after deduplicating existing data. Evaluate lookup/sort indexes such as `(user1, score)` and `(user2, score)` using MongoDB execution plans and representative read/write workloads.
- Use explicit sorting and deterministic tie-breaks. Evaluate match quality and fairness rather than assuming greedy matches maximize the total score.

### Reliability and consistency

- Establish a durable daily run ID in a consistent timezone and atomically claim the run so that multiple instances cannot independently regenerate the same day's matches.
- Persist completed pairs and per-user assignments atomically, permitting retries to resume after a partial failure without deleting successful work. A unique pair key alone cannot prevent the same user from appearing in two distinct pairs.
- Use a stable input version or a suitably scoped snapshot read, subject to MongoDB deployment support, to avoid mixing updated and prior scores during a matching run.
- For parallel score workers, partition tasks by canonical pair and use version-checked, idempotent writes. Add retries, leases or durable job status where justified instead of relying on in-memory flags.
- Use conditional updates and transactions for friendship creation, and guard terminal match states against unintended repeated or conflicting responses.

### Observability and operations

- Monitor **traffic** (API requests, profile updates and candidate-pair workload), **errors** (API failures, failed score updates and scheduled runs), **latency** (API percentiles and matching duration), and **saturation** (CPU, memory, database connections and work backlog).
- Track matched and unmatched user counts, duplicate assignments, consent outcomes and cooldown violations as application-level signals.
- Add structured, privacy-conscious logs, job run status and alerts for missed matching deadlines.
- Use slow-query logs and MongoDB `explain("executionStats")` to identify unnecessary scans, in-memory sorts and repeated database round-trips before adding indexes or caching.
- Strengthen automated testing, deployment reproducibility and environment separation.

## License

The package manifests list ISC in their metadata, but no standalone repository license file is present. Confirm licensing and any team/course requirements before redistributing the source.

