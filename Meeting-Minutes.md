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






