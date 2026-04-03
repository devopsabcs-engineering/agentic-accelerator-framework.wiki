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



actually most likely need to run oidc + bootstrap script first

<img width="2560" height="1392" alt="image" src="https://github.com/user-attachments/assets/fd0cc5cb-6fd1-493a-ad69-bdb4ee4d502d" />

fix bootstrap issue you may see

<img width="2082" height="977" alt="image" src="https://github.com/user-attachments/assets/a3f6f69e-6a8f-4ba8-9c3c-464e315b249b" />

in this case 1st 2 demo apps got created but jammed:

<img width="2560" height="1392" alt="image" src="https://github.com/user-attachments/assets/4cd42f9f-19fe-48e4-bd03-1afc8cc9c345" />

so we are fixing it in vscode
<img width="2560" height="1392" alt="image" src="https://github.com/user-attachments/assets/43423ffd-f7f4-4db8-9575-9397619bb3cb" />

can even ask for next step

<img width="2560" height="1392" alt="image" src="https://github.com/user-attachments/assets/bd0355e4-6459-4563-9e86-330cf3f141be" />

which should be setup oidc script

<img width="2082" height="977" alt="image" src="https://github.com/user-attachments/assets/f6d12af2-100c-4727-b36c-6f2b1e58677a" />

fix as per usual any of the issues


<img width="2560" height="1392" alt="image" src="https://github.com/user-attachments/assets/90493d14-c3e9-4366-b53b-abcd27ded98c" />


eventually will have stabilized both bootsrap scripts

<img width="2082" height="977" alt="image" src="https://github.com/user-attachments/assets/26096f52-47e4-4938-8ad8-84b797a66dc1" />


it's important that these scripts are idempotent as per:

<img width="2560" height="1392" alt="image" src="https://github.com/user-attachments/assets/0d2c151c-2727-420a-b1c8-41f7f15d3b4a" />

also of note needed to do subscription spoke app registration as e.g. resource group not yet created --- chicken or egg problem  --- not sure if that was best solution from a security point of view --- perhaps ok for a poc...

<img width="2082" height="977" alt="image" src="https://github.com/user-attachments/assets/7c529c65-3c71-4fa8-bf47-52df6a2e0817" />

finally ready to deploy all and deal with those issues:

<img width="2560" height="1392" alt="image" src="https://github.com/user-attachments/assets/b2bb4be3-0ac7-43c3-b059-c7136fbeb9fd" />

<img width="2560" height="1392" alt="image" src="https://github.com/user-attachments/assets/542d63ab-922b-4315-b981-dc99814e111d" />

we will go with option A

<img width="2560" height="1392" alt="image" src="https://github.com/user-attachments/assets/c2e24c1c-e319-4791-a7c8-47a4d086db78" />

<img width="2560" height="1392" alt="image" src="https://github.com/user-attachments/assets/50f0e745-9a3f-4c40-8663-69db00a5a06b" />

<img width="2560" height="1392" alt="image" src="https://github.com/user-attachments/assets/47815fef-8d75-4a4a-bb67-2e358e8c6ec4" />

then click generate and set the secret

<img width="2560" height="1392" alt="image" src="https://github.com/user-attachments/assets/d2241a48-16eb-411c-8985-22e4209ddb3c" />

<img width="2560" height="1392" alt="image" src="https://github.com/user-attachments/assets/8fbe94d6-f060-480d-a38e-66e876c7b78e" />

another key learning from 1st iteration -- sample app repos don't have deploy.yml workflows

<img width="2560" height="1392" alt="image" src="https://github.com/user-attachments/assets/4cf14440-1e48-459b-8c3e-ff81b03d6289" />


<img width="2560" height="1392" alt="image" src="https://github.com/user-attachments/assets/54da3d71-969b-4b89-bd9d-b0450216ac15" />

this was fixed and need to rerun now idempotent bootstrap repo

<img width="2560" height="1392" alt="image" src="https://github.com/user-attachments/assets/a248abb2-7f40-4076-8b08-479c6d30c848" />

now working but for efficiency deployment of all 5 apps should be in parralel!!! unlike what we have now
<img width="2560" height="1392" alt="image" src="https://github.com/user-attachments/assets/a51ee540-933c-4ac5-946b-1cea822f61c5" />


CRITICAL observation clearly missing in domain scaffolding as well:
```text
deploy all now working but 2 important observations -- should run in parrallel all 5 app deployments -- deploy all should fail if any of them failed instead of showing green for all: actually only 1 partially succeeded as per   --- last but not least we should push to github workflow summary all the links of the actual apps and as we did for acceibility and finops domain -- have wikis and screenshots for each of the apps in their respective repos
```


