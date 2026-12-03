The primary command to deploy to Cloud Run is:

```bash
gcloud run deploy [SERVICE_NAME] --image [IMAGE_URL]
```

### Common Variations:

- **Deploy from local source code** (builds automatically using Cloud Build):
  ```bash
  gcloud run deploy [SERVICE_NAME] --source .
  ```

- **Deploy with common configuration flags**:
  ```bash
  gcloud run deploy [SERVICE_NAME] \
    --image [IMAGE_URL] \
    --region [REGION] \
    --platform managed \
    --allow-unauthenticated
  ```
