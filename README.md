# Personal-AI-Job-Application-Agent

Personal AI Job Application Agent — Revised Technical Architecture
We will now make the architecture cross-platform, quota-aware, persistent and approval-driven.

The four changes introduce some important architectural requirements:
1. Cross-platform execution: Windows 11 and Ubuntu, with Ubuntu as the fallback primary development environment.
2. Intelligent LLM failover: Multiple configured API keys and models, automatic switching when a model reaches its quota, and a daily shutdown when all available providers are exhausted.
3. Persistent email approval: Generate email drafts, store them in an approval queue, wait for your decision, and expire unapproved drafts after seven days without deleting them.
4. Scheduled email sending: Ask you when to send an approved email, with 10:00 AM as the default.
I would make one further architectural change: separate the application's execution engine, intelligence engine, approval engine and communication engine. This will make debugging and future cloud deployment considerably easier.
1. Revised system architecture
Personal AI Job Application Agent
Revised design

Cross-platform launcher

Windows 11 / Ubuntu Linux

Startup prompt · Start / Pause / Stop · Health checks

Orchestration layer — n8n

Job discovery · Daily scheduling · Email scheduling · Notifications · Workflow coordination

Intelligence

LangGraph + Python

Matching, analysis, document generation and decisions.


Execution

Playwright

Browser navigation, form filling and permitted submissions.


LLM Router

Multi-provider failover

Quota monitoring, provider switching and budget limits.


Approval Engine

Human-in-the-loop

Application questions, email approval and scheduling.



Persistent storage

PostgreSQL + Local file storage + encrypted secrets

Jobs · Applications · Recruiters · Emails · Approvals · LLM quotas · Logs

Dashboard

Application history · Approval queue · Email calendar · Model usage · System health


The main change is that the LLM router and approval engine become first-class components, rather than being hidden inside individual agents.
2. Cross-platform support: Windows and Ubuntu
Recommended approach
Use Python, Docker Compose and Playwright for the shared application logic.

The operating-system-specific code should be limited to the launcher and system integration.
Cross-platform deployment


Windows 11
- Docker Desktop
- WSL2 backend
- Python launcher
- Task Scheduler
- Chromium browser



Ubuntu
- Docker Engine
- Docker Compose
- Python launcher
- systemd user service
- Chromium browser


Shared application
Same codebase

FastAPI · LangGraph · n8n · Playwright · PostgreSQL · React

What changes between the operating systems?
Component	Windows	Ubuntu
Startup trigger	Task Scheduler	systemd user service
Launcher	Python	Python
Containers	Docker Desktop / WSL2	Docker Engine
File paths	pathlib	pathlib
Browser	Chromium	Chromium
Database	Docker volume	Docker volume
Background process	Docker	Docker
Dashboard	localhost	localhost
We will use Python's pathlib rather than hardcoded Windows or Linux paths.

Example:
from pathlib import Path

BASE_DIR = Path(__file__).resolve().parent

STORAGE_DIR = BASE_DIR / "storage"
RESUME_DIR = STORAGE_DIR / "resumes"
GENERATED_DIR = STORAGE_DIR / "generated"
EVIDENCE_DIR = STORAGE_DIR / "evidence"

for directory in [
    RESUME_DIR,
    GENERATED_DIR,
    EVIDENCE_DIR
]:
    directory.mkdir(parents=True, exist_ok=True)


Startup implementation
I would have one common launcher and two small platform-specific entry points.
launcher/
├── main.py
├── startup_prompt.py
├── service_manager.py
├── health_check.py
├── windows/
│   └── register_task.py
└── ubuntu/
    └── register_systemd.py


When the OS starts:
1. The launcher checks whether Docker is available.
2. It displays the agent startup prompt.
3. If you select Start, it starts the containers.
4. It checks PostgreSQL, FastAPI and n8n health.
5. It opens the dashboard.
6. It checks whether today's execution has already completed.
7. It resumes eligible pending work or begins the next scheduled run.
My recommendation: Develop on Ubuntu if convenient, but test Windows compatibility from the beginning. Do not develop a Linux-only application and attempt to port it at the end.
3. Multi-model LLM router with automatic failover
This is a major feature, and I would implement it as an independent Python service.
3.1 Why a model router is necessary
Suppose we configure these providers:
Priority	Provider	Model	Credential
1	Google	Gemini Flash	API key 1
2	Groq	Configured Llama model	API key 2
3	OpenAI	Configured GPT model	API key 3
4	Local	Ollama model	Local endpoint
These are example slots, not fixed model commitments.

The router should know:
- Which models are available.
- Which API keys belong to each provider.
- Which tasks each model supports.
- Which model is currently available.
- Which provider has exhausted its quota.
- When a provider can be retried.
- How much money has been spent.
Important distinction: quota exhaustion versus temporary failure
Not every API error means we should move permanently to the next provider.
Error	Action
HTTP 429 / quota exhausted	Temporarily disable affected quota bucket
Daily quota exhausted	Disable until next provider reset window
Monthly budget exhausted	Disable until budget reset
Billing or account disabled	Disable and notify
Invalid API key	Disable key and notify
Temporary network error	Retry with backoff
HTTP 5xx	Retry, then fail over
Context length exceeded	Reduce input or use compatible model
Unsupported model capability	Route to another compatible model
Also, a rate limit can be per model, per key, per project or per organization. We must track the provider's actual quota scope rather than assuming all models from one provider share the same limit.
3.2 Model routing workflow

              New AI Task
                  |
                  v
          Identify Task Type
                  |
                  v
          Determine Requirements
          (JSON / context / tokens)
                  |
                  v
          Retrieve Model Priority
                  |
                  v
          Check Model Availability
                  |
           +------+------+
           |             |
        Available      Unavailable
           |             |
           v             v
      Execute Call    Next Model
           |             |
           v             |
       API Response      |
           |             |
      +----+----+        |
      |         |        |
   Success    Failure ---+
      |
      v
  Validate Output
      |
  +---+---+
  |       |
 Valid  Invalid
  |       |
  v       v
 Save   Controlled Retry
 Result



3.3 Critical requirement: Stop for the day if all models are exhausted
We will implement a daily circuit breaker.

Example:
Illustrative LLM availability
Gemini

Daily quota exhausted

Unavailable

Groq

Rate limit reached

Unavailable

OpenAI

Monthly budget reached

Unavailable

Ollama

Not available

Offline

Daily AI execution paused

All configured inference routes are unavailable.


The system will resume on the next eligible daily run, subject to provider reset times and budget availability.

When all models are exhausted:
1. Stop creating new LLM-dependent tasks.
2. Pause affected LangGraph workflows.
3. Preserve all workflow checkpoints.
4. Stop scheduling additional LLM requests.
5. Notify you through the dashboard.
6. Save the next retry date.
7. Resume on the next day when eligible providers are available.
Importantly, this should not unnecessarily shut down PostgreSQL, the dashboard or your approval queue.

Non-LLM work can continue. For example, RSS ingestion, duplicate detection, database updates and existing email scheduling can continue without an LLM.
3.4 LLM configuration
We should never hardcode API keys into source code.
config/
    llm_config.yaml

.env
.env.example


Example llm_config.yaml:
models:
  - name: gemini_primary
    provider: google
    model: configurable_model_name
    api_key_env: GEMINI_API_KEY
    priority: 1
    enabled: true
    capabilities:
      - text
      - structured_output

  - name: groq_secondary
    provider: groq
    model: configurable_model_name
    api_key_env: GROQ_API_KEY
    priority: 2
    enabled: true
    capabilities:
      - text
      - structured_output

  - name: openai_tertiary
    provider: openai
    model: configurable_model_name
    api_key_env: OPENAI_API_KEY
    priority: 3
    enabled: true
    capabilities:
      - text
      - structured_output

  - name: local_fallback
    provider: ollama
    model: configurable_local_model
    base_url: http://ollama:11434
    priority: 4
    enabled: false


Example .env:
GEMINI_API_KEY=your_key
GROQ_API_KEY=your_key
OPENAI_API_KEY=your_key


These are placeholders. Actual model identifiers and capabilities will be configured based on the provider accounts.
3.5 Python implementation structure
agents/
└── llm_router/
    ├── router.py
    ├── registry.py
    ├── provider_factory.py
    ├── quota_manager.py
    ├── circuit_breaker.py
    ├── budget_manager.py
    ├── retry_manager.py
    ├── task_classifier.py
    ├── response_validator.py
    └── providers/
        ├── google.py
        ├── groq.py
        ├── openai.py
        └── ollama.py


A simplified router:
class LLMRouter:

    def __init__(self, registry, quota_manager):
        self.registry = registry
        self.quota_manager = quota_manager

    async def generate(self, task, messages):

        models = self.registry.get_compatible_models(task)

        for model in models:

            if not await self.quota_manager.is_available(model):
                continue

            try:
                result = await model.generate(messages)

                return result

            except QuotaExhausted:
                await self.quota_manager.disable_until_reset(
                    model
                )

            except TemporaryProviderError:
                await self.quota_manager.record_failure(
                    model
                )

        raise AllModelsUnavailable()


In the production implementation, the router will additionally enforce token budgets, request timeouts, concurrency limits, structured output validation and idempotency.
One important improvement: quota-aware scheduling
We should maintain two separate concepts:
- Provider availability: whether a request can be sent.
- Daily execution budget: whether our application should continue using AI today.
For example, even if Gemini becomes available again after a short rate limit, the system should respect the daily usage policy and not repeatedly hammer it.
The daily circuit breaker should reset based on the configured local timezone, initially Asia/Kolkata, and provider-specific reset windows must be respected.
4. Email approval and scheduling — revised workflow
This is another significant architectural change.

Previously, we generated an email and sent it after approval.

Now we will create a persistent email draft approval system.

An email will never be sent just because it was generated.
4.1 New email lifecycle

Application Submitted
        |
        v
Recruiter Discovery
        |
        v
Contact Verification
        |
        v
Check Existing Outreach
        |
        v
Generate Personalized Email
        |
        v
Save Email Draft
        |
        v
Save Approval Record
        |
        v
WAIT FOR HUMAN APPROVAL
        |
   +----+-----------------+
   |                      |
   v                      v
Approved               Not Approved
   |                      |
   v                      v
Ask Sending Time       Keep Pending
   |                      |
   v                      v
Default 10 AM          7-Day Expiry
   |                      |
   v                      v
Schedule Email         Mark Expired
   |                      |
   v                      v
Gmail API              Keep in Database
   |
   v
Verify Message Sent
   |
   v
Update Outreach Record



4.2 Email draft approval interface
We will create a dedicated dashboard section called Email Approval Center.
Email approval center
Pending approval

COMPANY

Example Technologies

RECRUITER

Priya Sharma · Talent Acquisition

RECIPIENT

priya@example.com

Subject

Application for Backend Software Engineer – [Your Name]

Draft email

Hi Priya,

I came across the Backend Software Engineer opportunity at Example Technologies and found it aligned with my experience in backend development, distributed systems and AI automation.

I'm currently working as a Technical Lead at HCLTech and would appreciate the opportunity to discuss how I could contribute to your engineering team.

I've attached my resume for your consideration.

Best regards,

[Your Name]
Draft created: 29 Dec 2026
7-day review window

When should this email be sent?
Default sending time

10:00 AM

The approval interface will let you select a different date and time.

Illustrative dashboard mock-up, not a live Gmail draft.
Approval decisions
There are three possible outcomes.
Your action	System response
Approve	Ask/confirm sending date and time; schedule
Reject	Mark rejected; never send
No action for seven days	Mark expired; retain draft for inspection
The expiry process must not delete the draft or the original approval record.
4.3 Sending-time logic
The default should be 10:00 AM in your configured timezone.

My proposed logic:
- You approve at 8:00 AM: default to 10:00 AM that day.
- You approve at 11:00 AM: default to 10:00 AM the following day.
- You approve at 10:00 AM exactly: schedule the next available 10:00 AM slot to avoid race conditions.
- You select another time: use your selected time.
- You reject: cancel sending.
- You do not respond within seven days: expire the approval.
We will use timezone-aware timestamps, not naive datetime values.

Initial timezone:
APP_TIMEZONE=Asia/Kolkata
DEFAULT_EMAIL_SEND_TIME=10:00
EMAIL_APPROVAL_EXPIRY_DAYS=7


If you approve an email and it is scheduled for a future date, the email can be sent after the original seven-day review period because the approval has already been granted. The seven-day rule applies to the pending approval, not an already-approved scheduled message.
4.4 Email storage
I recommend saving the email in two forms:
1. PostgreSQL stores the draft content and approval state.
2. Local storage stores a .eml representation and any generated attachments.
Folder structure:
storage/
└── emails/
    ├── pending/
    │   ├── email_1001.eml
    │   └── email_1002.eml
    │
    ├── approved/
    │   └── email_1003.eml
    │
    ├── rejected/
    │
    ├── expired/
    │
    └── sent/
        └── email_1004.eml


The file is an archived copy; PostgreSQL remains the source of truth.
5. Revised database architecture
We need to expand the original database to support multi-model quotas, email approval, scheduled sending and cross-platform execution.

I would use PostgreSQL with SQLAlchemy and Alembic.
5.1 Complete database table list
I would organize the database into six logical modules.
Module	Tables
Candidate	candidate_profiles, resumes, candidate_preferences
Job discovery	job_sources, companies, jobs, job_snapshots
Applications	applications, application_answers, application_documents
Recruiter outreach	recruiters, outreach, email_drafts, email_attachments
Approval and scheduling	approvals, scheduled_tasks, execution_events
Infrastructure and AI	llm_providers, llm_models, llm_usage, llm_quota_state, workflow_runs, audit_logs, system_settings
Let's understand the important tables.
5.2 Candidate and resume tables
candidate_profiles
Column	Type
id	UUID PK
first_name	VARCHAR
last_name	VARCHAR
email	VARCHAR
phone	VARCHAR
linkedin_url	TEXT
github_url	TEXT
current_company	VARCHAR
current_role	VARCHAR
years_experience	NUMERIC
timezone	VARCHAR
created_at	TIMESTAMPTZ
resumes
Column	Type
id	UUID PK
candidate_id	UUID FK
file_path	TEXT
file_hash	VARCHAR
resume_type	VARCHAR
extracted_content	JSONB
version	INTEGER
created_at	TIMESTAMPTZ
resume_type could be:
- MASTER
- BACKEND
- AI_ML
- SOFTWARE_ENGINEERING
- CUSTOM
The master resume will be the source of truth. Tailored resumes must not introduce fabricated experience or achievements.
5.3 Jobs and applications
jobs
Column	Type
id	UUID PK
source_id	UUID FK
company_id	UUID FK
external_job_id	VARCHAR
title	VARCHAR
description	TEXT
application_url	TEXT
location	VARCHAR
employment_type	VARCHAR
salary_min	NUMERIC
salary_max	NUMERIC
match_score	NUMERIC
eligibility_status	VARCHAR
job_status	VARCHAR
discovered_at	TIMESTAMPTZ
Add a unique constraint on (source_id, external_job_id) where the external ID is available.

applications
Column	Type
id	UUID PK
job_id	UUID FK
resume_id	UUID FK
status	VARCHAR
application_method	VARCHAR
submission_reference	VARCHAR
submitted_at	TIMESTAMPTZ
confirmation_evidence_path	TEXT
last_checked_at	TIMESTAMPTZ
We should also have a uniqueness rule for the candidate and job combination to prevent repeat applications.
5.4 Recruiter and email tables
recruiters
Column	Type
id	UUID PK
company_id	UUID FK
name	VARCHAR
email	VARCHAR
profile_url	TEXT
contact_source	VARCHAR
verification_status	VARCHAR
created_at	TIMESTAMPTZ
outreach
Column	Type
id	UUID PK
recruiter_id	UUID FK
job_id	UUID FK
email_draft_id	UUID FK
outreach_status	VARCHAR
sent_at	TIMESTAMPTZ
gmail_message_id	VARCHAR
email_drafts

This is a new essential table.
Column	Type
id	UUID PK
recruiter_id	UUID FK
job_id	UUID FK
recipient	VARCHAR
subject	TEXT
body	TEXT
attachment_paths	JSONB
draft_file_path	TEXT
draft_status	VARCHAR
generated_at	TIMESTAMPTZ
expires_at	TIMESTAMPTZ
approved_at	TIMESTAMPTZ
rejected_at	TIMESTAMPTZ
scheduled_at	TIMESTAMPTZ
sent_at	TIMESTAMPTZ
gmail_message_id	VARCHAR
Possible draft_status values:
PENDING_APPROVAL
APPROVED
REJECTED
EXPIRED
SCHEDULED
SENDING
SENT
FAILED
CANCELLED


Notice that we distinguish APPROVED from SCHEDULED and SENT. These are different stages and should never be conflated.
5.5 Approval table
approvals
Column	Type
id	UUID PK
entity_type	VARCHAR
entity_id	UUID
approval_type	VARCHAR
proposed_content	JSONB
approval_status	VARCHAR
created_at	TIMESTAMPTZ
expires_at	TIMESTAMPTZ
decided_at	TIMESTAMPTZ
decision_notes	TEXT
entity_type can represent:
- APPLICATION
- EMAIL_DRAFT
- APPLICATION_ANSWER
- RECRUITER_CONTACT
This lets us use one common approval infrastructure instead of creating a separate mechanism for every agent.

For stronger referential integrity, we can add typed foreign-key relationships for the important entity types instead of relying exclusively on polymorphic references.
5.6 Scheduled tasks table
scheduled_tasks

This table handles email scheduling and other deferred actions.
Column	Type
id	UUID PK
task_type	VARCHAR
entity_id	UUID
scheduled_at	TIMESTAMPTZ
timezone	VARCHAR
status	VARCHAR
retry_count	INTEGER
idempotency_key	VARCHAR UNIQUE
executed_at	TIMESTAMPTZ
created_at	TIMESTAMPTZ
Examples:
SEND_EMAIL
EMAIL_APPROVAL_EXPIRY
JOB_DISCOVERY
FOLLOW_UP_EMAIL
RETRY_FAILED_APPLICATION


5.7 LLM management tables
This is the other major database addition.

llm_providers
Column	Type
id	UUID PK
provider_name	VARCHAR
enabled	BOOLEAN
priority	INTEGER
credential_reference	VARCHAR
created_at	TIMESTAMPTZ
llm_models
Column	Type
id	UUID PK
provider_id	UUID FK
model_name	VARCHAR
task_capabilities	JSONB
priority	INTEGER
enabled	BOOLEAN
context_limit	INTEGER
max_output_tokens	INTEGER
llm_usage
Column	Type
id	UUID PK
model_id	UUID FK
workflow_run_id	UUID FK
task_type	VARCHAR
input_tokens	INTEGER
output_tokens	INTEGER
estimated_cost	NUMERIC
response_status	VARCHAR
created_at	TIMESTAMPTZ
llm_quota_state
Column	Type
id	UUID PK
model_id	UUID FK
quota_scope	VARCHAR
available	BOOLEAN
unavailable_reason	VARCHAR
reset_at	TIMESTAMPTZ
cooldown_until	TIMESTAMPTZ
last_checked_at	TIMESTAMPTZ
The quota_scope is important. It lets us distinguish a key-level limit from a model-level or project-level limit.

system_settings

We will store configurable application settings such as:
- Daily execution status.
- Application timezone.
- Default email sending time.
- Email approval expiry duration.
- LLM budget.
- Discovery frequency.
- Browser execution mode.
- Current application version.
API secrets themselves should not be stored in plaintext in this table.
6. Complete ER diagram
Here is the revised relational structure.
CANDIDATE_PROFILESRESUMESCANDIDATE_PREFERENCESJOB_SOURCESJOBSCOMPANIESJOB_SNAPSHOTSAPPLICATIONSAPPLICATION_ANSWERSAPPLICATION_DOCUMENTSRECRUITERSEMAIL_DRAFTSAPPROVALSSCHEDULED_TASKSOUTREACHLLM_PROVIDERSLLM_MODELSLLM_USAGELLM_QUOTA_STATEWORKFLOW_RUNSEXECUTION_EVENTSAUDIT_LOGSownsconfiguresprovidespostspreservesreceivesused_forcontainsattachesemploysreceivesrelates_torequiresschedulesbecomesoffersgeneratestracksconsumesgeneratesrecordsrecords





A few implementation details:
- companies is a separate table so we don't store the same company repeatedly.
- email_drafts stores every generated draft, including rejected and expired drafts.
- outreach records actual communication activity.
- llm_usage provides cost and token accounting.
- llm_quota_state provides failover decisions.
- workflow_runs provides resumable execution history.
For database consistency, the application and email approval records will be updated inside transactions. Email sending itself will use an outbox pattern so a database transaction and an external Gmail request cannot silently get out of sync.

7. Detailed coding workflows
Now let's translate the architecture into actual development workflows.

I recommend implementing eight main workflows.
Workflow 1 — Application startup
Files involved:
launcher/
├── main.py
├── startup_prompt.py
├── service_manager.py
└── health_check.py


Execution:
OS Boot
  |
  v
Launcher Starts
  |
  v
Display Start Prompt
  |
  +---- No --> Exit
  |
  +---- Yes
          |
          v
      Docker Compose Up
          |
          v
      Health Checks
          |
          v
      FastAPI Ready
          |
          v
      PostgreSQL Ready
          |
          v
      n8n Ready
          |
          v
      Check Daily Execution State
          |
          v
      Resume Eligible Work


The launcher should not itself run the job application agent. It should only manage the application services.

That way, we can replace the launcher with a cloud deployment without changing any agent logic.
Workflow 2 — Job discovery
Files involved:
integrations/
    weworkremotely/
    greenhouse/
    lever/
    ashby/

backend/
    services/
        job_ingestion.py
        deduplication.py
        job_normalizer.py

n8n/
    workflows/
        job_discovery.json


Execution:
1. n8n triggers the job discovery workflow.
2. Each source connector fetches available jobs.
3. Raw responses are normalized into a common schema.
4. Python validates mandatory fields.
5. PostgreSQL checks for duplicates.
6. New jobs are inserted.
7. Job IDs are submitted to the LangGraph evaluation queue.
For job discovery, use RSS and public job-board endpoints wherever possible. Playwright should not be the default discovery mechanism.
Workflow 3 — Job matching and resume tailoring
Files involved:
agents/
    graphs/
        job_matching.py

    nodes/
        extract_requirements.py
        check_eligibility.py
        calculate_match.py
        generate_resume.py

    llm_router/
        router.py


Execution:
New Job ID
    |
    v
Load Resume Profile
    |
    v
Extract Mandatory Requirements
    |
    v
Python Eligibility Checks
    |
    v
Semantic / Keyword Matching
    |
    v
Match Score
    |
    +---- Not Eligible --> Save Rejection
    |
    +---- Eligible
            |
            v
      Resume Tailoring
            |
            v
      Validate Resume Claims
            |
            v
      Save New Resume Version
            |
            v
      Application Queue


Use deterministic matching for hard requirements and an LLM for nuanced semantic interpretation.

We should not call an LLM for every field.
Workflow 4 — Application form automation
Files involved:
browser/
    core/
    adapters/
    forms/
    verification/

agents/
    graphs/
        application.py


Execution:
1. Load the application record.
2. Determine which ATS is being used.
3. Load the corresponding adapter.
4. Open the application page.
5. Extract form fields.
6. Match fields with verified candidate data.
7. Fill known answers.
8. Detect questions requiring personal judgment.
9. Pause through LangGraph when necessary.
10. Resume after approval.
11. Validate the completed form.
12. Submit only when permitted and authorized.
13. Verify the confirmation.
14. Update the application database.
We should have a separate application state machine:
DISCOVERED
    |
ELIGIBLE
    |
PREPARING
    |
AWAITING_ANSWER
    |
READY_TO_SUBMIT
    |
SUBMITTING
    |
SUBMITTED


Additional terminal or exception states:
REJECTED
FAILED
EXPIRED
MANUAL_ACTION_REQUIRED
SUBMISSION_UNKNOWN


SUBMISSION_UNKNOWN is especially important. If the browser crashes during submission, we must verify the result before attempting another submission.
Workflow 5 — Recruiter discovery and draft generation
Files involved:
agents/
    graphs/
        recruiter_outreach.py

    nodes/
        recruiter_finder.py
        contact_verifier.py
        duplicate_contact_checker.py
        email_generator.py

backend/
    services/
        email_draft_service.py


Execution:
Successful Application
       |
       v
Find Relevant Recruiter
       |
       v
Verify Contact
       |
       v
Check Previous Outreach
       |
       +---- Already Contacted --> Skip
       |
       +---- New Contact
                |
                v
         Generate Email
                |
                v
         Validate Claims
                |
                v
         Save Email Draft
                |
                v
         Create Approval Record
                |
                v
         Notify Dashboard


The email generator should use the actual job description, your profile and relevant company information.

It must not send the same generic email to every recruiter.
Workflow 6 — Email approval and expiry
Files involved:
backend/
    services/
        approval_service.py
        email_draft_service.py
        expiry_service.py

frontend/
    approvals/
    email-review/


The approval service creates the approval record and sets:
from datetime import timedelta

expires_at = created_at + timedelta(days=7)


The expiry workflow checks pending approvals.
Pending Email Approvals
          |
          v
   Check Expiry Time
          |
     +----+----+
     |         |
  Not Due    Expired
     |         |
     v         v
  Remain     Mark EXPIRED
  Pending       |
                v
         Keep Draft in DB
                |
                v
         Remove from Active
         Approval Queue


Expired drafts remain searchable through the dashboard's historical email section.

We should also retain the original draft content and its generated version, so that any later inspection is meaningful.
Workflow 7 — Email scheduling and sending
This is independent of email generation.

Files involved:
backend/
    services/
        email_scheduler.py
        email_sender.py
        outbox_service.py

integrations/
    gmail/
        client.py
        oauth.py
        sender.py


Execution:
Email Approved
      |
      v
Ask Sending Time
      |
      v
Default = 10:00 AM
      |
      v
Create Scheduled Task
      |
      v
Save in PostgreSQL
      |
      v
Wait Until Scheduled Time
      |
      v
Check Approval Still Valid
      |
      v
Check Recipient and Attachments
      |
      v
Send Through Gmail API
      |
      v
Verify Result
      |
      v
Update EMAIL_DRAFT
      |
      v
Update OUTREACH
      |
      v
Write Audit Log


I would use a database-backed scheduler rather than relying solely on n8n's in-memory execution timing.

Why?

Because the laptop may shut down between approval and sending.

When it restarts, the scheduler reads the pending tasks and executes overdue tasks safely according to their stored sending time and policy.

Sending safety: Each scheduled email will have a unique idempotency key. The system will also check its delivery state before retrying, to avoid duplicate recruiter emails after a network interruption.
Workflow 8 — LLM quota management
Files involved:
agents/
    llm_router/
        router.py
        quota_manager.py
        budget_manager.py
        circuit_breaker.py
        registry.py

backend/
    services/
        llm_monitor.py


Execution:
LLM Task Requested
       |
       v
Check Daily AI Circuit Breaker
       |
       +---- Open --> Pause AI Task
       |
       +---- Closed
                |
                v
         Select Compatible Model
                |
                v
         Check Quota and Budget
                |
           +----+----+
           |         |
        Available  Exhausted
           |         |
           v         v
       API Call   Next Model
           |         |
       +---+---+     |
       |       |     |
    Success  Failure |
       |       |     |
       v       +-----+
    Save Result
       |
       v
    Update Usage


When every model becomes unavailable, we set a global daily circuit breaker.
daily_ai_status = PAUSED
pause_reason = ALL_MODELS_EXHAUSTED
resume_at = NEXT_ELIGIBLE_DAY


The system then stops all new AI calls for that day.
8. Revised n8n workflow organization
I would not put everything into one massive n8n workflow.

Create separate workflows, each with a single responsibility.
Workflow ID	Name	Trigger
WF-01	Startup Health Check	Webhook / launcher
WF-02	Job Discovery	Daily scheduler
WF-03	Job Ingestion	New jobs
WF-04	Job Evaluation	New eligible records
WF-05	Application Execution	Application queue
WF-06	Approval Notifications	Pending approval
WF-07	Email Draft Creation	Successful application
WF-08	Email Expiry	Scheduled daily check
WF-09	Email Scheduling	Approved draft
WF-10	Email Sending	Due scheduled task
WF-11	LLM Quota Monitoring	Provider events / periodic check
WF-12	Follow-up Management	Daily scheduler
WF-13	Backup Management	Daily scheduler
WF-14	System Monitoring	Periodic health check
n8n versus Python responsibilities
I would be strict about this separation.
Task	n8n	Python
Start scheduled workflows	Yes	No
Call job source APIs	Yes	Sometimes
Normalize complicated job data	No	Yes
Run LangGraph	Trigger only	Yes
Maintain LLM quota logic	Trigger/notify	Yes
Execute Playwright	Trigger worker	Yes
Maintain approval state	Trigger/notify	Yes
Schedule persistent email	Trigger worker	Yes
Send Gmail messages	Trigger sender	Yes
Database business rules	No	Yes
n8n is the orchestrator, not the application's business logic database.
9. Final project code structure
After incorporating all the changes, this is the repository structure I recommend.
personal-ai-job-agent/
│
├── launcher/
│   ├── main.py
│   ├── startup_prompt.py
│   ├── service_manager.py
│   ├── health_check.py
│   ├── windows/
│   │   └── register_task.py
│   └── ubuntu/
│       └── register_systemd.py
│
├── frontend/
│   ├── app/
│   │   ├── dashboard/
│   │   ├── jobs/
│   │   ├── applications/
│   │   ├── recruiters/
│   │   ├── approvals/
│   │   ├── emails/
│   │   ├── llm-usage/
│   │   └── settings/
│   ├── components/
│   └── services/
│
├── backend/
│   ├── main.py
│   ├── api/
│   │   ├── jobs.py
│   │   ├── applications.py
│   │   ├── recruiters.py
│   │   ├── approvals.py
│   │   ├── emails.py
│   │   └── system.py
│   │
│   ├── database/
│   │   ├── connection.py
│   │   ├── models/
│   │   └── repositories/
│   │
│   ├── services/
│   │   ├── job_service.py
│   │   ├── application_service.py
│   │   ├── approval_service.py
│   │   ├── email_draft_service.py
│   │   ├── email_scheduler.py
│   │   ├── email_sender.py
│   │   ├── expiry_service.py
│   │   └── backup_service.py
│   │
│   └── schemas/
│
├── agents/
│   ├── graphs/
│   │   ├── job_discovery.py
│   │   ├── job_matching.py
│   │   ├── application.py
│   │   └── recruiter_outreach.py
│   │
│   ├── nodes/
│   ├── prompts/
│   ├── validators/
│   ├── llm_router/
│   │   ├── router.py
│   │   ├── registry.py
│   │   ├── quota_manager.py
│   │   ├── budget_manager.py
│   │   ├── circuit_breaker.py
│   │   ├── retry_manager.py
│   │   └── providers/
│   │
│   └── state/
│       └── schemas.py
│
├── browser/
│   ├── core/
│   ├── adapters/
│   ├── detectors/
│   ├── forms/
│   ├── verification/
│   └── worker.py
│
├── integrations/
│   ├── weworkremotely/
│   ├── greenhouse/
│   ├── lever/
│   ├── ashby/
│   ├── naukri/
│   ├── linkedin/
│   ├── indeed/
│   └── gmail/
│
├── n8n/
│   └── workflows/
│
├── storage/
│   ├── resumes/
│   ├── generated/
│   ├── emails/
│   │   ├── pending/
│   │   ├── approved/
│   │   ├── rejected/
│   │   ├── expired/
│   │   └── sent/
│   ├── evidence/
│   └── backups/
│
├── migrations/
├── tests/
│   ├── unit/
│   ├── integration/
│   ├── browser/
│   └── end_to_end/
│
├── config/
│   ├── settings.yaml
│   └── llm_config.yaml
│
├── docker-compose.yml
├── Dockerfile
├── .env.example
├── pyproject.toml
└── README.md


Important code design decisions
1. Use a service/repository architecture.

The API should not directly execute SQL queries everywhere.

For example:
API endpoint
    |
    v
ApplicationService
    |
    v
ApplicationRepository
    |
    v
PostgreSQL


This makes it easier to test, replace database implementations and maintain business rules.

2. Use Pydantic for data validation.

Every job, application, recruiter and LLM response should have a defined schema.

3. Use LangGraph checkpoints.

Application workflows should resume from persisted states.

4. Use a database-backed task queue.

Scheduled emails, pending applications and deferred retries must survive operating-system restarts.

5. Use structured logging.

Every action should have:
- Execution ID.
- Job ID.
- Application ID.
- Model ID, if applicable.
- Timestamp.
- Result.
- Failure reason.
6. Keep browser adapters isolated.

Website changes should not require modifications to the matching agent or database.
10. Docker configuration and deployment
I would make the project container-based from the beginning.

Suggested services:
Container	Responsibility
frontend	Dashboard
backend	FastAPI
postgres	Main database
n8n	Workflow automation
browser-worker	Playwright
scheduler	Scheduled tasks and email dispatch
ollama	Optional local inference
Not all services need to run continuously. For example, Ollama can be started only when local inference is required.

The browser worker should be isolated from the main backend, with limited permissions and access to only the files and browser sessions it needs.
Local deployment
docker compose up -d


Stop services
docker compose stop


Inspect services
docker compose ps


View logs
docker compose logs -f


For Ubuntu, Docker Engine is sufficient. For Windows, Docker Desktop with WSL2 is a practical option.

For future hosting, we can deploy the same services on a Linux VM. The database and storage should be moved with backups and migrations, rather than relying on container-local data.
11. Testing strategy
I would not allow the agent to start sending emails or submitting applications immediately after development.

We need controlled testing.
Test stage	What we verify
Unit tests	Matching, quota logic, approval expiry
Database tests	Constraints, transactions, duplicate detection
LLM tests	Provider failover and structured output
Browser tests	Form extraction and filling
Approval tests	Pause, approve, reject and resume
Email tests	Draft, schedule, expiry and sending
Restart tests	Recovery after laptop shutdown
End-to-end tests	Entire job-to-application lifecycle
For initial development, use mock job listings, a test Gmail account and local dummy application forms.

I would also specifically test these scenarios:
1. Gemini quota exhausted, Groq available.
2. Gemini and Groq exhausted, OpenAI available.
3. All providers exhausted.
4. Provider becomes available the next day.
5. Laptop shuts down after an email is approved but before it is sent.
6. Email remains pending for seven days.
7. Email is approved at 11:00 AM.
8. Email is rejected.
9. A previously submitted job is discovered again.
10. Browser crashes immediately after clicking Submit.
These tests will determine whether the system is genuinely reliable.
12. Development order I recommend
We should not build all modules simultaneously. Some modules depend heavily on others.
Implementation sequence
1. Foundation and cross-platform setup
   
   Python environment, Docker, launcher, FastAPI, PostgreSQL, migrations.
   Priority 1
2. Database and candidate profile
   
   Complete schema, resume parser, candidate preferences, file storage and repositories.
3. LLM router
   
   Provider registry, API keys, task routing, quota tracking, failover and daily circuit breaker.
4. Job discovery and matching
   
   We Work Remotely, Greenhouse, Lever, Ashby, other permitted connectors, deduplication and scoring.
5. LangGraph agent
   
   Job evaluation, resume tailoring, application question handling and persistent checkpoints.
6. Playwright execution
   
   ATS detection, adapters, application forms, upload and submission verification.
7. Approval dashboard
   
   Application approval, unknown answers, email draft review and rejection/expiry.
8. Recruiter outreach and scheduling
   
   Gmail OAuth, draft storage, seven-day approval expiry, 10 AM default and scheduled sending.
9. Production hardening
   
   Testing, backups, recovery, security, logging and cloud deployment readiness.

13. Final architectural decisions — consolidated
Requirement	Final decision
OS	Windows + Ubuntu
Preferred server OS	Ubuntu
Local execution	Docker Compose
Cloud readiness	Same containerized services
Workflow orchestration	n8n
AI agents	LangGraph
Browser automation	Playwright
Backend	FastAPI
Database	PostgreSQL
Database migrations	Alembic
LLM providers	Multiple configurable API providers
LLM failover	Priority-based automatic switching
LLM exhaustion	Pause AI tasks until next eligible day
LLM usage	Persisted token and cost tracking
Email creation	Automatic draft generation
Email storage	PostgreSQL + .eml archive
Email approval	Mandatory
Approval expiry	Seven days
Expired email	Retain for inspection
Default sending time	10:00 AM
Email scheduling	Database-backed scheduler
Recruiter tracking	Permanent database records
Application submission	Automatic where permitted and authorized
Human approval	Required for unknown or judgment-dependent answers
Backups	Automatic local backups
Dashboard	React + Next.js
14. What I would implement first
My recommendation is to begin with the infrastructure rather than immediately building the agents.

The first deliverable should be a working local application with:
1. Windows/Ubuntu-compatible launcher.
2. Docker Compose setup.
3. PostgreSQL database.
4. Complete initial Alembic migrations.
5. FastAPI backend.
6. Candidate profile and resume management.
7. LLM provider registry and quota manager.
8. Dashboard showing system health and model availability.
This creates the foundation on which all subsequent automation can run.

One important engineering decision: The LLM router, approval engine and database scheduler should be implemented before the autonomous browser agent. Otherwise, we risk building an automation that can perform actions but cannot reliably manage costs, approvals or recovery.

The resulting product will be local-first, persistent across restarts, independent of any single LLM provider, and deployable to a cloud server without redesigning its core architecture.