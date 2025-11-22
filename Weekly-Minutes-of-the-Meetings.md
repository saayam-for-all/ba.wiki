Purpose: 

This page serves as a central repository for our Business Analyst team's weekly meeting notes. Each entry captures key discussion points, attendees, decisions made, and assigned action items from our sessions.
The minutes also document requirements elicitation activities, gap analysis findings, stakeholder feedback, and updates to our deliverables including SRDs, PRDs, EADs, and Strategy documents. We'll track user story refinements, acceptance criteria reviews, process modeling updates, and any impediments or dependencies identified during analysis. This ensures traceability across projects and provides a single source of truth for tracking our commitments and deliverables.

Since this page is publicly accessible, please ensure that no sensitive information—such as personal contact details, Team group links, Meeting ID is not included in the documentation.

---
<details>
<summary>Meeting - Nov 22, 2025</summary>

### Time:  
•  [2PM PST/ 5PM EST]  

### Attendees:  
•  Rao K Bhethanabotla  
•  Sudhisha Palle (Lead Business Analyst)  
•  Akshil Kumar (Project Manager)  
•  Nikhil Shiva-Narain-Rajavarthanan (Project Manager)  
•  Sahil Rao Rane  
•  Shreeda  
•  Ahmed Unissa  
•  Pratik Darade  
•  Other Business Analyst team members  

---

### Overall  

PM and BA teams aligned on how to use GitHub for **Saayam for All – 1.0 MVP**, including issue naming, assignments, labels, milestones, and ETAs, all linked to the **1.0 MVP master pages table**.

---

### Discussion Points  

#### 1. GitHub Repository & Kanban Board  

•  Reviewed the `biz` repository and its Kanban board:  
   – Repo: [`saayam-for-all/biz`](https://github.com/saayam-for-all/biz)  
   – Project board view (filtered to `biz`):  
   [1.0 MVP Release – biz issues](https://github.com/orgs/saayam-for-all/projects/7/views/12?filterQuery=repo%3Asaayam-for-all%2Fbiz)  

•  Rao suggested renaming the **`biz`** repo to something clearer (e.g. **`BA`** or **`Biz-Analytics`**).  
  Final name to be confirmed by Rao.  

---

#### 2. Issue Title Format  

•  Agreed standard format for all BA/PM issues:  
  **`Module / Feature Group -> Page / Screen`**  

•  Titles must map directly to the  
  **[1.0 MVP Pages – Master Table](https://github.com/saayam-for-all/prod/wiki/1.0-MVP-Pages)** in the wiki.  

---

#### 3. Assignees  

•  For each issue under 1.0 MVP:  
  – First, check the **“Assignees / GitHub usernames” column** that has been added to the  
    [1.0 MVP Pages – Master Table](https://github.com/saayam-for-all/prod/wiki/1.0-MVP-Pages).  
  – Use the names/usernames from that column and add **exactly those people** in the **Assignees** section of the GitHub issue (as shown in the UI).  
  – In addition, assign the responsible Project Manager (either **Nikhil** or **Akshil**, based on how feature groups are split).  
  – Ensure **Lead BA (Sudhisha)** is included wherever the master table indicates.  
  – Keep the total number of assignees per issue/module within the agreed limit (up to **10 assignees**).  


---

#### 4. Labels, Milestones & Status  

•  **Labels**  
  – Every issue must have at least **one label** (e.g. `feature`, `enhancement`, module-specific labels where applicable).  
  – “Everything should be under a label.”  

•  **Milestones**  
  – Rao created milestone **`1.0 MVP`** in  
    [`saayam-for-all/biz/issues/21`](https://github.com/saayam-for-all/biz/issues/21).  
  – All MVP issues must be attached to this milestone.  

•  **Projects & Status**  
  – All relevant issues must be attached to the  
    **[1.0 MVP Release project board](https://github.com/orgs/saayam-for-all/projects/7/views/12?filterQuery=repo%3Asaayam-for-all%2Fbiz)**.  
  – Kanban flow to be followed (`To do` → `In Progress` → `Done`).  
  – No end dates / due dates until scope and estimates are finalized.  

---

#### 5. ETAs for Issues (PM Responsibility)  

•  Rao requested **ETAs ASAP** for issues (e.g. *Admin Dashboards -> Beneficiary Dashboard*).  

•  PMs will:  
  – Provide **ETA per issue** by **mid-next week**.  
  – Record ETAs as:  
    • A **comment** on the issue in  
      [`saayam-for-all/biz`](https://github.com/saayam-for-all/biz), including a short breakdown (BA, Dev, QA), and/or  
    • A custom **`ETA` field** on the  
      [project board](https://github.com/orgs/saayam-for-all/projects/7/views/12?filterQuery=repo%3Asaayam-for-all%2Fbiz) (if configured).  

---

#### 6. Alignment with 1.0 MVP Master Table  

•  The **[1.0 MVP Pages – Master Table](https://github.com/saayam-for-all/prod/wiki/1.0-MVP-Pages)** is the single source of truth for all modules/pages.  

•  New columns to be added to that table:  
  – **Biz GitHub Issue ID** (issue number from `saayam-for-all/biz`)  
  – **Issue Link** (direct hyperlink to the GitHub issue / feature group page)  

•  PMs & BA team to:  
  – Ensure each module/feature group has accurate **member names** (micro volunteering, backend, data analytics, etc.)  
  – Ensure each row links to its corresponding issue(s) in `biz`.  

---

#### 7. Handling Inactive Members  

•  Team has permission to **replace or remove** members not actively contributing.  

•  Agreed **2-step (two-stick) process**:  
  1. Try to connect with inactive members through:  
     – Their **respective group links**  
     – **WhatsApp group** messages (two attempts)  
  2. If no response after **two consecutive calls/reminders**, escalate the case to **Rao** for a decision.  

•  When replacements are required, reach out to the relevant group lead (e.g. Project Manager for Product manager team  is **Likhith**) to assign a new member.  

---

#### 8. BA Roles & Responsibilities  

•  The team revisited BA responsibilities based on the HR wiki:  
  – [HR Wiki – Roles & Responsibilities](https://github.com/saayam-for-all/hr/wiki/Roles-&-Responsibilities)  

•  Expectations from BA team:  
  – Drive clear requirements and documentation for each feature/page.  
  – Keep GitHub issues up to date with **correct titles, assignees, labels, milestones, and links** back to the MVP pages and HR docs.  

---

### Action Items  

•  Split feature groups between Akshil and Nikhil and assign themselves to corresponding issues assignees section in [`saayam-for-all/biz/issues`](https://github.com/saayam-for-all/biz/issues).  
•  Add **Lead BA (Sudhisha)** as assignee on all feature group issues assignees section.  
•  Ensure every MVP issue has at least one label, is attached to the `1.0 MVP` milestone, and is part of the  
   [1.0 MVP Release project board](https://github.com/orgs/saayam-for-all/projects/7/views/12?filterQuery=repo%3Asaayam-for-all%2Fbiz).  
•  Add **Biz GitHub Issue ID** and **Issue Link** columns to the  
   [1.0 MVP Pages – Master Table](https://github.com/saayam-for-all/prod/wiki/1.0-MVP-Pages) and populate them.  
•  Confirm exact member names (micro volunteering, backend, data analytics) and update the master table.  
•  PMs to provide ETAs for all active MVP issues by **mid-next week** and record them in GitHub.  
•  Apply the 2-stick process to inactive members and escalate unresolved cases to Rao.  
•  Rao to confirm final naming decision for the `biz` repository.  

</details>

---
---
<details>
<summary>Meeting - Nov 14, 2025 </summary>

### Date & Time:  
•  2PM PST  

### Meeting Lead:  
•  Rao Bhethanabotla  

### Date: Nov 14, 2025  

### Attendees:  
Rao Bhethanabotla,  
Sudhisha Palle (Lead Business Analyst),  
Akshil Kumar (Project Manager Representative) 
and other Business analysts 

### Overall:  

Rao started the meeting by taking updates on all current projects and emphasized the need to finalize all pending items within the agreed timelines.

### Discussion Point:   

#### Project Status & Finalization

* Rao requested each team to review their open tasks and move items towards closure.
* Teams were asked to identify any blockers and escalate them early to avoid delays in delivery.

#### Business Analyst & Product Manager Coordination

The Business Analyst (BA) has been asked to connect with the Product Manager (PM) regarding the request categories needed.

#### UX & UI Progress

* UX Designers’ work is almost complete for the current scope.
* The focus will now shift to: Working closely with the UI Engineer to ensure seamless handoff and implementation of UX designs.

#### Collaborating with the Product Manager to:

* Finalize user flows and edge cases.
* Confirm and finalize the ETA for delivery.

</details>