## Create GitHub Actions Workflow

Create the Workflow Directory:
In the root of your repository, create a directory named .github/workflows:
```
mkdir -p .github/workflows
```
Add the ci-cd.yml File:
Create a file named ci-cd.yml in the .github/workflows directory with the following content:
```
name: CI/CD Pipeline

on:
  push:
    branches:
      - main

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v2

      - name: Set up Node.js
        uses: actions/setup-node@v2
        with:
          node-version: '14'

      - name: Set up Docker
        uses: docker/setup-buildx-action@v1

      - name: Authenticate with GCP
        uses: google-github-actions/auth@v0
        with:
          credentials_json: ${{ secrets.GCP_SA_KEY }}

      - name: Configure docker to use the gcloud command-line tool as a credential helper
        run: |
          gcloud auth configure-docker us-central1-docker.pkg.dev

      - name: Build backend Docker image
        run: |
          cd backend
          docker build -t us-central1-docker.pkg.dev/seventh-site-429808-k1/my-repo/backend:latest .

      - name: Build frontend Docker image
        run: |
          cd frontend
          docker build -t us-central1-docker.pkg.dev/seventh-site-429808-k1/my-repo/frontend:latest .

      - name: Push Docker images to Artifact Registry
        run: |
          docker push us-central1-docker.pkg.dev/seventh-site-429808-k1/my-repo/backend:latest
          docker push us-central1-docker.pkg.dev/seventh-site-429808-k1/my-repo/frontend:latest

      - name: Deploy to Cloud Run
        run: |
          gcloud run deploy backend --image us-central1-docker.pkg.dev/seventh-site-429808-k1/my-repo/backend:latest --platform managed --region us-central1
          gcloud run deploy frontend --image us-central1-docker.pkg.dev/seventh-site-429808-k1/my-repo/frontend:latest --platform managed --region us-central1
```
## Add Secrets to GitHub
1. Create a Service Account Key:
* Go to the Google Cloud Console.
* Navigate to IAM & Admin > Service Accounts.
* Select your project.
* Click + CREATE SERVICE ACCOUNT.
![image](https://github.com/user-attachments/assets/fce77e1e-39f4-4cc6-b413-feae8da16ae2)

* Provide a name and description for the service account.
* Click CREATE AND CONTINUE.
* Grant the Viewer, Storage Admin, and Cloud Run Admin roles.
* Click CONTINUE and then DONE.
![image](https://github.com/user-attachments/assets/9bd0dd8c-77fd-4e8e-9a33-f40c52fb137d)

**Click on the created service account.**
* Go to the KEYS tab and click ADD KEY > Create new key.
* Select JSON and click CREATE. A JSON file will be downloaded.
![image](https://github.com/user-attachments/assets/08c3bb7b-3ce4-4a93-a761-9608a86613db)

2. Add the Service Account Key to GitHub Secrets:
* Go to your GitHub repository.
* Navigate to Settings > Secrets and variables > Actions.
* Click New repository secret.
* Name the secret GCP_SA_KEY.
* Paste the entire contents of the downloaded JSON file into the value field.
* Click Add secret.
![image](https://github.com/user-attachments/assets/09b3853d-554c-4998-8fc6-d27929afb696)

## Assign Roles to Service Account:
```
gcloud projects add-iam-policy-binding seventh-site-429808-k1 \
    --member=serviceAccount:full-stack-gcp-ci-cd@seventh-site-429808-k1.iam.gserviceaccount.com \
    --role=roles/artifactregistry.writer

gcloud projects add-iam-policy-binding seventh-site-429808-k1 \
    --member=serviceAccount:full-stack-gcp-ci-cd@seventh-site-429808-k1.iam.gserviceaccount.com \
    --role=roles/storage.admin

gcloud projects add-iam-policy-binding seventh-site-429808-k1 \
    --member=serviceAccount:full-stack-gcp-ci-cd@seventh-site-429808-k1.iam.gserviceaccount.com \
    --role=roles/artifactregistry.admin
```
## Commit and Push the Workflow File
Make some edit to the readme file to trigger a change:
```
git add README.md 
git commit -m "Re-trigger GitHub Actions workflow" 
git push origin main
```
![image](https://github.com/user-attachments/assets/7e741559-2e89-419e-9141-998b210e57af)
![image](https://github.com/user-attachments/assets/cc2ae6aa-bd0a-46fb-8cb9-0ee43e5854a3)
![image](https://github.com/user-attachments/assets/5df6504d-5a37-4f91-895c-214e4efaf9e6)
![image](https://github.com/user-attachments/assets/2ab49a84-c980-4709-859a-03b9d75a5ac9)
![image](https://github.com/user-attachments/assets/99b49dc2-98d6-42f1-a8b9-93c2172b3532)
![image](https://github.com/user-attachments/assets/48cae861-5462-4b00-a215-3c321b4d0063)

[Previous: Step 5: Deploy to Google Cloud Run](./Step-5:-Deploy-to-Google-Cloud-Run)

[Next: Step 7: Monitoring and Logging](./Step-7:-Monitoring-and-Logging)