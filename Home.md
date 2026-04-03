# Agentic Accelerator Framework Wiki

Welcome to the **Agentic Accelerator Framework** wiki — a living record of
building, extending, and operating the framework's four domains (Security,
Accessibility, Code Quality, and FinOps) using custom GitHub Copilot agents,
GitHub Advanced Security, and Microsoft Defender for Cloud.

This wiki captures real, non-deterministic agentic sessions where Copilot
automode and subagents scaffold entire repositories, generate sample
applications, build SARIF converters, produce Power BI PBIPs, create workshop
labs, and automate screenshot capture — all from a single prompt invocation.

## DIY: Build the Code Quality Domain

The [DIY guide](https://github.com/devopsabcs-engineering/agentic-accelerator-framework/blob/main/docs/DIY-Code-Quality-Domain.md)
walks through creating the Code Quality domain's two repositories —
`code-quality-scan-demo-app` (scanner platform with 5 sample apps in C#,
Python, Java, TypeScript, and Go) and `code-quality-scan-workshop` (10
hands-on labs). The following sections document a live Copilot automode session
executing this guide end-to-end.

### Launching Copilot Automode

With the Agentic Accelerator Framework workspace open in VS Code, the
`/scaffold-domain domain=code-quality` prompt is invoked. Copilot enters
automode and the `DomainScaffolder` agent begins orchestrating the build. The
Copilot Chat panel shows the agent's plan with a todo list tracking each
scaffolding phase:

<img alt="VS Code Copilot Chat in automode with DomainScaffolder agent showing the initial scaffolding plan and todo list for the Code Quality domain" src="https://github.com/user-attachments/assets/e8a5b151-f1ed-4610-b56f-dc9c026441b6" />

Progress can be monitored in VS Code's Explorer panel or by watching newly
created repositories appear in the GitHub organization:

<img alt="VS Code Explorer panel showing the workspace file tree updating as the DomainScaffolder agent generates new files and directories" src="https://github.com/user-attachments/assets/5ea33cc3-9894-479a-be27-33ffcb1c5814" />

## Non-Deterministic Journey #1

Each run of the scaffolding agent produces a slightly different execution path
— this is the nature of agentic workflows. The following screenshots document
the first full journey from invocation to completion.

### Phase 1: Repository Structure and Planning

The agent analyzes the existing Accessibility and FinOps domain structures to
determine the target layout for Code Quality. It reads the Domain Parity and
Contribution Guide, the domain scaffolding skill, and the DIY documentation:

<img alt="VS Code Copilot Chat showing the DomainScaffolder agent analyzing existing domain repositories for structural parity — reading domain-parity-and-contribution.md and SKILL.md" src="https://github.com/user-attachments/assets/3004b4e6-6e4c-42ac-ba3f-5cf03148ff9f" />

The agent formulates its execution plan, identifying all artifacts to generate
— repository scaffolds, GitHub Actions workflows, SARIF converters, bootstrap
scripts, and Copilot configuration files:

<img alt="VS Code Copilot Chat displaying the DomainScaffolder execution plan with phases for repository creation, sample app generation, pipeline setup, and workshop labs" src="https://github.com/user-attachments/assets/34f2ab2e-9689-4b15-93ac-b2a154f6f68d" />

### Phase 2: Subagent Delegation

The workload is substantial — 5 sample apps, 10 workshop labs, SARIF
converters, Power BI PBIP, bootstrap scripts, and CI/CD pipelines. The
DomainScaffolder delegates to subagents (Explore for codebase research, Phase
Implementor for file generation) to divide and parallelize the work:

<img alt="VS Code Copilot Chat showing subagent delegation — DomainScaffolder invoking Explore subagent for codebase analysis and Phase Implementor for file creation" src="https://github.com/user-attachments/assets/3b4e7a05-fcee-4cbc-8293-63365444c647" />

### Phase 3: Scaffolding in Progress

With subagents active, files begin materializing. The agent creates directory
structures, generates configuration files, and writes initial source code:

<img alt="VS Code Copilot Chat showing active file generation — agent creating .github/workflows, src/converters, and infra directories with progress updates in the todo list" src="https://github.com/user-attachments/assets/b86075b0-516f-4edb-acec-0aefb1d411cf" />

The scaffolding continues with GitHub Actions workflow files, Dockerfile
templates, and Bicep infrastructure definitions:

<img alt="VS Code Copilot Chat displaying continued scaffolding output — workflow YAML files and infrastructure-as-code templates being generated" src="https://github.com/user-attachments/assets/ff6c7871-106d-4fcf-8892-9f625ccb423e" />

### Phase 4: Repository Content Emerging

Switching to the VS Code Explorer, the generated file tree becomes visible.
The demo-app repository takes shape with its expected structure — `src/`,
`infra/`, `.github/workflows/`, `scripts/`, and Copilot artifacts:

<img alt="VS Code Explorer showing the code-quality-scan-demo-app repository structure with src/converters, infra/main.bicep, .github/workflows, scripts, and agents directories" src="https://github.com/user-attachments/assets/729c35e5-1da4-4eb5-84ea-9adbf30244db" />

The workshop repository scaffolding has not started yet at this point — the
agent completes the demo-app first before moving to the workshop:

<img alt="VS Code Explorer showing the demo-app repository populated while the workshop repository is still empty — sequential scaffolding approach" src="https://github.com/user-attachments/assets/2ac05a05-56bb-4adb-93f0-edb17aaa7bea" />

Back in the Copilot Chat panel, the agent reports progress on the demo-app
structure and prepares to generate the 5 sample applications:

<img alt="VS Code Copilot Chat showing demo-app repository structure complete — agent transitioning to sample app generation phase with updated todo list" src="https://github.com/user-attachments/assets/ee6712da-31b4-488c-997e-c83687bf83bd" />

### Phase 5: Sample App Generation

The agent begins creating the 5 sample applications, each with intentional
code quality violations to serve as scanner targets. The apps span C# (ASP.NET
Minimal API), Python (Flask), Java (Spring Boot), TypeScript (Next.js), and
Go (stdlib net/http):

<img alt="VS Code Explorer showing code-quality-demo-app-001 through demo-app-005 directories being created with language-specific project files — C#, Python, Java, TypeScript, Go" src="https://github.com/user-attachments/assets/af7569c7-20ed-4416-98a2-520f051ecca8" />

The generation follows a deliberate order — C# first, then Python, then Java,
with each app including `infra/main.bicep`, `Dockerfile`,
`start-local.ps1`/`stop-local.ps1`, and an intentionally incomplete test
suite:

<img alt="VS Code Copilot Chat showing sequential sample app generation — C# ASP.NET app complete, Python Flask app in progress, Java Spring Boot queued" src="https://github.com/user-attachments/assets/9e738fc4-bc15-4e5a-ac6d-9c89e0167c6a" />

### Phase 6: Screenshot Automation and Power BI

With sample apps generated, the agent moves to screenshot automation. It
creates `capture-screenshots.ps1` and `screenshot-manifest.json` for
manifest-driven screenshot capture across all workshop labs:

<img alt="VS Code Copilot Chat showing screenshot automation generation — creating capture-screenshots.ps1 with manifest-driven capture supporting freeze-execute, playwright-navigate, and script methods" src="https://github.com/user-attachments/assets/47a7e5f1-7c34-4715-bd95-26a03047d1d8" />

The agent also generates the Power BI PBIP — a star schema semantic model with
`Fact_CodeQualityFindings`, dimension tables, and four report pages (Quality
Overview, Coverage by Repository, Complexity Analysis, Test Generation
Tracking):

<img alt="VS Code Explorer showing generated power-bi directory with TMDL semantic model files, Fact_CodeQualityFindings table definition, and dimension tables for Date, Repository, ScanTool, Language, and Severity" src="https://github.com/user-attachments/assets/ba88aa6f-8c1a-47ae-9e57-57d98cdf01af" />

### Phase 7: Workshop Labs

The final major phase generates the 10 workshop labs (Labs 00–08 plus ADO
variants for Labs 06 and 07). Each lab directory includes step-by-step
instructions, expected outputs, and platform-specific sections:

<img alt="VS Code Explorer showing the workshop repository with lab-00 through lab-08 directories, plus lab-06-ado and lab-07-ado, each containing README.md and step files" src="https://github.com/user-attachments/assets/57aef4ee-4562-46bb-a3f6-bb4843b93f51" />

### Completion

The DomainScaffolder agent marks the task complete. The todo list shows all
phases finished — repository structure, sample apps, SARIF converters,
bootstrap scripts, GitHub Actions workflows, Power BI PBIP, screenshot
automation, and workshop labs:

<img alt="VS Code Copilot Chat showing DomainScaffolder task complete — all todo items checked, final summary reporting repositories scaffolded with full domain parity" src="https://github.com/user-attachments/assets/8c0d19dd-e764-475c-aa57-6b4a9fca84b2" />

## Verification of What Was Done in First Iteration

After the DomainScaffolder completes, manual verification is essential.
Agentic scaffolding produces the bulk of the artifacts, but several
configuration steps require human review before the repositories are
production-ready. The checklist below documents each finding from the first
iteration.

### Template Repository Flag

The `code-quality-scan-workshop` repository was created as a regular repo
instead of a GitHub template repository. The "Template repository" checkbox
in **Settings → General** must be enabled manually so that new workshop
instances can be created via **Use this template**:

<img alt="GitHub repository Settings page for code-quality-scan-workshop showing the Template repository checkbox unchecked — needs to be enabled manually" src="https://github.com/user-attachments/assets/827811a6-b459-4b78-80e8-aa958ba72ac9" />

### GitHub Pages Enablement

GitHub Pages was not enabled on the workshop repository during scaffolding.
Navigate to **Settings → Pages** and select the deployment branch (typically
`main` or `gh-pages`) and folder (`/docs` or root) to activate the workshop
site:

<img alt="GitHub Pages settings for code-quality-scan-workshop showing Pages not yet enabled — Source dropdown set to None" src="https://github.com/user-attachments/assets/d44f5e09-f3f6-4021-b101-950bbfc284fe" />

Once Pages is enabled and the source branch is configured, GitHub deploys the
Jekyll-based site. The Pages settings page confirms the deployment URL:

<img alt="GitHub Pages settings after enabling Pages — deployment source configured, site URL shown as devopsabcs-engineering.github.io/code-quality-scan-workshop" src="https://github.com/user-attachments/assets/b13e9c82-55ab-44ef-b288-17826cc987c7" />

### Pipeline Trigger Verification

Enabling Pages should trigger the initial GitHub Actions deployment pipeline.
Check the **Actions** tab to confirm the workflow runs successfully. The first
run builds and deploys the Jekyll site:

<img alt="GitHub Actions tab for code-quality-scan-workshop showing the Pages deployment workflow triggered after enabling GitHub Pages" src="https://github.com/user-attachments/assets/e86d816a-47df-4a4c-9f9e-a4406a6eaf9a" />

### Lab Rendering and Mermaid Diagram Issues

The workshop labs render on GitHub Pages, but Mermaid diagrams embedded in the
Markdown do not display correctly. GitHub Pages' default Jekyll renderer does
not support Mermaid natively — a custom plugin, JavaScript include, or
pre-rendered SVG approach is needed. Screenshots are also missing at this
stage since `capture-screenshots.ps1` has not been executed yet:

<img alt="GitHub Pages rendering of a workshop lab showing lab content fully rendered but Mermaid diagram blocks displaying as raw code instead of diagrams — screenshot placeholders also empty" src="https://github.com/user-attachments/assets/4d9ba77f-1e44-4211-9a14-ac2d11a4a045" />

> **Known issues from first iteration:**
>
> * Mermaid diagrams render as raw code blocks — need Mermaid JS include or
>   pre-rendered SVGs
> * Screenshot placeholders are empty — run `capture-screenshots.ps1` after
>   demo apps are deployed

### Repository Metadata Gaps

Both the `code-quality-scan-demo-app` and `code-quality-scan-workshop`
repositories are missing several metadata items that the existing
Accessibility and FinOps domains have:

* **No topics/tags** — Add relevant GitHub topics (`code-quality`, `sarif`,
  `github-copilot`, `agentic-ai`, `workshop`, etc.)
* **No description** — Set the repository description in **Settings → General**
* **No website link** — Add the GitHub Pages URL to the **About** section
  (top-right of the repo page) so users can discover the workshop site

<img alt="GitHub repository About section for code-quality-scan-workshop showing empty Description, no Website URL, and no Topics — all need to be populated for discoverability" src="https://github.com/user-attachments/assets/aa361b08-b259-473b-929b-9764992f3bc2" />

### Next Steps: Manual Actions Required

The following actions must be completed manually before the Code Quality domain
reaches full parity with the existing Accessibility and FinOps domains:

1. **Enable the template flag** on `code-quality-scan-workshop`
2. **Add repository topics, description, and website URL** to both repos
3. **Fix Mermaid rendering** — add a Mermaid JS include to the Jekyll layout
   or pre-render diagrams as SVGs
4. **Run `deploy-all.yml`** — deploy all 5 demo apps to Azure so the scanner
   targets are live
5. **Run `capture-screenshots.ps1`** — capture all workshop screenshots after
   demo apps are deployed
6. **Run bootstrap scripts** (`setup-oidc.ps1`, `bootstrap-demo-apps.ps1`) if
   Azure AD federation has not been configured

The deploy-all workflow is available in the demo-app repository's **Actions**
tab. Trigger it manually to provision all 5 sample applications to Azure App
Service:

<img alt="GitHub Actions tab for code-quality-scan-demo-app showing the deploy-all workflow ready to be triggered manually — deploys all 5 demo apps to Azure App Service" src="https://github.com/user-attachments/assets/8b877fd7-abee-4542-b273-0edf800f5e8a" />

## Bootstrap and Deployment — Hands-On Fixes

Before `deploy-all.yml` can succeed, the Azure AD federation and GitHub
secrets infrastructure must be in place. This section documents the
bootstrap process and the issues encountered during the first iteration.

### Running the Bootstrap Scripts

The correct execution order is:

1. `setup-oidc.ps1` — Creates Azure AD app registrations and federated
   credentials for workload identity federation (OIDC)
2. `bootstrap-demo-apps.ps1` — Creates the 5 demo-app repositories, pushes
   content, and configures GitHub secrets and environments

Attempting to deploy before running these scripts results in authentication
failures. The bootstrap script output confirms the initial setup:

<img alt="VS Code terminal showing bootstrap-demo-apps.ps1 execution — creating demo-app repositories and configuring GitHub secrets for Azure deployment" src="https://github.com/user-attachments/assets/fd0cc5cb-6fd1-493a-ad69-bdb4ee4d502d" />

### Bootstrap Script Failures and Fixes

The first run of `bootstrap-demo-apps.ps1` encountered errors. The script
created the first two demo-app repositories successfully but failed midway
through the third:

<img alt="VS Code terminal showing bootstrap-demo-apps.ps1 error output — script failed after creating code-quality-demo-app-001 and demo-app-002, error on demo-app-003" src="https://github.com/user-attachments/assets/a3f6f69e-6a8f-4ba8-9c3c-464e315b249b" />

The GitHub organization confirms that only two of the five expected
repositories were created before the script halted:

<img alt="GitHub organization page for devopsabcs-engineering showing code-quality-demo-app-001 and demo-app-002 repositories created, but demo-app-003 through demo-app-005 missing" src="https://github.com/user-attachments/assets/4cd42f9f-19fe-48e4-bd03-1afc8cc9c345" />

The fix was applied directly in VS Code by editing the bootstrap script to
handle the error condition:

<img alt="VS Code editor open on bootstrap-demo-apps.ps1 showing the code fix being applied to resolve the repository creation failure" src="https://github.com/user-attachments/assets/43423ffd-f7f4-4db8-9575-9397619bb3cb" />

### OIDC Setup and Iterative Debugging

Copilot can assist with identifying the next step when the bootstrap process
stalls. Asking Copilot for guidance surfaces that `setup-oidc.ps1` must
run before the deployment workflows can authenticate:

<img alt="VS Code Copilot Chat recommending the next step — run setup-oidc.ps1 to configure Azure AD workload identity federation before attempting deployment" src="https://github.com/user-attachments/assets/bd0355e4-6459-4563-9e86-330cf3f141be" />

Running `setup-oidc.ps1` creates the Azure AD app registrations and
configures federated credentials for each demo-app repository:

<img alt="VS Code terminal showing setup-oidc.ps1 execution — creating Azure AD app registrations and configuring federated credentials for workload identity" src="https://github.com/user-attachments/assets/f6d12af2-100c-4727-b36c-6f2b1e58677a" />

Additional issues surface during the OIDC setup — typically around permissions,
subscription scoping, or pre-existing registrations. Each issue is resolved
iteratively:

<img alt="VS Code terminal showing setup-oidc.ps1 error output with Azure CLI permission or configuration issue requiring manual fix" src="https://github.com/user-attachments/assets/90493d14-c3e9-4366-b53b-abcd27ded98c" />

### Script Idempotency

After several iterations of fixing and re-running, both bootstrap scripts
stabilize. A critical design principle emerged: **both scripts must be
idempotent** — safe to re-run without duplicating resources or failing on
already-existing artifacts:

<img alt="VS Code terminal showing successful re-run of bootstrap-demo-apps.ps1 — all 5 demo-app repositories confirmed without errors, demonstrating idempotent execution" src="https://github.com/user-attachments/assets/26096f52-47e4-4938-8ad8-84b797a66dc1" />

The idempotency pattern uses `az ad app list --filter` and
`gh repo view --json` checks before creating resources, ensuring safe
re-execution:

<img alt="VS Code editor showing idempotent guard logic in bootstrap script — checking for existing Azure AD app registrations and GitHub repos before creating new ones" src="https://github.com/user-attachments/assets/0d2c151c-2727-420a-b1c8-41f7f15d3b4a" />

### Subscription Scope and Resource Group Chicken-or-Egg Problem

A notable finding: the OIDC app registration required subscription-level
scope because the target resource group did not yet exist. The deployment
workflow itself creates the resource group, creating a circular dependency.
For this proof of concept, subscription-level scope was used, though a
production deployment should use a more restrictive RBAC approach:

<img alt="Azure portal or VS Code showing the app registration with subscription-level Contributor role assignment — broader than ideal but necessary because the resource group does not yet exist" src="https://github.com/user-attachments/assets/7c529c65-3c71-4fa8-bf47-52df6a2e0817" />

> **Security note:** Subscription-level Contributor is acceptable for a POC
> but should be scoped to a dedicated resource group in production. Consider
> pre-creating the resource group in a separate Bicep module or using a
> two-stage deployment (resource group first, then app deployment with
> scoped RBAC).

### Deploy-All Workflow Execution

With OIDC configured and bootstrap complete, the `deploy-all.yml` workflow
can finally run. The first attempt surfaces deployment-specific issues that
need resolution:

<img alt="GitHub Actions tab showing deploy-all workflow run with initial deployment errors — Azure authentication or resource provisioning failures visible in the job logs" src="https://github.com/user-attachments/assets/b2bb4be3-0ac7-43c3-b059-c7136fbeb9fd" />

The workflow presents multiple configuration options for resolving the
deployment issue. The error details and proposed solutions are visible in the
Actions log:

<img alt="GitHub Actions workflow run log showing deployment error details with proposed resolution options — Option A, Option B approaches for fixing the Azure deployment configuration" src="https://github.com/user-attachments/assets/542d63ab-922b-4315-b981-dc99814e111d" />

### Azure App Registration and Client Secret Setup

Option A requires creating a client secret for the Azure AD app registration.
The following steps walk through the Azure portal configuration:

Navigate to **Azure AD → App registrations → Certificates & secrets** and
create a new client secret:

<img alt="Azure portal App registrations page showing the code-quality app registration selected, navigating to Certificates and secrets blade" src="https://github.com/user-attachments/assets/c2e24c1c-e319-4791-a7c8-47a4d086db78" />

Configure the secret description and expiration period:

<img alt="Azure portal Certificates and secrets blade showing the Add a client secret dialog with description field and expiration dropdown" src="https://github.com/user-attachments/assets/50f0e745-9a3f-4c40-8663-69db00a5a06b" />

<img alt="Azure portal showing client secret configuration — setting expiration period and description for the new secret" src="https://github.com/user-attachments/assets/47815fef-8d75-4a4a-bb67-2e358e8c6ec4" />

After clicking **Add**, copy the generated secret value immediately (it is
shown only once) and set it as a GitHub repository secret:

<img alt="Azure portal showing newly generated client secret value — must be copied immediately as it cannot be retrieved later" src="https://github.com/user-attachments/assets/d2241a48-16eb-411c-8985-22e4209ddb3c" />

<img alt="GitHub repository Settings — Secrets and variables page showing the AZURE_CLIENT_SECRET being configured with the value from the Azure portal" src="https://github.com/user-attachments/assets/8fbe94d6-f060-480d-a38e-66e876c7b78e" />

### Missing Deploy Workflows in Sample App Repos

A key learning from the first iteration: the individual sample app
repositories (`code-quality-demo-app-001` through `demo-app-005`) were
scaffolded without their own `deploy.yml` workflow files. The `deploy-all.yml`
in the parent repository expects each sample app to have a callable deployment
workflow:

<img alt="GitHub repository file listing for a code-quality-demo-app showing .github/workflows directory empty or missing deploy.yml — workflow file was not generated during scaffolding" src="https://github.com/user-attachments/assets/4cf14440-1e48-459b-8c3e-ff81b03d6289" />

<img alt="VS Code editor showing the deploy.yml workflow file being created for the sample app repositories — defines the Azure App Service deployment steps" src="https://github.com/user-attachments/assets/54da3d71-969b-4b89-bd9d-b0450216ac15" />

After adding the missing deploy workflows, the bootstrap script is re-run
(leveraging its idempotent design) to push the updated content to all
repositories:

<img alt="VS Code terminal showing bootstrap-demo-apps.ps1 successful re-run after adding deploy.yml workflows — all 5 repositories updated with deployment pipelines" src="https://github.com/user-attachments/assets/a248abb2-7f40-4076-8b08-479c6d30c848" />

### Deploy-All Results and Observations

With all fixes in place, the `deploy-all.yml` workflow runs successfully.
However, the current implementation deploys all 5 apps sequentially rather
than in parallel, resulting in longer execution times:

<img alt="GitHub Actions deploy-all workflow run showing all 5 demo app deployments completing sequentially — each job runs after the previous one finishes instead of in parallel" src="https://github.com/user-attachments/assets/a51ee540-933c-4ac5-946b-1cea822f61c5" />

> **Critical observations from the first iteration deploy-all:**
>
> 1. **Sequential deployment** — All 5 app deployments run sequentially.
>    These should execute in parallel using a matrix strategy or separate
>    concurrent jobs to reduce total deployment time.
> 2. **Silent failure masking** — The workflow reports overall success even
>    when individual app deployments fail. It should fail the entire run if
>    any single deployment fails.
> 3. **Missing workflow summary** — The completed workflow does not publish
>    the deployed application URLs to the GitHub Actions job summary. The
>    Accessibility and FinOps domains include summary links — Code Quality
>    should match.
> 4. **Missing per-app documentation** — Each demo-app repository should
>    include a wiki page and screenshots showing the running application,
>    matching the pattern established by the Accessibility and FinOps
>    domains.



## Continued Hands-On Fixes and Learnings

After the initial deploy-all run, further iteration is needed to resolve
remaining deployment failures and refine the infrastructure approach.

### Deployment Error Analysis

The deploy-all workflow completes, but individual app deployments surface
errors related to Azure resource provisioning. The Actions log reveals the
specific failure points:

<img alt="GitHub Actions deploy-all workflow run results showing deployment errors for individual demo apps — Azure resource provisioning failures with error details in the job log" src="https://github.com/user-attachments/assets/5478589f-7f25-4c5e-8684-09fcfc3269d8" />

Returning to VS Code, Copilot assists with diagnosing the deployment errors
and recommending fixes based on the error output:

<img alt="VS Code Copilot Chat analyzing the deploy-all workflow failure — providing diagnosis of Azure resource provisioning errors and suggesting infrastructure configuration changes" src="https://github.com/user-attachments/assets/f1390582-9380-4d6b-ae01-2d982c326f6a" />

### Resource Group Strategy — Separate Groups per App

A key architectural decision emerges: should all 5 demo apps share a single
resource group, or should each app get its own? The decision is to use
**separate resource groups** for each of the 5 demo apps. This approach
provides cleaner resource isolation, independent lifecycle management, and
easier cost tracking per application:

<img alt="VS Code Copilot Chat showing the resource group strategy decision — recommending separate resource groups for each of the 5 demo apps for isolation, lifecycle management, and cost tracking" src="https://github.com/user-attachments/assets/e598163b-0c38-4575-8640-e6969c44c2c4" />

### Deployment Stabilization

After multiple iterations of fixing Bicep templates, adjusting OIDC scopes,
resolving resource naming conflicts, and updating the deploy workflows, all 5
demo apps finally deploy successfully. The deploy-all workflow run confirms
green status across all jobs:

<img alt="GitHub Actions deploy-all workflow run showing all 5 demo app deployments completing successfully — all jobs green after multiple iterations of infrastructure and workflow fixes" src="https://github.com/user-attachments/assets/3964d136-d81f-488b-8963-a0db0c399cdd" />

> **Improvement opportunity:** Compare the diff between the initial scaffolded
> commit and the final working commit of `code-quality-scan-demo-app` to
> catalog every fix that was needed. This delta reveals exactly where the
> `DomainScaffolder` agent (and the `domain-scaffolding` skill) should be
> improved to reduce the number of manual iterations required in future
> scaffold runs.

## Auto documentation of first iteration to fix workshop with labs

This section documents the agentic process of fixing the Code Quality workshop labs to be executable by students. A Copilot CLI agent (`claude-opus-4.6`) was used to systematically identify, fix, and verify all issues — focusing on the GitHub lab track first (ADO labs deferred).

### Approach

The agent followed a structured process:
1. **Explore** — Read all lab files, manifest, scripts, and demo-app structure
2. **Identify issues** — Catalog every blocker preventing student execution
3. **Fix infrastructure** — Update `capture-screenshots.ps1` and `screenshot-manifest.json`
4. **Capture & verify** — Run the script, OCR-verify each screenshot
5. **Fix lab content** — Update markdown for correctness and add screenshots
6. **Document** — Record all findings for scaffolder improvement

### Issues Found and Fixed

#### Issue 1: Screenshot manifest used Unix shell commands (HIGH)

**Problem:** The `screenshot-manifest.json` commands used Unix-only syntax:
- `head -40`, `tail -10`, `head -30` (not available in PowerShell)
- `cat file` (alias exists but inconsistent)
- `2>/dev/null` (PowerShell uses `2>$null`)
- `cd dir && cmd` (works in PS7 but fragile)
- `/tmp/` paths (Windows uses `$env:TEMP`)

**Fix:** Replaced all commands with PowerShell equivalents:
- `head -N` → `Select-Object -First N`
- `tail -N` → `Select-Object -Last N`
- `cat` → `Get-Content`
- `cd dir && cmd` → `Set-Location dir; cmd`
- `/tmp/` → `$env:TEMP`

**Scaffolder improvement:** The `domain-scaffolding` skill should detect the target OS and generate platform-appropriate commands. Consider using PowerShell Core (cross-platform) as the default shell for all manifest commands.

#### Issue 2: Manifest commands assumed demo-app dirs in CWD (HIGH)

**Problem:** Commands like `cd cq-demo-app-004 && npx eslint src/` assumed the screenshot script runs from the demo-app repo root. But `capture-screenshots.ps1` is in the workshop repo, and `cq-demo-app-*` directories are in a separate `code-quality-scan-demo-app` repository.

**Fix:**
- Added `workingDir: "demo-app"` field to manifest entries that need the demo-app CWD
- Updated `capture-screenshots.ps1` to accept `-DemoAppDir` parameter
- Script auto-detects the demo-app repo as a sibling directory using the `scannerRepo` manifest field
- `Invoke-FreezeScreenshot` prepends `Set-Location` to the temp script when `workingDir` is set

**Scaffolder improvement:** The skill should understand the two-repo architecture (workshop + demo-app) and generate manifest commands with explicit working directory context. The `scannerRepo` field exists but was not used by the capture script.

#### Issue 3: Python tools (ruff, lizard) not found in child processes (HIGH)

**Problem:** The `capture-screenshots.ps1` script spawns child `pwsh` processes via `freeze --execute`. These child processes don't inherit the parent's modified PATH. The script attempted to resolve the Python Scripts directory using `site.getuserbase()`, but on Windows Store Python the actual Scripts dir is at `<userbase>/Python313/Scripts` — not `<userbase>/Scripts`.

**Fix:** Changed PATH detection to derive the Scripts directory from `pip show ruff` output:
```powershell
$ruffLocation = pip show ruff | Select-String "Location:" | ...
$pyVerDir = Split-Path $ruffLocation -Parent  # e.g., .../Python313
$candidate = Join-Path $pyVerDir "Scripts"     # e.g., .../Python313/Scripts
```
The preamble in `Invoke-FreezeScreenshot` now injects the PATH into child processes.

**Scaffolder improvement:** The capture script should not assume `ruff`/`lizard` are globally on PATH. Use `python -m ruff` and `python -m lizard` as fallbacks, or document the PATH requirement in Lab 00.

#### Issue 4: Missing ESLint config in cq-demo-app-004 (HIGH)

**Problem:** The TypeScript Next.js demo app was scaffolded without an `eslint.config.mjs`. ESLint v9+ requires flat config format. Running `npx eslint src/` produced:
> *"ESLint couldn't find an eslint.config.{js|mjs|cjs} file"*

The `package.json` had `eslint` and `eslint-config-next` as devDependencies, but no config file to use them.

**Fix:** Created `cq-demo-app-004/eslint.config.mjs`:
```javascript
import { FlatCompat } from "@eslint/eslintrc";
const eslintConfig = [
  ...compat.extends("next/core-web-vitals", "plugin:@typescript-eslint/recommended"),
  { rules: { "prefer-const": "warn" } },
];
```
After the fix, ESLint correctly reports 4 intentional violations (3× `no-explicit-any`, 1× `no-unused-vars`).

**Scaffolder improvement:** The `DomainScaffolder` must generate ESLint config files for all JavaScript/TypeScript demo apps. For ESLint v9+, always use flat config format (`eslint.config.mjs`). Include `@typescript-eslint/recommended` rules to surface the intentional violations.

#### Issue 5: github-auth.json is a placeholder (MEDIUM)

**Problem:** The `github-auth.json` file contains only a comment note, not actual Playwright storage state:
```json
{ "_note": "Run: npx playwright codegen --save-storage=github-auth.json github.com" }
```
This causes all `playwright-auth` screenshots to fail (Lab 06 Security tab, Lab 07 Actions pages).

**Partial fix:** Captured public-facing pages (Actions tab) without auth. The Security/code-scanning tab shows a 404/login page — requires authenticated Playwright state.

**Scaffolder improvement:** The skill should either:
1. Generate a bootstrap script that automates `playwright codegen` with interactive auth
2. Document the auth setup step prominently in Lab 00
3. Pre-capture authenticated screenshots during the scaffolding session when the developer is already authenticated

#### Issue 6: Java/Gradle not installed — Lab 04 screenshots degraded (MEDIUM)

**Problem:** Java JDK and Gradle are not installed on the development machine. Lab 04 screenshots show "gradlew not found" instead of actual build output.

**Fix:** Added graceful fallback messaging in the manifest commands:
```powershell
if (Test-Path gradlew.bat) { .\gradlew.bat build ... } 
else { Write-Host 'gradlew not found - Java/Gradle must be installed' }
```

**Scaffolder improvement:** The capture script could check prerequisites before attempting capture and skip/warn rather than produce misleading screenshots.

#### Issue 7: Lab 06 used bash syntax for SARIF upload (MEDIUM)

**Problem:** The SARIF upload command in Lab 06 Step 2 used bash-only syntax:
```bash
SARIF_CONTENT=$(gzip -c reports/complexity-001.sarif | base64 -w0)
```

**Fix:** Replaced with PowerShell equivalent using `[System.IO.Compression.GZipStream]` and `[Convert]::ToBase64String()`.

**Scaffolder improvement:** All lab commands should use PowerShell syntax since the workshop targets Windows/PowerShell as the primary shell. The skill should never generate bash-only commands in lab steps.

#### Issue 8: Labs missing working directory context (MEDIUM)

**Problem:** Labs 01–06 tell students to `cd cq-demo-app-NNN` without explaining that these directories live inside the `code-quality-scan-demo-app` repository. A student who hasn't cloned that repo would be confused.

**Fix:** Added a callout box at the start of each lab's Steps section:
> **Working Directory:** These commands run from the root of your `code-quality-scan-demo-app` clone.

**Scaffolder improvement:** The skill should include context-setting callouts in every lab that references resources from outside the workshop repo.

#### Issue 9: Lab 04 used Unix-style Gradle wrapper path (LOW)

**Problem:** `./gradlew build` is Unix syntax. On Windows, students need `.\gradlew.bat build`.

**Fix:** Added cross-platform commands showing both Windows and macOS/Linux variants.

**Scaffolder improvement:** Generate platform-aware commands with both variants shown.

#### Issue 10: No screenshots embedded in lab markdown (LOW)

**Problem:** The lab markdown files had no `![image]()` references. All 28 screenshots existed only as empty image directories with README.md placeholders.

**Fix:** Added screenshot references at relevant steps in each lab file (labs 00–07).

**Scaffolder improvement:** The skill should auto-generate `![alt text](../images/lab-NN/screenshot-name.png)` references in lab markdown files, corresponding to entries in `screenshot-manifest.json`.

### Screenshot Capture Results

| Lab | Screenshots | Status | Notes |
|-----|-------------|--------|-------|
| Lab 00 | 7 | ✅ All correct | Tool versions showing correctly |
| Lab 01 | 3 | ✅ All correct | Demo app matrix, tree, violation summary |
| Lab 02 | 3 | ✅ All correct | ESLint violations detected (after config fix) |
| Lab 03 | 3 | ✅ All correct | Ruff violations, pytest coverage (24%), SARIF output |
| Lab 04 | 2 | ⚠️ Degraded | Java not installed — shows fallback message |
| Lab 05 | 3 | ✅ All correct | dotnet build warnings, lizard scan, SARIF structure |
| Lab 06 | 3 | ⚠️ Partial | SARIF structure ✅, Security tab shows login (no auth) |
| Lab 07 | 4 | ✅ Mostly correct | Actions pages captured; scan workflow shows "no runs yet" |
| **Total** | **28** | **23 good, 5 degraded** | |

### Commits Made

1. **`code-quality-scan-demo-app`**: `a0fed4a` — Add ESLint flat config for cq-demo-app-004
2. **`code-quality-scan-workshop`**: `a95d803` — Fix GitHub lab markdown (working dir notes, screenshots, cross-platform commands)
3. **`code-quality-scan-workshop`**: `57740b3` — Capture 28 GitHub lab screenshots and fix capture infrastructure

### Scaffolder Improvement Summary

The following improvements to the `domain-scaffolding` skill would eliminate the need for these manual fixes in future scaffold runs:

| Priority | Improvement | Issues Prevented |
|----------|-------------|-----------------|
| **P0** | Generate ESLint config for JS/TS apps | #4 |
| **P0** | Use PowerShell syntax in all manifest commands | #1, #7 |
| **P0** | Set working directory context in manifest entries | #2 |
| **P1** | Auto-generate screenshot references in lab markdown | #10 |
| **P1** | Include working directory callouts in labs | #8 |
| **P1** | Handle Python Scripts PATH in capture script | #3 |
| **P1** | Generate Playwright auth bootstrap script | #5 |
| **P2** | Show cross-platform command variants | #9 |
| **P2** | Pre-check tool prerequisites before capture | #6 |