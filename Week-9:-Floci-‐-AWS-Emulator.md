# SYS-350 — Module 9: Terraform CI/CD on GitHub Actions

## Overview

This module focused on automating Terraform through GitHub Actions rather than running the full deployment manually. The workflow checks formatting, initializes Terraform, validates the configuration, builds the Lambda package, starts the floci AWS emulator, plans and applies the infrastructure, verifies the deployed resources, and destroys them at the end of the run.

The project was added to the existing `EnterpriseVirt` repository on a separate `cicd-floci` branch. I kept the Module 9 files in their own directory so they would not interfere with the Terraform configuration from previous assignments.

**Repository:** https://github.com/1aoife1/EnterpriseVirt/tree/cicd-floci  
**Project directory:** `module9-cicd/`  

## 1. Repository and Branch Setup

I used the existing course repository and created a separate branch for the CI/CD lab. From the repository, I created the Module 9 directory and the folders needed for the website and Lambda function.

```bash
cd ~/EnterpriseVirt
git switch -c cicd-floci
mkdir -p module9-cicd/site module9-cicd/lambda
cd module9-cicd
git branch
ls -la
```

The branch output showed `cicd-floci` as the active branch, and the project directory contained the `site` and `lambda` folders.

<img width="481" height="248" alt="01-branch-and-directories" src="https://github.com/user-attachments/assets/6c9b5f24-904d-43cd-acd8-c8209069f3f5" />


**Figure 1 —** Confirmed the `cicd-floci` branch and created the project directories under `module9-cicd`.

## 2. Terraform Project Files

The Terraform configuration in `main.tf` uses the AWS provider with service endpoints redirected to `http://localhost:4566`, where floci runs. Dummy credentials (`test`) and the provider skip flags allow the lab to use the emulator rather than authenticating to a real AWS account.

The configuration defines an S3 bucket with versioning and website settings, uploads `index.html` and `error.html`, creates a DynamoDB table, and defines a Lambda function with an IAM role. Resource names use the `student_name` variable. The Lambda handler returns a basic HTTP 200 response with the body `ok`.

I created the site pages, Lambda source, and `.gitignore`, then checked the file layout:

```bash
find . -maxdepth 3 -type f | sort
```

```text
./.gitignore
./lambda/lambda_function.py
./main.tf
./site/error.html
./site/index.html
```

<img width="484" height="106" alt="02-project-files" src="https://github.com/user-attachments/assets/5667ad45-e253-4f1b-8019-746d2960c27b" />


**Figure 2 —** Verified that the Terraform configuration, HTML pages, Lambda handler, and `.gitignore` were present.

The `.gitignore` excludes Terraform's local working directory and state files, generated Lambda archives, local variable files, and saved plan files. I initialized and checked the configuration before committing it:

```bash
terraform init
terraform fmt
terraform validate
cd ~/EnterpriseVirt
git add module9-cicd/
git commit -m "Module 9: Terraform project with S3, DynamoDB, and Lambda"
git push -u origin cicd-floci
```

GitHub authentication was handled using a personal access token for the repository. The token itself was not placed in the Terraform files or documentation.

## 3. First GitHub Actions Workflow

I created `.github/workflows/cicd.yml` to trigger on pushes to `cicd-floci` and pull requests targeting that branch. The initial workflow checked out the repository, installed Terraform, checked formatting, initialized providers, and validated the configuration.

Because the repository already had Terraform files at its root, I configured the workflow to execute shell commands from the Module 9 directory:

```yaml
defaults:
  run:
    working-directory: module9-cicd
```

The initial checks were:

```yaml
- name: Check formatting
  run: terraform fmt -check -recursive

- name: Initialize
  run: terraform init -input=false

- name: Validate configuration
  run: terraform validate -no-color
```

After committing and pushing the workflow, GitHub Actions started automatically. The first run succeeded, showing that the workflow could access and validate the Module 9 configuration.

<img width="1204" height="892" alt="03-first-green-run" src="https://github.com/user-attachments/assets/e6de738f-ec45-4fb7-a521-ed62d86f244e" />


**Figure 3 —** First successful GitHub Actions run on `cicd-floci` 

## 4. Intentional Formatting Failure and Correction

The assignment required an intentional failure to practice identifying errors in GitHub Actions logs. I edited the S3 bucket resource in `module9-cicd/main.tf`, removing the expected indentation and spaces around the equals sign.

Original line:

```hcl
  bucket = "${var.student_name}-course-website"
```

Changed line:

```hcl
bucket="${var.student_name}-course-website"
```

I committed and pushed the incorrectly formatted file without running `terraform fmt` first:

```bash
git add module9-cicd/main.tf
git commit -m "Test Terraform formatting failure"
git push origin cicd-floci
```

GitHub Actions marked the formatting-test runs as failed. This was expected because `terraform fmt -check -recursive` checks formatting without changing the files.

<img width="756" height="531" alt="04-first-red-run" src="https://github.com/user-attachments/assets/0fa7a4bb-a7dc-49ba-ac55-a24e72cdeb52" />


**Figure 4 —** Run #2 failed after the intentionally incorrect Terraform formatting was pushed.

<img width="756" height="531" alt="04-first-red-run" src="https://github.com/user-attachments/assets/e3e28874-5118-4caf-9cf5-30f6c146e807" />


**Figure 5 —** GitHub Actions history showing the formatting-test failures (#2 and #3) followed by the successful corrected run (#4).

<img width="822" height="260" alt="image" src="https://github.com/user-attachments/assets/2b9c6071-dd56-4e64-9ffe-a45e99252d25" />

I corrected the formatting locally and pushed the updated configuration:

```bash
cd ~/EnterpriseVirt/module9-cicd
terraform fmt
cd ~/EnterpriseVirt
git add module9-cicd/main.tf
git commit -m "Fix Terraform formatting"
git push origin cicd-floci
```

The corrected workflow passed. The failure demonstrated that GitHub Actions can reject a formatting problem before attempting any infrastructure deployment.

## 5. Start floci and Run Terraform Plan

Next, I added a step to launch floci in a Docker container on the GitHub-hosted runner. The Docker socket was mounted so floci could support the Lambda service, and a loop checked the emulator health endpoint before Terraform continued.

```yaml
- name: Start floci
  run: |
    docker run -d --name floci -p 4566:4566 \
      -v /var/run/docker.sock:/var/run/docker.sock \
      -e FLOCI_SERVICES_UI_ENABLED=false \
      floci/floci:latest
    echo "Waiting for floci..."
    for i in $(seq 1 30); do
      if curl -sf http://localhost:4566/_floci/health > /dev/null; then
        echo "floci is healthy"
        exit 0
      fi
      sleep 2
    done
    echo "floci did not become healthy in time" >&2
    exit 1

- name: Plan
  run: terraform plan -no-color -input=false -out=tfplan
```

The saved `tfplan` file is used later by the Apply step, so Terraform applies the plan created earlier in the same job. Run #5 completed successfully with the emulator and planning steps included.

<img width="796" height="639" alt="06-floci-plan-success" src="https://github.com/user-attachments/assets/76f94008-b97d-4420-b590-4f86a134a352" />


**Figure 6 —** Run #5 succeeded after the floci startup and Terraform Plan steps were added

## 6. Apply, Verify, and Destroy

I added job-level environment variables for the dummy AWS credentials, the region, and the Terraform student-name variable. The Lambda zip package was built before Plan and Apply so the archive existed when Terraform needed to upload it.

```yaml
env:
  AWS_ACCESS_KEY_ID: test
  AWS_SECRET_ACCESS_KEY: test
  AWS_DEFAULT_REGION: us-east-1
  TF_VAR_student_name: student
```

```yaml
- name: Build Lambda package
  run: cd lambda && zip ../lambda.zip lambda_function.py

- name: Plan
  run: terraform plan -no-color -input=false -out=tfplan

- name: Apply
  if: github.event_name == 'push'
  run: terraform apply -input=false -auto-approve tfplan

- name: Verify S3 website
  if: github.event_name == 'push'
  run: |
    curl -sf "http://localhost:4566/${TF_VAR_student_name}-course-website/index.html" | grep "Hello from S3"

- name: Verify DynamoDB and Lambda
  if: github.event_name == 'push'
  run: |
    aws dynamodb list-tables --endpoint-url http://localhost:4566
    aws lambda list-functions --endpoint-url http://localhost:4566

- name: Destroy
  if: github.event_name == 'push'
  run: terraform destroy -input=false -auto-approve
```

The S3 verification checks that the deployed `index.html` contains the exact heading `Hello from S3`. The AWS CLI commands query floci for DynamoDB tables and Lambda functions. Destroy removes the resources at the end of the push workflow.

<img width="778" height="651" alt="07-apply-verify-destroy-success" src="https://github.com/user-attachments/assets/4d82c7b9-35fd-409e-8444-a1e2dea0b973" />


**Figure 7 —** Run #6 passed after Apply, both Verify steps, and Destroy were added.

## 7. Pull Request and Deployment Gating

To test pull request behavior, I created an `update-greeting` branch from `cicd-floci` and changed the paragraph in the website's `index.html` file. I kept the `Hello from S3` heading because the verification step searches for that exact text.

```bash
cd ~/EnterpriseVirt
git switch cicd-floci
git pull origin cicd-floci
git switch -c update-greeting
nano module9-cicd/site/index.html
git add module9-cicd/site/index.html
git commit -m "Update website greeting for pull request test"
git push -u origin update-greeting
```

The workflow uses `if: github.event_name == 'push'` on Apply, Verify, and Destroy. Those steps are intended to be skipped on pull requests, allowing the configuration to be checked and planned before it is merged.

I opened pull request #2 from `update-greeting` into `cicd-floci`. The screenshot confirms that the pull request was merged and that a check passed. It does not show the individual skipped steps from the PR run.

<img width="1213" height="1031" alt="08-pull-request-merged" src="https://github.com/user-attachments/assets/6d78e847-640a-4bab-a48a-50ec710bdc67" />


**Figure 8 —** Pull request #2, “Updated website greeting for test,” successfully merged into `cicd-floci`, with one check passed.

## 8. Final Post-Merge Pipeline

Merging the pull request created a push to `cicd-floci`, which triggered the full workflow again. The post-merge job succeeded. The screenshot shows successful formatting, initialization, validation, floci startup, Lambda package build, Plan, Apply, both verification steps, and Destroy.

<img width="859" height="898" alt="09-final-green-pipeline" src="https://github.com/user-attachments/assets/7a2f4178-5404-4724-8bc7-9dd05e0a0c44" />


**Figure 9 —** Final successful post-merge GitHub Actions job, with all required steps passing through Destroy (51 seconds).

## 9. What the Failure Taught Me

During the Terraform CI/CD lab, I intentionally changed the formatting in my `main.tf` file to see how GitHub Actions would respond. The workflow failed during the formatting check, showing me how CI/CD can catch problems before Terraform deploys anything. After correcting the formatting with `terraform fmt` and pushing the changes, the workflow completed successfully.

