# Comprehensive Guide: CI/CD Pipelines for Flask Application (Jenkins & GitHub Actions)

This guide provides step-by-step instructions for setting up two independent CI/CD pipelines for a Python Flask application. You can copy the code templates provided below and follow the instructions to configure Jenkins and GitHub Actions yourself, allowing you to capture the required screenshots for your assignment submissions.

---

## Workspace Directory Structure
Before starting, organize your local project folder (e.g., `d:\HeroVired\Assignments\jenkins-cicd`) as follows. **Do not create files automatically; write or paste these files yourself**:

```text
jenkins-cicd/
├── .github/
│   └── workflows/
│       └── cicd.yml         # GitHub Actions pipeline definition
├── app/
│   └── flaskapp.py          # The Flask Web Application
├── tests/
│   └── test_flaskapp.py     # pytest unit tests
├── requirements.txt         # Project dependencies
├── Jenkinsfile              # Jenkins Declarative Pipeline definition
└── README.md                # Documentation explaining the setup
```

---

# Part 1: Flask Application & Test Setup

To build a functioning CI/CD pipeline, you first need a valid application and test suite. Create the following files in your workspace:

### 1. `app/flaskapp.py`
Paste this simple Flask application code:
```python
from flask import Flask

app = Flask(__name__)

@app.route('/')
def hello_world():
    return 'Hello, HeroVired User! This is a Flask web application running in a CI/CD pipeline.'

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000)
```

### 2. `tests/test_flaskapp.py`
Paste this unit test file to verify the application endpoints:
```python
import pytest
from app.flaskapp import app as flask_app

@pytest.fixture
def client():
    with flask_app.test_client() as client:
        yield client

def test_hello_world(client):
    response = client.get('/')
    assert response.status_code == 200
    assert b'Hello, HeroVired User!' in response.data
```

### 3. `requirements.txt`
Paste the application dependencies:
```text
flask==3.0.3
pytest==8.2.2
```

---

# Part 2: Assignment 1 - Jenkins CI/CD Pipeline

You will use the Cloud-based Jenkins server provided by HeroVired at [https://jenkinsacademics.herovired.com/](https://jenkinsacademics.herovired.com/).

### Step 1: Create a GitHub Repository and Push Code
1. Open your GitHub account.
2. Create a new public repository named `jenkins-cicd-flask`.
3. In your local terminal, initialize git, add remote, and push:
   ```bash
   git init
   git add .
   git commit -m "Initial commit: Flask app and tests"
   git branch -M main
   git remote add origin https://github.com/<your-username>/jenkins-cicd-flask.git
   git push -u origin main
   ```

### Step 2: Write the `Jenkinsfile`
Paste the following declarative pipeline into the `Jenkinsfile` in the root of your project:

```groovy
pipeline {
    agent any

    environment {
        PYTHON_ENV = 'venv'
    }

    stages {
        stage('Build') {
            steps {
                echo '--- Stage: Build (Installing Dependencies) ---'
                sh '''
                    python3 -m venv ${PYTHON_ENV}
                    . ${PYTHON_ENV}/bin/activate
                    pip install --upgrade pip
                    pip install -r requirements.txt
                '''
            }
        }

        stage('Test') {
            steps {
                echo '--- Stage: Test (Running Pytest) ---'
                sh '''
                    . ${PYTHON_ENV}/bin/activate
                    pytest tests/ --junitxml=test-reports/results.xml
                '''
            }
            post {
                always {
                    // Publishes test results in Jenkins UI
                    junit 'test-reports/*.xml'
                }
            }
        }

        stage('Deploy') {
            steps {
                echo '--- Stage: Deploy (Staging Environment) ---'
                sh '''
                    echo "Deploying Flask Application to Staging..."
                    . ${PYTHON_ENV}/bin/activate
                    # Simulated deploy output
                    echo "Application is running on staging environment."
                '''
            }
        }
    }

    post {
        success {
            echo 'Build and Deployment Succeeded!'
            // To enable active email notifications:
            // mail to: 'your-email@example.com',
            //      subject: "SUCCESS: Jenkins Build ${currentBuild.fullDisplayName}",
            //      body: "The build succeeded! Check it here: ${env.BUILD_URL}"
        }
        failure {
            echo 'Build Failed!'
            // To enable active email notifications:
            // mail to: 'your-email@example.com',
            //      subject: "FAILURE: Jenkins Build ${currentBuild.fullDisplayName}",
            //      body: "The build failed! Inspect the console output here: ${env.BUILD_URL}"
        }
    }
}
```
*Commit and push this file to your GitHub repository:*
```bash
git add Jenkinsfile
git commit -m "Add Jenkinsfile"
git push origin main
```

### Step 3: Configure Email Notifications in Jenkins System Settings
To receive email notifications from your pipeline, SMTP configurations must be active:
1. Log in to [https://jenkinsacademics.herovired.com/](https://jenkinsacademics.herovired.com/).
2. Navigate to **Manage Jenkins** -> **System**.
3. Scroll down to **E-mail Notification**.
4. Configure your SMTP Settings (e.g., if using Gmail):
   - **SMTP Server**: `smtp.gmail.com`
   - Check **Use SMTP Authentication**
   - **Username**: Your email address
   - **Password**: Your Gmail App Password (do not use your regular password)
   - Check **Use SSL**
   - **SMTP Port**: `465` (or `587` with TLS)
5. Test the configuration by checking **Test configuration by sending test e-mail** and entering your email address. Click **Test configuration**.
6. Save the settings.

### Step 4: Create and Run the Jenkins Pipeline Job
1. Go to the Jenkins Dashboard and click **New Item**.
2. Enter the name `flask-cicd-pipeline`, select **Pipeline**, and click **OK**.
3. Under **General**, you can add a description.
4. Under **Build Triggers**, configure how the build triggers:
   - *Option A (Recommended if Jenkins is behind a firewall)*: Select **Poll SCM** and enter `H/5 * * * *` in the schedule box (this tells Jenkins to check GitHub for new pushes every 5 minutes).
   - *Option B*: Select **GitHub hook trigger for GITScm polling** (requires configuring a Webhook in your GitHub repo pointing to `https://jenkinsacademics.herovired.com/github-webhook/`).
5. Under **Pipeline**:
   - **Definition**: Select **Pipeline script from SCM**.
   - **SCM**: Select **Git**.
   - **Repository URL**: Paste your GitHub repository URL (e.g., `https://github.com/<your-username>/jenkins-cicd-flask.git`).
   - **Credentials**: If your repository is private, add your GitHub Username and Personal Access Token (PAT). If public, leave it as `- none -`.
   - **Branch Specifier**: `*/main`.
   - **Script Path**: `Jenkinsfile`.
6. Click **Save**.
7. Click **Build Now** to trigger the first run manually.
8. **Required Screenshot 1**: Click on the build execution, select **Pipeline Steps** or **Stage View** to take a screenshot showing the success of the **Build**, **Test**, and **Deploy** stages.

---

# Part 3: Assignment 2 - GitHub Actions CI/CD Pipeline

For this part, you will use GitHub Actions.

### Step 1: Create a Staging Branch
Your repository needs a `main` branch and a `staging` branch. Create and push the staging branch:
```bash
git checkout -b staging
git push -u origin staging
```

### Step 2: Configure Environment Secrets in GitHub
1. Go to your GitHub repository settings.
2. Under the left sidebar, click **Settings** -> **Secrets and variables** -> **Actions**.
3. Click **New repository secret**.
4. Add the following secrets (used during staging and production deployment steps):
   - Name: `STAGING_SERVER_IP` / Value: `192.168.1.50` (or any mock IP)
   - Name: `STAGING_API_KEY` / Value: `staging-secret-token-xyz`
   - Name: `PROD_SERVER_IP` / Value: `203.0.113.10` (or any mock IP)
   - Name: `PROD_API_KEY` / Value: `production-secret-token-123`

### Step 3: Create the GitHub Actions Workflow
Switch back to your `main` branch:
```bash
git checkout main
```
Create a new directory `.github/workflows/` and add the file `cicd.yml` inside it. Paste this content:

```yaml
name: Flask App CI/CD Pipeline

on:
  push:
    branches:
      - main
      - staging
  release:
    types: [published]

jobs:
  build-and-test:
    name: Build & Run Tests
    runs-on: ubuntu-latest

    steps:
    - name: Checkout Code
      uses: actions/checkout@v4

    - name: Set up Python
      uses: actions/setup-python@v5
      with:
        python-version: '3.10'

    - name: Install Dependencies
      run: |
        python -m pip install --upgrade pip
        pip install -r requirements.txt

    - name: Run Tests
      run: |
        pytest tests/

    - name: Build Application
      run: |
        echo "Building & packaging application..."
        mkdir -p dist
        tar -czvf dist/app.tar.gz app/ requirements.txt

    - name: Upload Build Artifact
      uses: actions/upload-artifact@v4
      with:
        name: flask-app-build
        path: dist/app.tar.gz

  deploy-staging:
    name: Deploy to Staging
    needs: build-and-test
    # This job runs only when pushing changes to the staging branch
    if: github.ref == 'refs/heads/staging' && github.event_name == 'push'
    runs-on: ubuntu-latest
    steps:
    - name: Download Build Artifact
      uses: actions/download-artifact@v4
      with:
        name: flask-app-build

    - name: Deploy to Staging Server
      env:
        STAGING_API_KEY: ${{ secrets.STAGING_API_KEY }}
        STAGING_SERVER_IP: ${{ secrets.STAGING_SERVER_IP }}
      run: |
        echo "Deploying build package to Staging server at $STAGING_SERVER_IP..."
        echo "Authentication with Key: ${STAGING_API_KEY:0:5}***"
        echo "Successfully deployed to Staging!"

  deploy-production:
    name: Deploy to Production
    needs: build-and-test
    # This job runs only when a new release tag is published
    if: github.event_name == 'release'
    runs-on: ubuntu-latest
    steps:
    - name: Download Build Artifact
      uses: actions/download-artifact@v4
      with:
        name: flask-app-build

    - name: Deploy to Production Server
      env:
        PROD_API_KEY: ${{ secrets.PROD_API_KEY }}
        PROD_SERVER_IP: ${{ secrets.PROD_SERVER_IP }}
      run: |
        echo "Deploying release ${{ github.event.release.tag_name }} to Production server at $PROD_SERVER_IP..."
        echo "Authentication with Key: ${PROD_API_KEY:0:5}***"
        echo "Successfully deployed to Production!"
```

### Step 4: Commit and Push to Trigger Workflows

#### 1. Push to `main` branch
```bash
git add .github/workflows/cicd.yml
git commit -m "Add GitHub Actions CI/CD workflow"
git push origin main
```
- Go to the **Actions** tab on your GitHub repository.
- Verify that the workflow triggered. It will only run the `Build & Run Tests` job because it is on the `main` branch.
- **Required Screenshot 2**: Capture a screenshot showing the successful completion of the workflow run on `main`.

#### 2. Push to `staging` branch
To test the staging deployment:
```bash
git checkout staging
# Merge the workflow file from main
git merge main
git push origin staging
```
- Go to the **Actions** tab.
- You should see the workflow trigger. Under this execution, both the `Build & Run Tests` and `Deploy to Staging` jobs should run and complete successfully.
- **Required Screenshot 3**: Capture a screenshot of the stage map showing the staging deployment success.

#### 3. Create a Release (Trigger Production Deploy)
To test the production deployment:
1. On GitHub, go to your repository homepage.
2. In the right sidebar, click **Releases** -> **Create a new release**.
3. Choose a tag name (e.g., `v1.0.0`) and set the Target to `main`.
4. Add a Title (e.g., `Release v1.0.0`) and click **Publish release**.
5. Go back to the **Actions** tab.
6. The workflow will run again, executing `Build & Run Tests` and `Deploy to Production`.
7. **Required Screenshot 4**: Take a screenshot of the workflow execution map showing successful deployment to Production.

---

# Part 4: Writing the `README.md`
Create a clean and descriptive `README.md` file in the root directory. Paste the following template and replace placeholder texts:

```markdown
# Flask CI/CD Pipelines Project

This repository hosts a Python Flask web application integrated with two different automation pipelines: Jenkins and GitHub Actions.

## Prerequisites
- Python 3.10+
- Virtual Environment tool (`venv`)
- Git

## Project Files
- `app/flaskapp.py`: Core application code.
- `tests/test_flaskapp.py`: Unit test suite using pytest.
- `requirements.txt`: Python package requirements.

---

## 1. Jenkins CI/CD Pipeline Setup
The Jenkins pipeline is defined in [Jenkinsfile](./Jenkinsfile) and runs on HeroVired Cloud Jenkins.

### Pipeline Stages
1. **Build**: Sets up a Python virtual environment and installs dependencies.
2. **Test**: Runs automated unit tests via `pytest` and publishes reports.
3. **Deploy**: Simulates deploying the application code to a staging environment.

### Setup Instructions
1. Create a **Pipeline** job in Jenkins.
2. Configure **SCM** pointing to this GitHub repository on the `main` branch.
3. Configure the trigger to either **Poll SCM** or **GitHub webhooks**.
4. Configure SMTP settings in Jenkins System Settings to send success/failure emails.

---

## 2. GitHub Actions Workflow Setup
The workflow is defined in [.github/workflows/cicd.yml](.github/workflows/cicd.yml).

### Workflow Rules
- **Pushes to `main`**: Runs build and unit tests.
- **Pushes to `staging`**: Runs build, unit tests, and deploys to the **Staging** environment.
- **Published Release Tag**: Runs build, unit tests, and deploys to the **Production** environment.

### Required GitHub Secrets
Under **Settings -> Secrets and variables -> Actions**, add:
- `STAGING_SERVER_IP`: IP address of the staging server.
- `STAGING_API_KEY`: API token/key for staging auth.
- `PROD_SERVER_IP`: IP address of the production server.
- `PROD_API_KEY`: API token/key for production auth.
```

---

## Checklist for Final Submission
When submitting your assignment on Vlearn, ensure you include:
1. The **GitHub repository URL** (containing all files, including `Jenkinsfile`, `.github/workflows/cicd.yml`, code, and `README.md`).
2. A document (PDF/Word/Text) containing the repository URL and the following **Screenshots**:
   - Jenkins pipeline showing successful completion of Build, Test, and Deploy stages.
   - GitHub Actions workflow run showing success on `main` (only build/test).
   - GitHub Actions workflow run showing success on `staging` (build/test and deploy-staging).
   - GitHub Actions workflow run showing success on publishing a release (build/test and deploy-production).
