# GitHub Actions Workflows

This repository uses GitHub Actions for continuous integration and deployment. Below is a description of each workflow and the required secrets/variables.

## Workflows

### 1. Tests (`tests.yml`)
**Trigger:** Push to main/develop, Pull requests
**Purpose:** Runs the full test suite with multiple PHP versions
**Matrix:** PHP 8.3 & 8.4

### 2. Code Quality (`code-quality.yml`)
**Trigger:** Push to main/develop, Pull requests
**Purpose:** 
- Laravel Pint code style checks
- PHPStan static analysis
- Checks for unused dependencies

### 3. Frontend Build (`frontend.yml`)
**Trigger:** Push to main/develop, Pull requests
**Purpose:**
- Builds production assets
- Runs linting if configured
- Security audit of npm packages

### 4. Security Scanning (`security.yml`)
**Trigger:** Push to main/develop, Pull requests, Weekly schedule
**Purpose:**
- PHP security vulnerability scanning
- Dependency review for PRs
- CodeQL analysis for JavaScript/TypeScript
- Trivy security scanning
- Secret scanning with TruffleHog

### 5. Deploy (`deploy.yml`)
**Trigger:** Push to main, Manual workflow dispatch
**Purpose:** Automated deployment to staging/production environments

## Required Secrets

Configure these in Settings → Secrets and variables → Actions:

### Authentication Secrets
- `FLUX_USERNAME`: Your Flux UI license email
- `FLUX_LICENSE_KEY`: Your Flux UI license key

### Staging Environment
- `STAGING_HOST`: Staging server hostname/IP
- `STAGING_USERNAME`: SSH username for staging
- `STAGING_SSH_KEY`: Private SSH key for staging deployment
- `STAGING_PORT`: SSH port (optional, defaults to 22)

### Production Environment
- `PRODUCTION_HOST`: Production server hostname/IP
- `PRODUCTION_USERNAME`: SSH username for production
- `PRODUCTION_SSH_KEY`: Private SSH key for production deployment
- `PRODUCTION_PORT`: SSH port (optional, defaults to 22)

### Optional
- `CODECOV_TOKEN`: For code coverage reporting (optional)

## Required Variables

Configure these in Settings → Secrets and variables → Actions → Variables:

- `STAGING_URL`: Full URL of staging environment (e.g., https://staging.example.com)
- `PRODUCTION_URL`: Full URL of production environment (e.g., https://example.com)

## Environments

Create these environments in Settings → Environments:

1. **Testing**: Used for test runs
2. **staging**: Used for staging deployments (add protection rules as needed)
3. **production**: Used for production deployments (add protection rules recommended)

## Setting Up Deployment

1. Generate SSH key pair for deployment:
   ```bash
   ssh-keygen -t ed25519 -C "github-actions@example.com" -f deploy_key
   ```

2. Add public key to `~/.ssh/authorized_keys` on your server

3. Add private key as `STAGING_SSH_KEY` or `PRODUCTION_SSH_KEY` secret

4. Ensure deployment user has necessary permissions on the server

## Dependabot Configuration

The repository includes Dependabot configuration for:
- NPM packages (weekly updates)
- Composer packages (weekly updates)
- GitHub Actions (weekly updates)

Updates are grouped by dependency type and limited to patch/minor versions for production dependencies.

## Local Testing

To test workflows locally before pushing:

```bash
# Run tests
php artisan test

# Check code style
./vendor/bin/pint --test

# Build frontend
npm run build

# Security check
composer audit
```

## Troubleshooting

### Flux UI Authentication
If workflows fail with Flux UI authentication errors, verify:
1. `FLUX_USERNAME` and `FLUX_LICENSE_KEY` secrets are set correctly
2. License is valid and not expired

### Deployment Issues
For deployment failures:
1. Verify SSH key is correctly formatted (include newlines)
2. Check server has sufficient disk space
3. Ensure deployment user has write permissions
4. Verify health check endpoint returns 200 status

### Test Failures
If tests fail in CI but pass locally:
1. Check for environment-specific issues
2. Verify all required services are running
3. Check for timezone or locale differences

## Badge Integration

Add these badges to your README:

```markdown
![Tests](https://github.com/your-username/MakerLab/workflows/Tests/badge.svg)
![Code Quality](https://github.com/your-username/MakerLab/workflows/Code%20Quality/badge.svg)
![Security](https://github.com/your-username/MakerLab/workflows/Security%20Scanning/badge.svg)
```