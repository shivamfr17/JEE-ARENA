# JEE Arena

## Deploy to Google Cloud Run

1. Push this folder to a public GitHub repository.
2. Open Google Cloud Shell and clone your repository.
3. From this folder, run:

```bash
gcloud run deploy jee-arena --source . --region asia-south1 --allow-unauthenticated
```

4. If prompted, enable the required APIs and allow unauthenticated access.
5. Open the service URL printed after deployment to test the public app.

This package serves the supplied HTML file using Nginx on port 8080.
