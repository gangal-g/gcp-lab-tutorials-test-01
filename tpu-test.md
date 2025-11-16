# Test Lab: TPU v6e Setup

## Overview
This is a test tutorial for Cloud Shell integration.

## Step 1: Set Project
```bash
gcloud config set project YOUR_PROJECT_ID
```

## Step 2: Create TPU
```bash
gcloud compute tpus tpu-vm create test-tpu \
  --zone=us-central1-a \
  --accelerator-type=v6e-8 \
  --version=tpu-vm-tf-2.16.0
```

## Step 3: Verify
```bash
gcloud compute tpus tpu-vm list
```

## Cleanup
```bash
gcloud compute tpus tpu-vm delete test-tpu --zone=us-central1-a
```
```

### **C. Generate your Cloud Shell URL:**
```
https://ssh.cloud.google.com/cloudshell/open?cloudshell_git_repo=https://github.com/YOUR_USERNAME/gcp-lab-tutorials-test&cloudshell_tutorial=tpu-test.md
