## Deploy Backend
Ensure you are in the Google Cloud Shell and run the following command to deploy the backend service:
```
gcloud run deploy backend --image gcr.io/seventh-site-429808-k1/backend:latest --platform managed --region us-central1
```
![image](https://github.com/user-attachments/assets/ba98f419-f0bd-4fc3-bce2-319284bf30a7)

## Deploy Frontend
Run the following command to deploy the frontend service:
```
gcloud run deploy frontend --image gcr.io/seventh-site-429808-k1/frontend:latest --platform managed --region us-central1
```
![image](https://github.com/user-attachments/assets/9073e62c-8ab1-4540-ac44-5ab03c882e63)


[Previous: Step 4: Push Docker Images to Google Container Registry (GCR)](./Step-4:-Push-Docker-Images-to-Google-Container-Registry-(GCR)-Using-Google-Cloud-Shell)

[Next: Step 6: Set Up CI/CD Pipeline with GitHub Actions](./Step-6:-Set-Up-CI-CD-Pipeline-with-GitHub-Actions)