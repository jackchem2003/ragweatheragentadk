# Setup Guide for RAG Weather Agent

## 1. Google Cloud Authentication

### Step 1: Authenticate with Google Cloud
```powershell
gcloud auth application-default login
```
This will open a browser to authenticate your Google Cloud account.

### Step 2: Set Your Project ID
```powershell
$env:PROJECT_ID = "your-project-id"
gcloud config set project your-project-id
```

### Step 3: Set Location
```powershell
$env:LOCATION = "us-central1"
gcloud config set ai/region us-central1
```

---

## 2. Create and Configure Google Cloud Storage Bucket

### Create a bucket
```powershell
gsutil mb -l us-central1 gs://your-bucket-name/
```

### Set bucket name in environment
```powershell
$env:BUCKET_NAME = "your-bucket-name"
```

### Upload your data files (if using .txt files)
```powershell
gsutil cp *.txt gs://your-bucket-name/
```

---

## 3. (Optional) Email Configuration for Notifications

If using email features, set:
```powershell
$env:EMAIL = "your-email@gmail.com"
$env:APP_PASSWORD = "your-app-specific-password"
```

**Note:** Use an app-specific password, not your regular Gmail password. Learn more: https://support.google.com/accounts/answer/185833

---

## 4. Persistent Environment Variables (Windows)

To make these variables permanent:

### Option A: Using PowerShell Profile
```powershell
# Open PowerShell profile
notepad $PROFILE
```

Add these lines:
```powershell
$env:PROJECT_ID = "your-project-id"
$env:LOCATION = "us-central1"
$env:BUCKET_NAME = "your-bucket-name"
$env:EMAIL = "your-email@gmail.com"
$env:APP_PASSWORD = "your-app-password"
```

### Option B: Using Windows Environment Variables GUI
1. Press `Win + X` → Select "System"
2. Click "Advanced system settings"
3. Click "Environment Variables"
4. Add new User variables:
   - `PROJECT_ID`
   - `LOCATION`
   - `BUCKET_NAME`
   - `EMAIL` (optional)
   - `APP_PASSWORD` (optional)

---

## 5. Verify Setup

Run this to check if everything is configured:
```powershell
echo "Project: $env:PROJECT_ID"
echo "Location: $env:LOCATION"
echo "Bucket: $env:BUCKET_NAME"
gsutil ls
gcloud config list
```

---

## 6. Run the Agents

Once configured, you can run:
```powershell
python agentcv.py
python agentchroma.py
python agentspeechweather.py
python ragagent.py
python agentdevopgit.py
```

