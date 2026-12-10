# Deploying the web app to Google Cloud Run

The production web app runs on Cloud Run, inside its free tier (2 million requests, 240,000
vCPU-seconds and 450,000 GiB-seconds a month). The backend stays on Render. The workflow
`.github/workflows/deploy-cloud-run.yml` deploys every push to `main`; it does nothing until the
setup below is done.

Run the commands in [Cloud Shell](https://shell.cloud.google.com) or any terminal with `gcloud`.
Replace the values in the first block.

```bash
PROJECT_ID=tum-prod            # your Google Cloud project id
REGION=europe-west1            # supports Cloud Run domain mappings
GITHUB_REPO=youmssi/tum_web
```

## 1. Project and budget alert

1. Create the project and link it to your billing account (the free trial gives $300 for 90
   days; nothing is charged during the trial).
2. Billing → Budgets & alerts → create a budget of **$1** with email alerts at 50%, 90% and 100%.
3. Before day 90, choose **Activate full account**. Without it, services stop when the trial
   ends. After it, only usage above the free tier is billed, and the budget alert warns you first.

```bash
gcloud config set project "$PROJECT_ID"
gcloud services enable run.googleapis.com artifactregistry.googleapis.com \
  iamcredentials.googleapis.com secretmanager.googleapis.com
```

## 2. Image registry

Only 0.5 GB of image storage is free, so keep the three newest images and delete the rest.

```bash
gcloud artifacts repositories create tum --repository-format=docker --location="$REGION"
cat > /tmp/cleanup.json <<'EOF'
[
  {"name": "keep-recent", "action": {"type": "Keep"}, "mostRecentVersions": {"keepCount": 3}},
  {"name": "delete-old", "action": {"type": "Delete"}, "condition": {"olderThan": "1d"}}
]
EOF
gcloud artifacts repositories set-cleanup-policies tum --location="$REGION" \
  --policy=/tmp/cleanup.json --no-dry-run
```

## 3. Keyless access for GitHub Actions

GitHub signs in with Workload Identity Federation: no Google key is stored anywhere.

```bash
gcloud iam service-accounts create github-deployer --display-name="GitHub deployer"
DEPLOYER="github-deployer@${PROJECT_ID}.iam.gserviceaccount.com"
PROJECT_NUMBER=$(gcloud projects describe "$PROJECT_ID" --format='value(projectNumber)')
RUNTIME="${PROJECT_NUMBER}-compute@developer.gserviceaccount.com"

for role in roles/run.admin roles/artifactregistry.writer; do
  gcloud projects add-iam-policy-binding "$PROJECT_ID" --member="serviceAccount:$DEPLOYER" --role="$role"
done
gcloud iam service-accounts add-iam-policy-binding "$RUNTIME" \
  --member="serviceAccount:$DEPLOYER" --role=roles/iam.serviceAccountUser

gcloud iam workload-identity-pools create github --location=global --display-name="GitHub"
gcloud iam workload-identity-pools providers create-oidc tum-web --location=global \
  --workload-identity-pool=github --issuer-uri="https://token.actions.githubusercontent.com" \
  --attribute-mapping="google.subject=assertion.sub,attribute.repository=assertion.repository" \
  --attribute-condition="assertion.repository=='${GITHUB_REPO}'"
gcloud iam service-accounts add-iam-policy-binding "$DEPLOYER" \
  --role=roles/iam.workloadIdentityUser \
  --member="principalSet://iam.googleapis.com/projects/${PROJECT_NUMBER}/locations/global/workloadIdentityPools/github/attribute.repository/${GITHUB_REPO}"

echo "GCP_WORKLOAD_IDENTITY_PROVIDER=projects/${PROJECT_NUMBER}/locations/global/workloadIdentityPools/github/providers/tum-web"
echo "GCP_SERVICE_ACCOUNT=${DEPLOYER}"
```

## 4. GitHub settings (tum_web → Settings → Secrets and variables → Actions)

| Kind     | Name                                                                                                                  | Value                                              |
| -------- | --------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------- |
| Secret   | `GCP_WORKLOAD_IDENTITY_PROVIDER`                                                                                      | printed above                                      |
| Secret   | `GCP_SERVICE_ACCOUNT`                                                                                                 | printed above                                      |
| Variable | `GCP_PROJECT_ID`                                                                                                      | your project id (setting it turns the workflow on) |
| Variable | `GCP_REGION`                                                                                                          | `europe-west1`                                     |
| Variable | `NEXT_PUBLIC_API_BASE_URL`                                                                                            | `https://tum-app.onrender.com`                     |
| Variable | `NEXT_PUBLIC_BETTER_AUTH_URL`                                                                                         | `https://tum.mrvin100.de`                          |
| Variable | `NEXT_PUBLIC_SITE_URL`                                                                                                | `https://tum.mrvin100.de`                          |
| Variable | `NEXT_PUBLIC_WS_URL`, `NEXT_PUBLIC_GOOGLE_SITE_VERIFICATION`, `NEXT_PUBLIC_UMAMI_WEBSITE_ID`, `NEXT_PUBLIC_UMAMI_SRC` | same values as on Vercel, if set there             |

`NEXT_PUBLIC_*` values are built into the browser code: they are public by design. Never put a
secret in a `NEXT_PUBLIC_*` variable.

## 5. First deploy and server settings

Run the workflow once (Actions → Deploy to Cloud Run → Run workflow). It creates the `tum-web`
service. Then give the service its server-side settings, which deploys keep from then on.

Secrets go to Secret Manager (6 active secret versions are free). Type each value when prompted
rather than on the command line, so it stays out of your shell history:

```bash
for name in DATABASE_URL BETTER_AUTH_SECRET INTERNAL_SERVICE_TOKEN GOOGLE_CLIENT_SECRET GITHUB_CLIENT_SECRET; do
  read -rsp "$name: " value; echo
  printf '%s' "$value" | gcloud secrets create "$name" --data-file=-
  gcloud secrets add-iam-policy-binding "$name" --member="serviceAccount:$RUNTIME" \
    --role=roles/secretmanager.secretAccessor
done

gcloud run services update tum-web --region="$REGION" \
  --update-secrets=DATABASE_URL=DATABASE_URL:latest,BETTER_AUTH_SECRET=BETTER_AUTH_SECRET:latest,INTERNAL_SERVICE_TOKEN=INTERNAL_SERVICE_TOKEN:latest,GOOGLE_CLIENT_SECRET=GOOGLE_CLIENT_SECRET:latest,GITHUB_CLIENT_SECRET=GITHUB_CLIENT_SECRET:latest \
  --update-env-vars=BETTER_AUTH_URL=https://tum.mrvin100.de,INTERNAL_API_URL=https://tum-app.onrender.com,GOOGLE_CLIENT_ID=YOUR_GOOGLE_CLIENT_ID,GITHUB_CLIENT_ID=YOUR_GITHUB_CLIENT_ID
```

Use the same values as on Vercel. Check the service URL (`https://tum-web-….run.app`): public
pages, docs and pricing should load. Sign-in only works on the real domain, once step 6 is done.

## 6. Point tum.mrvin100.de to Cloud Run

1. Verify the domain for your Google account (Search Console) if it is not already.
2. Map it:

   ```bash
   gcloud beta run domain-mappings create --service=tum-web --domain=tum.mrvin100.de --region="$REGION"
   gcloud beta run domain-mappings describe --domain=tum.mrvin100.de --region="$REGION"
   ```

3. At your DNS provider, replace the Vercel record for `tum.mrvin100.de` with the record printed
   by `describe` (usually a CNAME to `ghs.googlehosted.com.`). The HTTPS certificate is issued
   automatically, which can take up to an hour.
4. Sign in, open a project, and check that real-time updates still arrive.
5. When everything works, remove the domain from the Vercel project.

Nothing changes on the backend: its `WEB_URL`, `CORS_ALLOWED_ORIGINS` and `AUTH_JWKS_URI` already
point to `https://tum.mrvin100.de`.

## 7. Keep the backend awake (Render free)

Render's free plan puts a service to sleep after 15 minutes without traffic, and its 750 free
hours a month cover one service running all the time. Create a free
[UptimeRobot](https://uptimerobot.com) HTTP monitor:

- URL: `https://tum-app.onrender.com/actuator/health`
- Interval: 10 minutes

Keep only this one service awake on the Render account, or the free hours run out.
