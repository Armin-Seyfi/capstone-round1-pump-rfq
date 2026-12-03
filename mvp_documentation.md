# Bootcamp demo reproduction

The two demos run independently. Use the synthetic files in the [Bootcamp demo kit](work/bootcamp-demo-kit/) when sharing with an instructor.

## Nilaris

### 1. Version and instructor access

| What to run | Exact version and access |
| --- | --- |
| Instructor self-serve walkthrough | Open [NILARIS-prototype-walkthrough.html](work/bootcamp-demo-kit/NILARIS-prototype-walkthrough.html) in Chrome and select **Start walkthrough**. The file is the copy included in bootcamp snapshot `43c5bc16925ee160abebd896ad1c6a0966e82bc1`. It runs offline in about 2 minutes 20 seconds and illustrates simulated intake, sign-in and review through a draft. |
| Operator-led software demo through Excel | Use Nilaris `release/mvp1-m9-candidate` at `d192aa7da64328d3b5052758bf97bdb947b8e068`, on a prepared Mac with a disposable PostgreSQL station and Chrome. The instructor can follow the browser flow on the operator's Mac. The operator owns station setup, temporary sign-in and the fixture runtime. The code branch requires repository access. |
| Latest accepted live-model run | M9 passed on 3 December 2026 at `2fdeb0b4ca552492d4f89ba15bd1682392ae79ac`. It used real Drive input and six real OpenAI extraction responses from `gpt-5.4-2026-03-05`. The operator retains the exact private wheel and Swift companion, the receipt and the matching Excel. |

The later recorded candidate run through Excel used **simulated model responses**. The real-model result belongs to the original M9 build. The candidate is the reproducible synthetic run for Bootcamp. The historical M9 run supplies the evidence for real model processing.

### 2. Setup and commands

The standalone HTML needs only Chrome. For the connected software run, use macOS with Swift, Conda/Python 3.12, Docker with PostgreSQL, Node.js, Chrome and the pinned Playwright dependency. From the candidate checkout:

```bash
git switch release/mvp1-m9-candidate
test "$(git rev-parse HEAD)" = d192aa7da64328d3b5052758bf97bdb947b8e068
conda env create -f environment.yml   # First setup only
conda activate nilaris
python -m pip install '.[test]'
npm --prefix tests install
```

The recorded installed-wheel check used the private station launcher `ui/runner.sh`. The operator starts a fresh station with the saved launcher and its companion fixtures. It provisions the disposable database, starts a separate Chrome profile with CDP, supplies a fixture target, launches the browser test and cleans up the station. The exact test invocation used inside the prepared station was:

```bash
bash "$NILARIS_STATION_LAUNCHER" test wheel -o pythonpath= --tb=short -q \
  'tests/test_first_map_browser.py::test_first_fixed_set_map_opens_its_exact_draft_through_expert_sign_in[demo-gmb-approval]'
```

Here, `NILARIS_STATION_LAUNCHER` is the operator's path to the saved `ui/runner.sh`. The station supplies `NILARIS_RUNTIME_DIR`, `NILARIS_M3_M4_TARGET`, `NILARIS_M3_M4_EVIDENCE`, `NILARIS_M3_M4_PYTHONPATH`, `NILARIS_TEST_BROWSER_ENDPOINT`, `NILARIS_TEST_PGPORT`, `NILARIS_TEST_PLAYWRIGHT`, `NILARIS_TEST_CHROME`, and `NILARIS_ONBOARDING182_TEST_CONFIG`. The connected fixture uses a temporary database and synthetic sign-in, with zero live model calls. The browser test is automated. For a hands-on replay of the original M9, the recorded operator entry point was `bash "$M9_RUN_DIR/walkthrough.sh" --serve` after provisioning the authorized private workspace and preparing its retained data. It requires the exact private runtime pair and the live station prerequisites. The original session has been closed.

### 3. Demo test and recovery

1. Open the shareable HTML for the short walkthrough, or ask the operator to start the connected synthetic station. The software test generates synthetic GMB pump PDFs from `tests/gmb_first_map_fixture.py`.
2. In the connected flow, open the pump type from the expert dashboard and inspect the two evidence locations. Edit the field to **Verified pump flow**, select **Save & Approve**, and reopen the saved Schema.
3. Approve the product-map placement. Download `nilaris-approved-map-and-schemas.xlsx`, open the linked Schema sheet, and compare the title and approved version UUID with the reopened Schema. The installed-wheel check passed this sequence.

**Tested failure and recovery.** In the connected synthetic New Duty run (`401ea0cedeca71f07219fe6d75c6e04209381c78`), a deliberately incorrect request SHA-256 was rejected with zero transport calls and no changes to the queued Job. The fixture then used the correct framing for the same retained input and completed the flow through Excel. The negative check is in `tests/test_m3_excel_overnight.py` on that revision.

## Capstone

[Watch the Capstone RFQ demo](demo/capstone-rfq-demo.mov)

### 1. Version and instructor access

The live demo runs on the operator's self-hosted **IONOS VPS**, using Docker Compose, the operator's HTTPS domain, Gmail and the OpenAI API model `gpt-6-sol`. The local export behind the configured deployment is `CAPSTONE-WORKFLOW.json` with SHA-256 `d83fdd3b8d8fccc893bc234e44dcc91af3c7f2122e234be75b8dd1c2da302506`.

For an instructor-owned instance, import [CAPSTONE-WORKFLOW-BOOTCAMP.json](work/bootcamp-demo-kit/CAPSTONE-WORKFLOW-BOOTCAMP.json). It preserves the same workflow and replaces both live email addresses with placeholders. It is inactive and has no credential bindings. An instructor can run it on their own n8n instance with test accounts or observe the live demo while the operator controls the expert inbox and opens its case-specific review link. The operator handles deployment and credential entry.

### 2. Setup and schema

1. On the existing self-hosted n8n service, add `NODE_FUNCTION_ALLOW_BUILTIN=crypto` to the Compose environment for the n8n Code runtime. From the existing Compose project directory, apply the environment change with `docker compose up -d n8n` for the service named `n8n`. The operator verified the variable in the live container and checked `require("crypto")` in a Code node. For an external Task Runner, apply the same allowance to the JavaScript runner. [n8n Code-node module settings](https://docs.n8n.io/hosting/configuration/configuration-examples/modules-in-code-node/)
2. In n8n, use **Import from File**, then run **Initialize case table** once. Confirm **Capstone RFQ Cases** exists in that project. The export accepts the embedded synthetic [APPROVED-SCHEMA.json](work/bootcamp-demo-kit/APPROVED-SCHEMA.json), version `demo-1`, for one centrifugal cooling-water pump in **New installation**. The setup creates the case table. Intake stores an independent copy of the exact approved schema in each case snapshot.
3. Create and bind **Capstone Gmail** (Gmail OAuth2 API, Custom OAuth2 for self-hosted n8n) to the Gmail trigger and all Gmail send/reply nodes. The operator enables Gmail API in Google Cloud, registers n8n's exact OAuth Redirect URL and authorizes the dedicated demo mailbox. Create **Capstone OpenAI** (OpenAI API) and bind it to **Classify RFQ evidence**. The OpenAI project must allow `gpt-6-sol`. [Custom Google OAuth2](https://docs.n8n.io/integrations/builtin/credentials/google/oauth-single-service/#custom-oauth2)
4. In **Parse incoming table**, set the configured expert, dedicated mailbox and `productionWebhookBase`. Obtain the base from **Open review link → Production URL** by removing the final `/capstone-review`. Replace the expert in the **Gmail receives Capstone RFQ** search filter as well. Save and publish. [n8n production URLs](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.webhook/#webhook-urls)

### 3. Demo test, recovery and delivery evidence

1. Open the shareable [DEMO-RFQ-DRAFT.html](work/bootcamp-demo-kit/DEMO-RFQ-DRAFT.html). Copy the rendered two-column table into the body of a formatted Gmail message. Send or forward it from the configured expert inbox to the dedicated mailbox using a subject that starts with a fresh `CAP-DEMO-NNN` reference.
2. Open the case link delivered to the expert. The controlled fixture expectation is **46 of 48** required fields found. `Rated capacity` matches `Rated flow`; `NPSH available` and `Maximum liquid temperature` are deliberately absent. The supplier draft omits the two internal notes. Both drafts list any unresolved inputs in their respective sections.
3. Preview both drafts and select **Approve & email both drafts to me** once. Two separate email messages should arrive in the expert inbox. The expert can edit and send either proposed message from Gmail.

**Tested failure and recovery.** The API returned HTTP 403 with `model_not_found` when the configured OpenAI project was denied access to `gpt-4.1-mini`. Capstone sent an intake warning and issued no review link. After switching to `gpt-6-sol`, publishing and processing a fresh email, the operator received the review link and both approved drafts.

**Live Gmail evidence.** The operator confirmed both deliveries after approval. An independent check of the expert's Gmail found the following two messages for **CAP-DEMO-001**, each dated **3 December 2026, 19:58** as displayed in Gmail:

| Message subject | Content verified |
| --- | --- |
| `CAP-DEMO-001 \| Missing information for the cooling-water pump RFQ` | Customer clarification draft |
| `CAP-DEMO-001 \| Preliminary inquiry for cooling-water pumps` | Supplier draft with **To be provided later** |

Both live drafts also listed **Pump type** as unresolved. The delivery flow passed. The live field assessment differed from the controlled fixture by this extra item. The cause was outside this evidence check.
