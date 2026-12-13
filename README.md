:::writing{variant="document" id="63821"}

<div align="center">

# QUALYX

### AI-Powered Quality Assurance & Self-Healing Testing Platform

**Record â€¢ Analyze â€¢ Test â€¢ Diagnose â€¢ Improve**

An intelligent testing platform that combines browser automation, source-code analysis, AI-assisted diagnosis, and self-healing capabilities to improve software quality.

</div>

---

## 1. Overview

Qualyx is an AI-powered Quality Assurance (QA) and automated testing platform designed to simplify software testing and help developers identify and resolve application issues.

Traditional testing workflows often require developers to manually create test cases, execute them, investigate failures, and update broken selectors whenever application interfaces change.

Qualyx brings these activities together through an integrated platform that enables developers to record browser journeys, generate automated tests, execute them using Playwright, analyze application source code, diagnose failures, and receive intelligent repair suggestions.

The platform combines a browser extension, web dashboard, backend services, execution engine, and intelligence layer into one unified testing environment.

## 2. Key Features

### 2.1 Browser Journey Recorder
- Chrome extension built using Manifest V3.
- Records user interactions and browser journeys.
- Captures clicks, typing, selections, form interactions, and navigation.
- Sends recorded journeys to the Qualyx backend.
- Converts recorded interactions into automated test workflows.

### 2.2 Automated Test Generation and Execution
- Generates test steps from recorded journeys.
- Supports source-code-based test generation workflows.
- Executes browser tests using Playwright.
- Uses Chromium for browser automation.
- Provides execution results and failure information.
- Maintains test execution history.

### 2.3 Source Code Analysis
- Import projects using ZIP uploads.
- Import repositories through GitHub integration.
- Analyze entire projects or individual files.
- Identify potential code issues.
- Display findings and recommendations.
- Provide source-code analysis insights.

### 2.4 AI-Powered Explanations
- Configurable Large Language Model (LLM) integration.
- AI-assisted explanations for detected issues.
- Developer-friendly descriptions of potential failures.
- Recommendations to help developers understand and resolve problems.

### 2.5 Intelligent Failure Diagnosis
- Analyzes failed test executions.
- Helps identify locator-related failures.
- Supports diagnosis of application and frontend issues.
- Provides explanations and supporting failure information.

### 2.6 Self-Healing and Repair Suggestions
- Identifies potential broken-selector issues.
- Suggests alternative selectors and possible repairs.
- Supports repair proposal and validation workflows.
- Provides repair assistance to reduce manual debugging effort.

### 2.7 Analytics and History
- Dashboard for monitoring testing activities.
- Analysis history.
- Test execution history.
- Analytics overview and testing insights.
- Persistent storage of project and testing information.

### 2.8 Authentication and GitHub Integration
- User registration and login.
- Password validation.
- Authenticated application access.
- GitHub OAuth integration.
- Repository import functionality.

---

## 3. System Architecture

Qualyx follows a modular architecture in which individual components communicate through the backend.

```mermaid
flowchart TD
    A[Developer / User] --> B[Qualyx Dashboard]
    A --> C[Chrome Recorder Extension]

    B --> D[FastAPI Backend]
    C --> D

    D --> E[(PostgreSQL Database)]
    D --> F[Source Code Analysis]
    D --> G[Intelligence Layer]
    D --> H[Playwright Execution Engine]

    F --> I[ZIP / GitHub Import]
    G --> J[Failure Diagnosis]
    G --> K[Self-Healing]
    G --> L[LLM Explanations]

    H --> M[Chromium Browser]
    M --> N[Target Web Application]

    J --> D
    K --> D
    L --> D
    D --> B
```

### Workflow

1. The developer registers and logs into Qualyx.
2. A project is created or imported through ZIP or GitHub.
3. The developer records a browser journey using the Chrome extension.
4. Qualyx processes the recorded journey and generates test steps.
5. The Playwright execution engine executes the generated tests.
6. Failed executions are processed by the intelligence layer.
7. Source-code analysis and AI explanations help identify potential issues.
8. Repair suggestions assist developers in resolving detected problems.
9. Execution results, analysis findings, and history are displayed in the dashboard.

---

## 4. Technology Stack

| Component | Technologies |
|---|---|
| Frontend | React, TypeScript |
| Frontend Build Tool | Vite |
| Styling | Tailwind CSS |
| Backend | Python, FastAPI |
| Database | PostgreSQL |
| ORM | SQLAlchemy |
| Database Migrations | Alembic |
| Browser Automation | Playwright |
| Execution Engine | Node.js, TypeScript |
| Intelligence Layer | Python |
| Browser Extension | Chrome Extension Manifest V3 |
| AI Integration | Configurable LLM Providers |
| Repository Integration | GitHub OAuth |
| Containerization | Docker, Docker Compose |

---

## 5. Project Structure

```text
qualyx/
â”‚
â”œâ”€â”€ backend/
â”‚   â”œâ”€â”€ app/
â”‚   â”‚   â”œâ”€â”€ api/
â”‚   â”‚   â”œâ”€â”€ models/
â”‚   â”‚   â”œâ”€â”€ schemas/
â”‚   â”‚   â”œâ”€â”€ services/
â”‚   â”‚   â””â”€â”€ ingestion/
â”‚   â”œâ”€â”€ alembic/
â”‚   â”œâ”€â”€ tests/
â”‚   â””â”€â”€ requirements.txt
â”‚
â”œâ”€â”€ dashboard/
â”‚   â”œâ”€â”€ src/
â”‚   â”‚   â”œâ”€â”€ components/
â”‚   â”‚   â”œâ”€â”€ pages/
â”‚   â”‚   â””â”€â”€ lib/
â”‚   â””â”€â”€ package.json
â”‚
â”œâ”€â”€ demo-app/
â”‚   â”œâ”€â”€ src/
â”‚   â””â”€â”€ package.json
â”‚
â”œâ”€â”€ execution-engine/
â”‚   â”œâ”€â”€ src/
â”‚   â”œâ”€â”€ tests/
â”‚   â””â”€â”€ package.json
â”‚
â”œâ”€â”€ intelligence/
â”‚   â”œâ”€â”€ diagnosis/
â”‚   â”œâ”€â”€ healing/
â”‚   â”œâ”€â”€ test_generation/
â”‚   â””â”€â”€ tests/
â”‚
â”œâ”€â”€ recorder/
â”‚   â”œâ”€â”€ src/
â”‚   â”œâ”€â”€ tests/
â”‚   â””â”€â”€ manifest.json
â”‚
â”œâ”€â”€ infra/
â”‚   â””â”€â”€ docker/
â”‚
â”œâ”€â”€ samples/
â”œâ”€â”€ shared/
â”œâ”€â”€ tools/
â”œâ”€â”€ docs/
â”‚
â”œâ”€â”€ docker-compose.yml
â”œâ”€â”€ docker-compose.release2.yml
â”œâ”€â”€ CHANGELOG.md
â””â”€â”€ README.md
```

---

## 6. Getting Started

### Prerequisites

Ensure the following tools are installed:

- Git
- Docker Desktop
- Docker Compose
- Node.js and npm
- Python 3.10 or newer
- Google Chrome

### Step 1: Clone the Repository

```bash
git clone YOUR_REPOSITORY_URL
cd qualyx
```

Replace `YOUR_REPOSITORY_URL` with the actual GitHub repository URL.

### Step 2: Configure Environment Variables

Configure the required environment variables using the available backend environment example as a reference.

Create a root `.env` file for Docker Compose configuration.

Example:

```env
JWT_SECRET=your_secure_jwt_secret
TOKEN_ENCRYPTION_KEY=your_encryption_key

AUTH_REQUIRED=true
ALLOW_REGISTRATION=true

LLM_PROVIDER=none
LLM_BASE_URL=
LLM_MODEL=
LLM_API_KEY=

GITHUB_CLIENT_ID=
GITHUB_CLIENT_SECRET=
GITHUB_REDIRECT_URI=http://127.0.0.1:18000/github/callback
```

For AI-powered explanations, configure a supported LLM provider and its corresponding API credentials.

**Security:** Never commit `.env` files, API keys, OAuth credentials, or other secrets to GitHub.

### Step 3: Start the Application

Qualyx Release 2 uses two Docker Compose configuration files.

Run the following command from the project root:

```powershell
docker compose --profile app -f .\docker-compose.yml -f .\docker-compose.release2.yml -p qualyx-release2-test up --build -d
```

This starts the following services:

- PostgreSQL database
- FastAPI backend
- React dashboard
- Demo web application

### Step 4: Access the Application

| Service | Address |
|---|---|
| Qualyx Dashboard | http://localhost:15173 |
| Backend API | http://127.0.0.1:18000 |
| Backend Health | http://127.0.0.1:18000/health |
| Demo Application | http://localhost:15174 |
| PostgreSQL | localhost:15432 |

### Step 5: Install the Chrome Recorder

Navigate to the recorder directory:

```powershell
cd recorder
npm install
npm run build
```

Then:

1. Open Google Chrome.
2. Navigate to `chrome://extensions`.
3. Enable Developer mode.
4. Select **Load unpacked**.
5. Choose the `recorder` directory.
6. Open the target application.
7. Start recording using the Qualyx extension.

---

## 7. Testing

Qualyx contains automated tests across its major modules.

| Component | Command |
|---|---|
| Backend | `cd backend; pytest -q` |
| Intelligence | `python -m pytest intelligence/tests` |
| Execution Engine | `cd execution-engine; npm test` |
| Recorder | `cd recorder; npm test` |
| Dashboard | `cd dashboard; npm run build` |
| Demo Application | `cd demo-app; npm run build` |

Additional regression scripts and verification utilities are available in the `tools/` directory.

### Verification

Development verification includes:

- Real Chromium-based recorder testing.
- Browser journey recording and test execution.
- Playwright execution engine tests.
- Intelligence and test-generation tests.
- Failure diagnosis and healing scenarios.
- Source-code analysis and repair-service tests.
- Dashboard bundling and selected TypeScript checks.
- Backend regression and integration tests.

For detailed verification results, execution conditions, and outstanding checks, refer to:

- `docs/VERIFICATION_STATUS.md`
- `CHANGELOG.md`
- `docs/TESTING.md`

---

## 8. Current Limitations

Qualyx is an actively developed project. Some capabilities have limitations:

- Advanced recorder interactions such as multi-tab journeys, iframes, and drag-and-drop are not fully supported.
- GitHub-origin repair changes produce patches; automatic branch and pull-request creation is not implemented.
- AI-generated repair suggestions require developer review and validation.
- Some Docker sandbox checks require additional configuration.
- AI explanations require a supported LLM provider and valid API credentials.
- Production deployment requires additional security and infrastructure validation.

Refer to the verification documentation for the detailed implementation status.

---

## 9. Documentation

Additional technical documentation is available in the `docs/` directory.

| Document | Description |
|---|---|
| `docs/ARCHITECTURE.md` | System architecture |
| `docs/API.md` | Backend API documentation |
| `docs/SETUP_WINDOWS.md` | Windows installation guide |
| `docs/TESTING.md` | Testing procedures |
| `docs/VERIFICATION_STATUS.md` | Implementation and verification status |
| `CHANGELOG.md` | Release 2 changes |

---

## 10. Future Scope

The future development of Qualyx aims to improve intelligent testing automation through:

- More advanced browser journey recording.
- Improved automated test generation.
- Enhanced failure diagnosis.
- More reliable selector self-healing.
- Expanded source-code analysis.
- Improved AI-assisted repair workflows.
- Deeper GitHub integration.
- Advanced testing analytics.
- Better support for different application technologies.

---

## 11. Project Vision

Qualyx aims to make software quality assurance more intelligent, efficient, and accessible.

By bringing browser automation, source-code analysis, AI-assisted diagnosis, and self-healing capabilities into one platform, Qualyx seeks to reduce repetitive testing work and help developers build more reliable software.

---

<div align="center">

### QUALYX

**Smarter Testing. Better Software.**

*An AI-powered approach to modern software quality assurance.*

</div>

:::