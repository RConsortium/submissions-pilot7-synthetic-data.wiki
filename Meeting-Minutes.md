# Pilot 7 Weekly Sync — Meeting Minutes


## Date July 10 2026

## 1. IPD Skill Updates
Joshua Chen presented several updates to the IPD simulation skill:
- Added a Paperclip literature search agent that cites evidence.
- Added an ODM XML validation schema compliant with CDIS standards.
- Organized Python code into a `TrialSim` class for better structure.
- Fixed data realism issues, including adding jitter to visit dates, fixing adverse event timing, and improving withdrawal logic.
- Integrated an agent to fetch protocols from a Hugging Face dataset provided by Yilong Zhang.

## 2. Data Quality Discussion
Several GitHub issues were addressed, such as all AEs in the treatment arm being flagged as related, which was agreed to be unrealistic. Some flagged items were intentionally kept because they can realistically occur in trials, such as a small percentage of patients having no data due to dropping out before treatment.

## 3. Hugging Face Dataset
Yilong explained that the dataset, called Trial Design Bench, contains about 1,500 trials with protocol and SAP information pulled from top journals like JAMA and the New England Journal of Medicine over the past 10 years.

## 4. Data Repository
There was discussion about creating a repository of simulated data, potentially on GitHub or Hugging Face, to share with the FDA and the broader community. GitHub was seen as sufficient for now, with Hugging Face considered for scaling up.

## 5. Full Pipeline Vision
The group discussed building a full pipeline from IPD simulation through SDTM, ADAM, and potentially TLFs. Jeff Dickinson noted he has been testing the Admiral skill more than the SDTM Oak skill.

## 6. Community Outreach
There was discussion about releasing around 10 simulated studies to the community for feedback, potentially followed by a blog post or peer-reviewed publication.

## 7. Gen AI Day Recap
Eric Nantz briefly recapped the Gen AI Day event, noting good talks on skills, PKPD, and agentic workflows, and mentioned recordings are available on YouTube.

## 8. Model Dependency Concern
Eric Scott raised concerns about over-reliance on Anthropic models, noting some pharma companies are pulling away from them. The group agreed flexibility across models is important.

## Date May 16 2026

### 1. FDA RFI on Real-Time Data Review and AI-Assisted Review

Ning Leng shared the main agenda item: a feedbacj letter submitted to the FDA regarding its real-time data review and AI-driven early development review pilot.

The key asks in the letter were to encourage FDA to:

- Consider open-source components rather than locking into a single proprietary solution
- Co-develop open-source AI skills with industry
- Co-define benchmark test cases for evaluating AI models and workflows

Terry has already reviewed the letter, and it is expected to appear on the public portal soon.

The group discussed that while true co-development with FDA may be a stretch goal, a more practical model may be to propose ideas, develop examples, and receive FDA feedback in near real time.

### 2. Phanikumar’s RAG-Based Proof of Concept

Phanikumar shared a proof of concept using a RAG system where an LLM reads the SAP, protocol, and requirements, then writes code using `admiral` R functions.

The system used:

- `ragnar`
- `ellmer`
- DuckDB as the vector database
- Five input documents, including:
  - SAP
  - Protocol
  - XML / Excel file
  - SDTM-IG
  - ADaM-IG

The proof of concept produced:

- ADSL
- ADAE
- ADR datasets


Phanikumar is also exploring the use of a local Llama model to reduce data leakage concerns. He plans to present the work more formally in next meeting.

Ning and Eric N will explore how to better surface examples of different settings (perhaps with live blog. [issue here](https://github.com/RConsortium/submissions-pilot7-synthetic-data/issues/3))

---

### 3. Evaluation Pipeline for Group Sequential Design Skill

Gen Zhu asked whether she could run the evaluation pipeline themselves for the group sequential design skill she contributed.

Eric Zhang confirmed that she can:

- Download the repository locally and run the automated evaluation pipeline
- Use scheduled evaluation through Claude or GitHub Actions

Since Gen uses GitHub Copilot rather than Claude, Eric suggested that they try running the pipeline and post any issues she encounters.

---

### 4. Cross-Tool Skill Compatibility

Keaven shared that he has been exploring whether skills can be written in a way that works across multiple AI tools, including:

- Claude Code
- GitHub Copilot
- Gemini
- Codex

He also mentioned that he has an intern starting on June 1 who may contribute to AI-related work.

---

### 5. Expanding Group Sequential Design Benchmark

Eric Zhang shared plans to expand the current group sequential design benchmark into a broader clinical trial design benchmark.

The idea is to move beyond a single design use case and create a more comprehensive benchmark framework that can evaluate AI-assisted workflows across broader clinical trial design scenarios.


## Date May 9 2026

### Erick Scott's Simulation Skill

Erick presented a quad skill that generates individual patient data using causal DAGs. The workflow starts from an NCT ID, pulls data from ClinicalTrials.gov, generates CRF forms, and runs simulations with calibration.

He is looking for access to real individual-level patient data to validate whether the simulated data’s causal structure aligns with actual trial data.

### Jeff Dickinson's Admiral Skill

Jeff created a new Admiral skill focused on ADSL, the basic demographic dataset, as a first step. The skill has already been merged into the repository and is ready for testing and benchmarking.

The plan is to test it against Pharmaverse SDTM data and collect community test cases.

### Nan Xiao's Benchmark Intake Form

Nan developed a structured web-based intake form to standardize how benchmark test cases are submitted. This replaces the previous free-text GitHub issue approach with a form that generates structured JSON data, making it easier to parse and evaluate cases at scale.

The goal is to collect 100+ benchmark cases to enable meaningful evaluation.

### Current Skills Status

The pharma skills repository currently includes three skills:

1. **Group sequential trial design**
   - Most mature skill
   - Currently has 20–30 test cases

2. **Trial simulation skill**
   - Focuses on trial duration, power, and type I error

3. **Admiral skill**
   - Newest skill

### Eli Lilly's Claude Code Approval

Eric Nantz shared that Lilly has approved Claude Code usage, including for clinical trial data, through an enterprise subscription with an authentication shim.

They use a sandboxed approach where Claude Code runs outside the data directories but can still read data in.

### Discussion Points

- Multi-agent workflows using different AI providers for different tasks
- Challenges with AI code generation reliability and the need for governance
- Testing strategies and validation concerns for AI-generated code
- The distinction between convenience and compliance in AI tools

## Date Apr 24 2026
### 1. CDISC/USDM Work (Darren Moreland)
* **Licensing:** Changed USDM repositories to **MIT licenses**.
* **Data Sharing:** Shared synthetic oncology trial datasets for testing.
* **360i Initiative:** Working on automating the workflow from **USDM through to SDTM**.


### 2. CRF Data Generation (Eric Scott)
* **Modernization:** Converting CDISC Pilot 1 annotated CRF forms into a **machine-readable format**.
* **Model Testing:** Testing with three different AI models (varying quality).
* **Validation:** Goal is to simulate individual patient-level CRF data and validate it against original pilot data estimates.
* **Causal Mappings:** Developing **causal DAG (Directed Acyclic Graph) mappings** for dependencies between CRF forms.
* **External Data:** Discussing access to transcelerate, Vivli, and Project Datasphere for additional testing.

### 3. Major Announcement: Open Source Skill & Evaluation Pipeline (Yilong Zhang & Eric Zhang)
* **New Skill:** Successfully open-sourced the first skill: **Group Sequential Design for survival endpoints**.
* **Infrastructure:** Set up an automated **CI/CD evaluation pipeline** on GitHub.
* **Benchmarking:**
    * Collected **12 benchmark test cases** from community contributions.
    * Evaluation compares performance with and without the skill across different AI models (Claude, Gemini, etc.).
* **Tooling:**
    * Using **Claude Code Routine** for remote job execution.
    * Exploring **GitHub Copilot API** for broader model access.

### 4. Community Contributions (How to Help)
The community can contribute in two ways:
1.  **Submit Benchmark Test Cases:** Submit via GitHub issues (no AI knowledge required).
2.  **Evaluate/Improve Skills:** Run tests or provide suggestions for improvement.

### 5. Call to Action
The team is requesting more **community contributions of benchmark test cases**, specifically challenging scenarios where the skill might fail. They want statisticians and data scientists to help ensure the tools are robust and reliable for industry use.

https://www.linkedin.com/pulse/call-contributors-open-source-ai-skills-pharma-statisticians-bbsw1-c14qc/?trackingId=JbSOdmXJoLzjK29giT9ilg%3D%3D

## Date Apr 17 2026

### Data Generation Update (Erick Scott)
- Erick is working on generating CRF data using the `define.xml` from the Pilot 1 study and the schedule of activities.
- He is creating an Excel workbook with visits and CRF forms for agent use.
- The plan is to generate causal DAGs to simulate dependencies within and across forms.
- He will perform parameter estimation and validate the generated data against SDTM data.
- Once validated, the process will be extracted into a reusable skill.

### CDISC Collaboration
- Darren Moreland from CDISC reached out about moving the USDM model from the GPO V3 license to the MIT license.
- A pull request has been submitted for the license change.
- CDISC also has an oncology dataset simulation script available to share.

### Skill Development and Testing (Eric Zhang)
- Eric is currently collecting testing cases and automating the evaluation process.
- He is working on converting GitHub issues into evaluation JSON files.
- The community is encouraged to contribute advanced testing cases through the GitHub issue template.
- Testing cases should include:
  - prompt
  - expected output
  - assertions
- The goal is to replicate existing designs and suggest improvements.
- There is a need for experienced statisticians to provide relevant assertions.

### Feature Requests and Future Considerations
- A suggestion was made to integrate the ClinicalTrials.gov API to pull design parameters.
- Bayesian methods were discussed, but the group decided to keep them separate from the current group sequential design skill.
- The team also noted the need to consider clustering approaches for learning from past protocols.


### Infrastructure Updates (Eli Miller)
- Eli is working on migrating to non-profit organization infrastructure.
- The team is considering an AWS Bedrock setup for a shared Claude account.
- Guidance is expected to be ready by the next meeting.

## Action Items
- Team to submit abstracts for Rpharma.

## Date: Apr 10 2026

### 1. CDISC collaboration on synthetic data generation
Darren from CDISC joined the joint effort on synthetic data generation.

### 2. Update from Eric Scott: causal DAG approach for data generation
Erick Scott shared progress on using causal DAGs to generate data. The group discussed three key questions:

- **Should we start with raw data or SDTM?**  
  The group felt there are benefits to starting with raw data. In the next meeting, Darren will share CDISC-related efforts and perspectives on raw data versus SDTM.

- **Should simulation be based on patient-level data or summary statistics?**  
  For pharma use cases, the group noted clear value in being able to simulate from summary statistics, in addition to patient-level data.

- **How should the target package be integrated?**  
  This topic will be discussed further in a future meeting.

### 3. Update from Eric Zhang: first open-sourced skill
Eric Zhang shared the first open-sourced [skill](https://github.com/RConsortium/pharma_skills/tree/main/group_sequential_design) on **group sequential design**. The team is currently collecting use cases, and everyone is encouraged to help spread the word. In particular, there is more interest in **complex design ideas and real use cases**, rather than simply replicating a number.

An automated pipeline will be set up to evaluate performance **with and without the skill**. The team will also consider the distinction between a **plug-in approach versus a skill-based approach**.


## Date: Mar 20 2026

### Cont. discussion of pilot 7s focus - AI Skills Development

The team agreed to focus on developing open-source AI skills for biostatistics, specifically:

Primary Use Case Selected: Group Sequential Design

Focus on handling complex group sequential designs with different alpha spending functions and graphical alpha recycling. 


Eric Zhang presented his existing work on group sequential design skills:

Has developed skills using Claude AI that not only implement designs but understand theoretical knowledge behind them. 
The AI was trained on key papers, technical manuals, and existing Statistical Analysis Plans (SAPs).
Skills can design trials, validate other designs, generate tutorials, and answer regulatory questions.  
The approach involves injecting domain knowledge through post-training to improve AI reasoning. 
Successfully replicates complex designs from existing SAPs. 

Evaluation Strategy Discussion: 

The team discussed multiple approaches for evaluating AI-generated outputs:

Short-term goals:

Use existing SAPs as benchmark to test if AI can replicate sample size calculations, boundaries, and alpha split strategies.
Create question-answer pairs mimicking FDA questions.

Long-term vision:

Develop skills that FDA reviewers could potentially use to assist their review process. (similar to shiny pilots - as complementary tool). 
Create comprehensive coverage of biostatistics tasks with objective quality measures.
Establish skills as modules of domain-specific knowledge that can be built upon.

Next steps:
- Eric Zhang to open source the skill he is working on
- may consider reach out to keaven

### Data Simulation Progress (pilot 7a): Erick Scott presented his work on using the G-formula to simulate individual-level patient data. He demonstrated:

Creating causal DAGs from Pilot 1 data. 
Generating synthetic SDTM datasets with proper temporal ordering. 
Challenges with correlation accuracy due to the original Pilot 1 data being de-identified/scrambled rather than truly real. 

Next Steps: The group discussed injecting model coefficients without access to real raw data, and the importance of injecting desired treatment effects into simulations.

## Date: Mar 13 2026  


AI Skills Development Across Organizations: Multiple participants shared their internal AI/skills initiatives

Open Sourcing AI Skills Initiative:   
* Main proposal: Collaboratively develop and open source basic AI skills to avoid reinventing solutions within each company    
* Suggested approach: Identify common problems, define inputs/outputs, create evaluation criteria, and develop example question-answer pairs    
* Need to establish good practices for writing and evolving skills, similar to CI/CD pipelines    
* Starting point: simulation using commonly used R packages    

Model and Tool Considerations    
* Discussion about using proprietary vs open source models (Claude vs Llama, etc.)    
* Most organizations currently standardizing on frontier models like Claude    
* Interest in benchmarking different models and decoupling skills from specific foundation models    


Next Steps and Resources    
* Proposal to continue Pilot 7 with added focus on skills development (potentially "Pilot 7S")    
* Discussion about funding needs for API tokens - will reach out to consortium board and Posit for support    
* Interest in creating evaluation frameworks for skills (similar to unit tests)    
* Phil offered to explore Posit AI resources and connect with relevant teams


## **Date:** Feb 27 2026

  Presentations

  1. [TrialSimulator](https://zhangh12.github.io/TrialSimulator/) Overview — Han Zhang [slides](https://rpubs.com/zhangh12/1406088)

  Han Zhang presented link, highlighting its unique features:
  - Handling of special cases involving complex endpoints
  - Support for adaptive design (e.g., simulations covering dropping arms)

  2. Causal Model + TrialMind for SDTM Simulation — Erick Scott

  Erick Scott presented the current progress on using a causal model and TrialMind to simulate SDTM data.

  Discussion: Expanding Pilot 7

  The team discussed expanding the scope of Pilot 7. In addition to providing a number of high-quality SDTM datasets,
  the proposal is to also open-source some "skills" for simulations.


**Proposed restructuring — separate Pilot 7 into 7a and 7b:**

**- Pilot 7a: High-quality, comprehensive SDTM datasets for future developers to test and demonstrate tools.**  
**- Pilot 7b: An open-source repository of skills allowing users to run specialized simulations perform pharma day-to-day tasks themselves.**  
    **- Note: The skills in 7b are not intended to cover a comprehensive set of data as 7a aims to.**  
    **- Starting point will be designing simulations enabled by rpact, gsDesign, TrialSimulator, and beyond.**

  Next Steps

  1. Erick Scott will ask the broader team to review the simulated SDTM data once it is in better shape.
  2. Formalize the Pilot 7 "skills open source" plan, specifically the 7a/7b split described above.

# **Date:** Jan 30 2026 

## Project Setup

We have established a workflow and folder structure for our collaboration:

- **Reference materials**: The complete CSR (including protocol and SAP) is available in the `reference/` folder
- **TLF outputs**: All target TLFs are stored under `reference/cdiscpilot1_TLFs/` (one PDF per output)

## Next Steps

### 1. Simulator Code Replacement
**Owner**: Jimeng & Brandon
- Replace placeholder scripts under the `simulator/` directory

### 2. TLF Accuracy Tier Definition
**Owner**: Eric, Yilong & Ning
- Review target TLFs and define accuracy tiers (currently using TLF 14-1 through 14-5 as examples)
- Define additional data validation rules as needed

### 3. ADaM/TLF Derivation
**Owner**: Pilot 6 team
- Replace ADaM and TLF derivation codes under `mapper/` once ready

### 4. Simulation Tool Inventory
**Owner**: Eric & Ning
- Collect information on existing simulation tools beyond 'Target'
- Consider creating a Google Form to gather this information
- Coordinate distribution during Ben's blog post release

# **Date:** Jan 23 2026 
**Purpose:** Align on scope, starting point, evaluation approach, and near-term action items for high-fidelity clinical trial data simulation.


1) Key Decisions

- **Start small, aim for high quality:** We will begin by simulating **one high-quality dataset** using **CDISC Pilot 1** as the primary reference.
- **SDTM first:** The initial simulation target is **SDTM**. Downstream ADaM/TLF generation will be handled as part of evaluation and iteration.
- **Scale later to harder settings:** Once the simulation approach and evaluation loop are mature, we will expand to more challenging use cases where reference materials are limited (e.g., **COVID** scenarios).


2) Evaluation Approach

- Define a focused set of outputs to “match well” against the Pilot 1 reference package:
  - Review the **Pilot 1 CSR** and select a **Top 20 TLF** list as primary evaluation targets.
- **Comparison strategy:**
  - Generate ADaM/TLF from simulated SDTM and compare resulting TLFs against those in the CSR.
  - We may leverage **Pilot 6 code** (where applicable) to derive ADaM/TLF from the simulated data, then evaluate alignment between:
    - **TLFs from simulated data** vs. **CSR TLFs** (reference)


3) Action Items

- **Ning**
  - Collect all **CDISC Pilot 1** related materials (CSR, define, and any supporting docs).
  - Share a preliminary **workflow + folder structure** for the project repository.
- **Eric, Ning, Yilong**
  - Review the **CDISC Pilot 1 CSR** and define the **Top 20 TLFs** to target for high match score.
- **Yilong & Ning**
  - Connect **Terry** to explore **legal consultation** (e.g., usage boundaries, licensing, distribution considerations).



 4) Next Steps / Follow-ups

- Confirm the “Top 20 TLF” list and agree on what “high match score” means (metrics and acceptable thresholds).
- Stand up the initial repo structure and workflow draft to enable rapid iteration and shared contributions.


----

# Date: Jan 18 2026

Meeting Notes — Synthetic / Benchmark Clinical Trial Data

Key Agreements
- The team strongly agrees that generating **benchmark datasets that resemble real clinical trial data** has tremendous value for method development, validation, and cross-industry learning.
- There are many existing tools that simulate **specific aspects** of clinical trial data, for example:
  - Endpoint statistical characteristics  
  - Biomarker–subpopulation relationships  
  - Enrollment and follow-up timelines  
- With recent **AI advancements**, there is a unique opportunity to **bring these different aspects together** into a more integrated simulation framework.

Vision & Scope
- The goal is to **simulate end-to-end clinical trial data**, including:
  - eCRF-like raw data  
  - SDTM  
  - ADaM  
- This provides an alternative to the traditional approach where statisticians primarily simulate **ADaM-level data only**.
- The scope is intentionally **ambitious** and recognized as large.

Phased Approach
- We will **not attempt to boil the ocean**.
- The plan is to:
  - Start with **disease areas where Submission WG members have rich domain experience**
  - Initially focus on **a subset of key variables**, especially those related to **primary endpoints**
  - Expand iteratively over time

Next Steps
- **Initial disease areas**:
  - Cardiovascular & metabolic diseases  
  - Alzheimer’s disease  
  - Oncology  

- **Action items**:
  - **Eric, Ning, and Yilong** to identify representative **CSRs, protocols, and SAPs**  
    - Volunteers welcome  
    - Additional disease area suggestions encouraged
  - Start collecting **existing data-simulation packages**  
    - Help needed from all members
  - **Jimeng’s team** to provide an overview of their current data-simulation efforts described in their proposed paper






