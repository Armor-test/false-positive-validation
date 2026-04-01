# False Positive Validation Repo

Non-AI Java/Spring Boot repo with a standard Jenkinsfile.
Used to validate that genai regex patterns do NOT produce false positives.

**Expected result:** No genai tags should be applied to this repo.

## What's in here
- `Jenkinsfile` — standard Jenkins pipeline with `pipeline {}` syntax
- `Dockerfile` — basic Java container
- `build.gradle` — Spring Boot project
- `src/` — simple Spring Boot application

This repo mimics `adp-dit/aap-image_build` which was incorrectly tagged `genai.hugging-face` because `pipeline` matched the Hugging Face regex.
