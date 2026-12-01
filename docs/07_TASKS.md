# Phase 8: GitHub Actions – CI Workflow

## Objective

Configure GitHub Actions to automatically build and test the project whenever code changes are pushed to GitHub or a Pull Request is created.

### Task 8.1 – Review Project Structure

- **Task ID:** GH-01
- **Description:** Review the existing backend, frontend and project configuration to identify the build and test commands required for CI.
- **Priority:** High
- **Estimated Time:** 30 minutes
- **Dependencies:** Project setup and source code must be available.
- **Deliverables:** Identified build tools, test commands and project structure.
- **Definition of Done:** Backend and frontend build requirements are documented, and existing workflow files are reviewed.

### Task 8.2 – Configure GitHub Actions Workflow

- **Task ID:** GH-02
- **Description:** Configure a GitHub Actions workflow using an Ubuntu runner and the required Java and Maven versions.
- **Priority:** High
- **Estimated Time:** 1 hour
- **Dependencies:** GH-01
- **Deliverables:** GitHub Actions workflow YAML file under `.github/workflows/`.
- **Definition of Done:** Workflow triggers on the configured push and pull request events and checks out the repository successfully.

### Task 8.3 – Automate Backend Build

- **Task ID:** GH-03
- **Description:** Configure the workflow to install the required Java version and execute the Maven build for the backend services.
- **Priority:** High
- **Estimated Time:** 1 hour
- **Dependencies:** GH-02
- **Deliverables:** Automated Maven build steps in the workflow.
- **Definition of Done:** Backend build completes successfully in the GitHub Actions runner.

### Task 8.4 – Automate Backend Tests

- **Task ID:** GH-04
- **Description:** Execute the available backend unit tests as part of the CI workflow.
- **Priority:** High
- **Estimated Time:** 1 hour
- **Dependencies:** GH-03
- **Deliverables:** Automated test execution and test results in GitHub Actions.
- **Definition of Done:** Available tests execute successfully, and test failures cause the workflow to fail.

### Task 8.5 – Validate CI Workflow

- **Task ID:** GH-05
- **Description:** Validate the GitHub Actions workflow by pushing documentation or code changes to a test branch and reviewing the workflow execution.
- **Priority:** High
- **Estimated Time:** 30 minutes
- **Dependencies:** GH-02, GH-03, GH-04
- **Deliverables:** Successful GitHub Actions execution and validation record.
- **Definition of Done:** Workflow completes successfully, and build or test failures are clearly reported.

### Task 8.6 – Automate Frontend Checks

- **Task ID:** GH-06
- **Description:** Configure the workflow to install frontend dependencies, run frontend tests, and build the Vite application.
- **Priority:** High
- **Estimated Time:** 1 hour (estimate)
- **Dependencies:** GH-01, GH-02
- **Deliverables:** Frontend CI job running `npm ci`, `npm test`, and `npm run build`.
- **Definition of Done:** Frontend tests and build pass in GitHub Actions, and failures fail the job.

### Task 8.7 – Build and Publish Docker Images

- **Task ID:** GH-07
- **Description:** Configure the workflow to build the six application images and publish them to Docker Hub only on pushes to `main`.
- **Priority:** High
- **Estimated Time:** 1 hour (estimate)
- **Dependencies:** GH-03, GH-04, GH-06
- **Deliverables:** Docker build and publish job using GitHub repository secrets for Docker Hub credentials.
- **Definition of Done:** All six images build successfully; publishing happens only on pushes to `main`.

### Task 8.8 – Run Compose Smoke Test and Newman

- **Task ID:** GH-08
- **Description:** Start the Compose stack in CI, wait for container health and Eureka registration, run the API smoke script and Newman collection, then clean up the stack.
- **Priority:** High
- **Estimated Time:** 2 hours (estimate)
- **Dependencies:** GH-07
- **Deliverables:** Compose smoke job with health checks, end-to-end smoke tests, Newman, and cleanup.
- **Definition of Done:** The stack becomes healthy, the smoke tests and Newman pass, and Compose is stopped and cleaned up.
