
## Authenticate with GCP
In Google Cloud Shell, you are already authenticated and the `gcloud` CLI is pre-installed. Ensure your project is set correctly:
```bash
gcloud config set project seventh-site-429808-k1
```
## Enable Required APIs
Ensure the necessary APIs are enabled:
```
gcloud services enable cloudbuild.googleapis.com
gcloud services enable containerregistry.googleapis.com
```
## Set Permissions for the Cloud Build Service Account
Ensure the Cloud Build service account has the necessary permissions to access the Cloud Storage bucket and to perform builds:
```
gcloud projects add-iam-policy-binding seventh-site-429808-k1 \
    --member=serviceAccount:30740148984@cloudbuild.gserviceaccount.com \
    --role=roles/storage.admin

gcloud projects add-iam-policy-binding seventh-site-429808-k1 \
    --member=serviceAccount:30740148984@cloudbuild.gserviceaccount.com \
    --role=roles/cloudbuild.builds.builder
```
![image](https://github.com/user-attachments/assets/89761e0e-dea0-4a3d-9f98-113ff6454318)

## Upload, Unzip, and Navigate to Directories
Zip and Upload Files
Zip the frontend and backend files locally:

```
zip -r full-stack-gcp-ci-cd.zip frontend backend
```
Upload the zipped file to Google Cloud Shell using the Cloud Shell upload feature.
**Unzip and Navigate to Directories**
In Google Cloud Shell, unzip the uploaded file:
```
unzip full-stack-gcp-ci-cd.zip
```
Navigate to the backend and frontend directories as necessary.

## Build and Push Docker Images Using Cloud Build
## Backend
Navigate to the backend directory:
```
cd backend
```
Ensure the cloudbuild.yaml file is correctly formatted:
```
steps:
  - name: 'gcr.io/cloud-builders/docker'
    args: ['build', '-t', 'gcr.io/seventh-site-429808-k1/backend:latest', '.']
images:
  - 'gcr.io/seventh-site-429808-k1/backend:latest'
```
Submit the build to Cloud Build:
```
gcloud builds submit --config cloudbuild.yaml .
```
![image](https://github.com/user-attachments/assets/7a6d7247-a32b-4a9a-92a6-84eac59ead10)

## Frontend
Navigate to the frontend directory:
```
cd ../frontend
```
Ensure the cloudbuild.yaml file is correctly formatted:
```
steps:
  - name: 'gcr.io/cloud-builders/docker'
    args: ['build', '-t', 'gcr.io/seventh-site-429808-k1/frontend:latest', '.']
images:
  - 'gcr.io/seventh-site-429808-k1/frontend:latest'
```
Submit the build to Cloud Build:

```
gcloud builds submit --config cloudbuild.yaml .
```
![image](https://github.com/user-attachments/assets/220bf684-b23a-4749-97f0-743f1f529bf6)
![image](https://github.com/user-attachments/assets/ee5b0910-9e80-4675-b268-137e6042bc65)

[Previous: Step 3: Containerize the Application](./Step-3:-Containerize-the-Application)

[Next: Step 5: Deploy to Google Cloud Run](./Step-5:-Deploy-to-Google-Cloud-Run)