## Enable Google Cloud Operations
Google Cloud Operations, formerly known as Stackdriver, provides monitoring, logging, and debugging for your GCP resources. Follow these steps to enable it for your project.

### 1. Enable Cloud Operations APIs:
- Open the Google Cloud Console.
- Go to the API & Services page.
![image](https://github.com/user-attachments/assets/44e824a9-b73a-4e74-b117-6231dd7aa7ff)

- Enable the following APIs:
  - Stackdriver Monitoring API

![image](https://github.com/user-attachments/assets/9ec82056-f51e-4ddb-bf49-b8059cdb0faf)

  - Cloud Logging API

![image](https://github.com/user-attachments/assets/69efe17f-582a-41a7-a46f-5a9530419180)

## 2. Configure Monitoring and Logging
Set up monitoring and logging for your Cloud Run services using the GCP Console.

### 1. Set Up Logging:
- In the GCP Console, go to the Logging page.
- You can view logs from your Cloud Run services here. Logs are automatically collected and available for you to inspect.
![image](https://github.com/user-attachments/assets/d9a0224b-a4a0-407d-a1fd-bbe158af2390)

### 2. Set Up Monitoring:
- In the GCP Console, go to the Monitoring page.
- Create a new workspace if you don't already have one.
- Add your project to the workspace.
- You can create custom dashboards to monitor your services. Here's how:
  - Click on Dashboards in the left sidebar.
  - Click Create Dashboard and give it a name.
  - Add charts and configure them to monitor the metrics of your Cloud Run services. You can monitor metrics like CPU utilization, memory usage, request count, etc.
![image](https://github.com/user-attachments/assets/e5a99c35-1f1c-4735-939c-93a723ff3fd7)
![image](https://github.com/user-attachments/assets/3e6fbb99-c066-4138-bf7d-5cc5da7c440f)
![image](https://github.com/user-attachments/assets/70af4260-bfa3-4db7-96a1-4ef22a4f5b61)
![image](https://github.com/user-attachments/assets/b217b1f2-14fb-47b2-b94b-969a62322edd)


### 3. Set Up Alerts:
- In the Monitoring section, go to Alerting in the left sidebar.
- Click Create Policy to set up alerting policies.
- Define conditions for the alert (e.g., CPU usage exceeds a threshold).
- Set up notification channels (e.g., email, SMS) to receive alerts when the conditions are met.
![image](https://github.com/user-attachments/assets/6f5c6da2-817e-4464-9aa5-3b9e93bcdc13)
![image](https://github.com/user-attachments/assets/83d4cc99-cfe2-469c-a1c8-3a24f363b609)
![image](https://github.com/user-attachments/assets/b8cc2ee0-bb7a-429f-aa5e-856d6c3685f9)

[Previous: Step 6: Set Up CI/CD Pipeline with GitHub Actions](./Step-6:-Set-Up-CI-CD-Pipeline-with-GitHub-Actions)

[Next: Home](https://github.com/OluwaTossin/full-stack-gcp-ci-cd/wiki)