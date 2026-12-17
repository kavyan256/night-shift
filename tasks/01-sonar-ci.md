# Task 01: SonarQube Cloud CI analysis

Create exactly two files. Change nothing else.

1. `sonar-project.properties`:
   - sonar.projectKey=kavyan256_night-shift
   - sonar.organization=kavyan256
   - sonar.sources=.  (exclude `tasks/**` via sonar.exclusions)

2. `.github/workflows/sonar.yml`, a workflow named "SonarQube" that:
   - runs on push to `main` and on pull requests (opened, synchronize, reopened)
   - top-level `permissions: contents: read` (least privilege)
   - one job `sonarqube` on `ubuntu-latest`
   - steps:
     - `actions/checkout` pinned to commit `3d3c42e5aac5ba805825da76410c181273ba90b1` (comment `# v7.0.1`), with `fetch-depth: 0`
     - `SonarSource/sonarqube-scan-action` pinned to commit `df8fcbf68e4d0aa897a60b23717c13dec6bfe079` (comment `# v9.0.0`), with env `SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}`

Acceptance: both files exist with exactly this content intent; no other files changed.
