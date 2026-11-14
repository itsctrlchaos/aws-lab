# AWS Emulator + Codex: Build a Real Local DynamoDB App

> **CTRL+CHAOS hands-on lab** | Ubuntu 24.04 / WSL2 | AWS Emulator | AWS CLI | Python | Codex | Flask
>
> **No AWS account. No cloud deployment. Real AWS-compatible API calls to a local emulator.**

In this lab, we use AWS Emulator to simulate DynamoDB APIs on a laptop, ask Codex to create a Python app, and turn it into a local web dashboard. You'll see table creation, reads, writes, updates, deletes, validation errors, and a browser UI.

## How AWS Emulator Works

This short animation follows an AWS API request from a local application through the AWS Emulator to simulated DynamoDB data. It is a visual explanation, not a recording of real AWS infrastructure.

https://github.com/user-attachments/assets/e77ec1a9-ca9f-41b2-b675-44e0692b19c2

**Watch the CTRL+CHAOS video:** _Add video URL after publication._  
**Source for the app:** This repository currently hosts the walkthrough, **not** the Python/Flask source. Follow the Codex prompts below to generate your own version. The exact source should be published separately before advertising a one-command clone-and-run experience.

## What you will build

```text
Browser http://127.0.0.1:5050
            |
            v
Flask web app -> boto3 SDK -> https://127.0.0.1:9297
                                  |
                                  v
                         AWS Emulator
                                  |
                                  v
                       Simulated DynamoDB
                         CtrlChaosDemo
```

**Important limitations:** This is not real AWS infrastructure. API behavior varies by operation, IAM and networking fidelity are not equivalent to production, and emulator state is in memory. Unsupported APIs can return HTTP 501. A passing local test is not proof the app will behave identically in AWS.

## 0. Prerequisites

- **Recommended:** Windows 11 with WSL2 Ubuntu 24.04 x86_64, or native x86_64 Linux.
- Ubuntu terminal with `curl`, `sudo`, Python 3.12, and AWS CLI v2.
- Internet access for downloading the emulator, packages, and Codex CLI.
- A ChatGPT account for Codex login. Codex availability and usage are subject to your plan.
- **Docker is not required** for the Ubuntu/WSL2 path below. Other host platforms may use the [official AWS Emulator setup documentation](https://docs.aws.amazon.com/emulator/latest/userguide/setting-up.html) for Docker.

Check the environment:

```bash
uname -m
cat /etc/os-release
aws --version
python3 --version
```

> This guide uses a **Linux shell**. Do not paste these Bash commands into Windows PowerShell. Never paste real AWS secrets into Codex prompts, logs, or your public Git repository.

## 1. Install AWS Emulator (Ubuntu / WSL2)

```bash
mkdir -p ~/aws-emulator-demo
cd ~/aws-emulator-demo

curl -fsSLo aws-emulator.deb \
  https://downloads.aws.com/aws-emulator/packages/aws-emulator/LTS/latest/aws-emulator_amd64.deb

sudo apt-get install -y ./aws-emulator.deb
aws-emulator -v
```

The live lab used AWS Emulator **1.0.336** on November 12, 2026. The `latest` download may change, so the output on your computer may differ. Check official documentation if the package URL or CLI flags change.

### Terminal A: start the emulator

```bash
EMULATOR_TELEMETRY=off aws-emulator
```

Leave this running. Our observed local endpoint was `https://127.0.0.1:9297` and the health endpoint was `/__admin/health`. Telemetry is on by default unless disabled as above.

### Terminal B: verify it is healthy

```bash
curl --fail --show-error \
  --cacert "$HOME/.aws/emulator/9297/ca.pem" \
  -w '\nHTTP %{http_code}\n' \
  https://127.0.0.1:9297/__admin/health
```

Expect `ok` and `HTTP 200`. Opening the API endpoint directly in a browser is **not** a web dashboard.

## 2. Point AWS CLI to your local emulator

Run in **Terminal B**:

```bash
export AWS_ENDPOINT_URL="https://127.0.0.1:9297"
export AWS_SHARED_CREDENTIALS_FILE="$HOME/.aws/emulator/9297/emulator_credentials"
export AWS_CONFIG_FILE="$HOME/.aws/emulator/9297/config"
export AWS_CA_BUNDLE="$HOME/.aws/emulator/9297/ca.pem"
export AWS_EC2_METADATA_DISABLED=true
export AWS_DISABLE_HOST_PREFIX_INJECTION=true
export AWS_DEFAULT_REGION=us-east-1
unset AWS_ACCESS_KEY_ID AWS_SECRET_ACCESS_KEY AWS_SESSION_TOKEN AWS_PROFILE

aws sts get-caller-identity
```

**STOP unless the account is exactly `000000000000` and the ARN ends with `user/emulator`.** Do not bypass TLS verification with `--no-verify-ssl`. These environment variables apply to the current terminal, not to every shell on your computer.

Example identity:

```json
{
  "Account": "000000000000",
  "Arn": "arn:aws:iam::000000000000:user/emulator"
}
```

## 3. Optional: first hands-on AWS CLI test

Before asking AI to build the app, prove that the emulator keeps state:

```bash
aws dynamodb create-table \
  --table-name DemoUsers \
  --attribute-definitions AttributeName=UserId,AttributeType=S \
  --key-schema AttributeName=UserId,KeyType=HASH \
  --billing-mode PAY_PER_REQUEST

aws dynamodb wait table-exists --table-name DemoUsers
aws dynamodb list-tables

aws dynamodb put-item \
  --table-name DemoUsers \
  --item '{"UserId":{"S":"1001"},"Name":{"S":"CTRL CHAOS"}}'

aws dynamodb get-item \
  --table-name DemoUsers \
  --key '{"UserId":{"S":"1001"}}'
```

Expected: `DemoUsers` appears in the list and the retrieved item includes `CTRL CHAOS`.

**Cleanup for this optional sample only:**

```bash
aws dynamodb delete-table --table-name DemoUsers
```

Never run these commands unless you have verified the local emulator identity in **this shell**.

## 4. Install Codex CLI in Ubuntu

```bash
curl -fsSL https://chatgpt.com/codex/install.sh | sh
export PATH="$HOME/.local/bin:$PATH"
codex --version
```

Start it in the project directory:

```bash
cd ~/aws-emulator-demo
codex
```

Choose **Sign in with ChatGPT**. For permissions, choose **Ask for approval**, not Full Access. Check that the working directory is `~/aws-emulator-demo`.

> Review what an agent proposes before approving commands. Endpoint variables and a natural-language prompt **alone are not a security boundary**. Keep approval and sandbox restrictions on.

## 5. Codex prompt #1: build the guarded Python CLI app

Copy this prompt into Codex:

```text
Build a small, professional Python 3 demo application that demonstrates AWS Emulator with DynamoDB.

Requirements:
1. Work only inside the current aws-emulator-demo project directory.
2. Use boto3 and connect explicitly to https://127.0.0.1:9297 using only emulator-generated credentials and its local CA certificate. Never use real AWS endpoints or credentials.
3. Before any DynamoDB request, validate the loopback endpoint and verify STS GetCallerIdentity reports account 000000000000. Fail closed otherwise. Do not bypass TLS.
4. Restrict every DynamoDB operation, including cleanup, to the table CtrlChaosDemo. Do not touch DemoUsers or other tables.
5. Create CtrlChaosDemo with string partition key UserId and wait until ACTIVE.
6. Insert three fictional users, read them back, update one, and delete one. Print numbered PASS/FAIL results and a final summary.
7. Include automated unit/safety tests and an opt-in live integration test, including one invalid request that should return a validation error.
8. Refuse to overwrite a pre-existing CtrlChaosDemo table when running the setup workflow again.
9. Add a cleanup subcommand targeting only CtrlChaosDemo.
10. Write README.md, requirements.txt, and .gitignore; do not commit emulator credentials, local certificates, downloads, or virtual environments.
11. Do not install dependencies or make AWS requests yet. First inspect files, propose a file plan, and wait for my approval.
```

Once Codex presents a plan, review and approve it. Then send this follow-up:

```text
Approved. Implement the files. Make terminal output good for a YouTube recording: numbered steps, PASS/FAIL, and a summary. Keep invalid requests (such as ValidationException / HTTP 400) separate from unsupported operations (HTTP 501). Do not invent a 501 example. Do not install dependencies or execute AWS requests without asking me first.
```

Then request a review:

```text
Review the entire implementation for accidental real-AWS access, credential fallback, endpoint and TLS verification, STS identity checks before DynamoDB operations, table restrictions, repeat-run protection, and test cleanup. Fix issues and run offline checks. Do not install packages or make AWS requests until approved. Report all remaining risks.
```

Our original run found and corrected a safety gap: the first version checked STS only once per command, not before every DynamoDB request. Treat the code generated on your machine as **untrusted until reviewed and tested**.

## 6. Python dependencies and app execution

On Ubuntu 24.04, install `venv` support if needed:

```bash
sudo apt-get update
sudo apt-get install -y python3.12-venv
cd ~/aws-emulator-demo
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m pip check
```

Set the demo-specific variables used by our generated app:

```bash
export DEMO_EMULATOR_CREDENTIALS="$HOME/.aws/emulator/9297/emulator_credentials"
export DEMO_EMULATOR_CA="$HOME/.aws/emulator/9297/ca.pem"
export DEMO_EMULATOR_ENDPOINT="https://127.0.0.1:9297"
```

Run the safety tests:

```bash
python -m unittest discover -s tests -v
```

**Only after confirming the emulator health, identity, and code safeguards**, opt into the integration test. Our app used `DEMO_RUN_INTEGRATION` (not `RUN_EMULATOR_INTEGRATION`):

```bash
DEMO_RUN_INTEGRATION=1 python -m unittest discover -s tests -v
```

Run the application:

```bash
python ctrlchaos_demo.py run
```

Expected example output:

```text
01. PASS | Local TLS connection verified; STS account 000000000000
02. PASS | Created CtrlChaosDemo; status ACTIVE
03. PASS | Inserted three sample users
04. PASS | Read back and verified all three users
05. PASS | Updated user-002 and verified the new name
06. PASS | Deleted user-003 and verified its absence
SUMMARY: PASS | 6 completed steps
```

This `run` command **retains the table** for the next part of the lab. If you need to start fresh later:

```bash
python ctrlchaos_demo.py cleanup
```

## 7. Codex prompt #2: turn the CLI app into a beautiful web dashboard

Paste this into Codex after the CLI app works:

```text
Extend our existing working AWS Emulator demo into a polished local-only web app for the CTRL+CHAOS YouTube channel.

Preserve the existing Python CLI and tests. Use a lightweight Flask backend and local HTML/CSS/JavaScript (no externally hosted assets). Make a modern dark dashboard with navy, cyan, and subtle coral accents.

Show the CtrlChaosDemo table, record count, verified-local connection status, expected emulator account, and an activity feed with API operation names, HTTP success/error, and duration. Add record create/list/edit/delete, client-side filtering, refresh, and an explicit Reset Demo action with typed confirmation.

Security: bind to 127.0.0.1:5050 by default; no real AWS or public hosting; no Flask debug mode; reuse the existing isolated boto3 credentials, endpoint, TLS CA, per-request STS checks, and fixed-table restrictions. Do not expose credentials in the UI, logs, or API. Add same-origin/CSRF checks for mutations without blocking legitimate GET navigation. Do not run shell commands from browser inputs.

Startup and opening the home page must not make AWS requests. Let the user connect explicitly. Reset Demo should clear only CtrlChaosDemo records, not restart the emulator or delete other tables. Avoid concurrent CLI mutations.

Add offline service/API/UI tests and document how to run them. Write a full YOUTUBE_TUTORIAL.md with prerequisites, Linux/WSL2 installation, Windows/macOS Docker guidance linked to official docs, emulator and AWS CLI configuration, Codex prompts, Python setup, usage, cleanup, troubleshooting, limitations, and publication safety. Do not invent a GitHub clone link or claim files are published.

Do not download packages or make emulator requests without my approval. Implement and run offline checks first, then report what is still untested. Do not push to GitHub.
```

## 8. Launch the visual dashboard

Once Codex has added `Flask` to `requirements.txt`, install the project dependencies in your venv:

```bash
cd ~/aws-emulator-demo
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m pip check

export DEMO_EMULATOR_CREDENTIALS="$HOME/.aws/emulator/9297/emulator_credentials"
export DEMO_EMULATOR_CA="$HOME/.aws/emulator/9297/ca.pem"
export DEMO_EMULATOR_ENDPOINT="https://127.0.0.1:9297"

python web_app.py
```

Open **http://127.0.0.1:5050/** in the browser by typing it manually. In our experiment, opening a link from another site triggered cross-site protection, so direct navigation is the safest first check.

In the dashboard:

1. Click **Connect & refresh**. Confirm it says **Verified locally** and account `000000000000`.
2. View the sample records retained by the CLI app.
3. Add a fictional user with **New record**.
4. Edit the record and refresh to verify persistence.
5. Delete a record, then inspect the activity feed.
6. Use **Reset Demo** only when you intentionally want to clear demo records.

The dashboard is a **local web interface**. It is not a real AWS console.

## 9. Video recording sequence

| On-screen moment | What to show | Point to make |
| --- | --- | --- |
| Hook | Codex prompt and finished dashboard | AI wrote an AWS-compatible local app |
| 30-second explanation | Browser → Flask → boto3 → emulator diagram | Same SDK, different endpoint |
| Proof | STS account `000000000000` | Local emulator, not real AWS |
| Demo | Create, edit, delete users | Emulator stores simulated state |
| API feed | Successful operations and validation error | More than static mocked JSON |
| Limits | What is not implemented | A local PASS is not production validation |
| Outro | This guide and your project files | Viewers can follow along |

**Suggested video hook:** “AWS released an emulator built with AI agents. I asked another AI agent to build an app against it. No AWS account, no cloud deploy. Let's see if it actually works.”

## 10. Troubleshooting

| Symptom | Likely cause / next step |
| --- | --- |
| Docker Desktop errors on Windows | Use the native Ubuntu/WSL2 path in this guide; Docker is optional here. |
| `codex: command not found` after install | `export PATH="$HOME/.local/bin:$PATH"`, then `codex --version`. |
| `SSL: CERTIFICATE_VERIFY_FAILED` | Set `AWS_CA_BUNDLE` to the generated `ca.pem`; do **not** disable verification. |
| `KeyError: DEMO_EMULATOR_CREDENTIALS` | Export the three `DEMO_EMULATOR_*` variables shown above in that shell. |
| Integration test skipped | The original generated suite required `DEMO_RUN_INTEGRATION=1`. |
| `Cross-site requests are blocked` | Type `http://127.0.0.1:5050/` directly; if it persists, review origin/CSRF handling without disabling mutation protection. |
| Web page says `Not verified` | Click **Connect & refresh** and check emulator logs, health, credential file and CA. |
| `Table already exists` | Previous CLI run retained CtrlChaosDemo. Use the dashboard to inspect it, or run guarded cleanup deliberately. |
| App unavailable in Windows browser | Check that Flask is running and listening on `127.0.0.1:5050` inside WSL2. |
| `HTTP 501` | The particular API operation is unsupported. Do not treat that as a bug in your application without checking emulator coverage. |

## 11. Cleanup and safety reminders

To delete the app's table through its **guarded cleanup subcommand**:

```bash
cd ~/aws-emulator-demo
source .venv/bin/activate
python ctrlchaos_demo.py cleanup
```

Then stop Flask and AWS Emulator with `Ctrl+C` in their terminals. **Restarting AWS Emulator clears all in-memory resources**, including unrelated tables, so prefer targeted cleanup when you want to keep other experiments.

Never publish `.aws/`, `.venv/`, `emulator_credentials`, `ca.pem`, local config, private tokens, session logs, or the downloaded `.deb` package. Review `.gitignore`, `git status`, and staged changes before uploading source. The tutorial alone does **not** make the generated app available for cloning.

## 12. Useful official links

- [AWS Emulator setup](https://docs.aws.amazon.com/emulator/latest/userguide/setting-up.html)
- [AWS Emulator documentation](https://docs.aws.amazon.com/emulator/latest/userguide/)
- [AWS Emulator GitHub](https://github.com/aws/aws-emulator)
- [AWS Emulator releases and fidelity reports](https://github.com/aws/aws-emulator/releases)
- [Codex CLI](https://github.com/openai/codex)
- [Python venv](https://docs.python.org/3/library/venv.html)
- [Flask documentation](https://flask.palletsprojects.com/)

---

Made for the **[CTRL+CHAOS](https://www.youtube.com/@itsctrlchaos)** community. Try it, break it, and share what you discover. Please use fictional data and keep this lab local.
