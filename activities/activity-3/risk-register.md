# 🧾 Risk Register — Workshop 2: Immediate Impact with Machine Learning

**Project:** Derm-Assist MVP  
**Team Members:** Add names here  
**Date Created:** 2026-12-01  
**Version:** v1.1  

---

## 🔍 Purpose

This register captures the key risks identified during the MVP design and prototyping process.

It is a **live document**. Update it at every planning or review session.

Focus on the top 3–5 open risks that most affect the MVP's feasibility, ethics, safety, or compliance.

---

## 📋 Risk Log

| ID | Risk Description | Category | Likelihood | Impact | Risk Score | Mitigation / Action | Owner | Status | Notes |
|----|------------------|----------|------------|--------|------------|---------------------|-------|--------|-------|
| R1 | Model bias produces systematically poorer results for certain demographic or clinical subgroups, including darker skin tones. | Data / Ethical | High (3) | High (3) | 🔴 9 | Document dataset limitations; test across demographic groups where possible; display model limitations in the UI. | Data Lead | 🔴 Open | Further validation required before clinical use. |
| R2 | Inference costs exceed the expected budget on AWS. | Budget | Medium (2) | Medium (2) | 🟠 4 | Set spending limits; monitor usage; consider local inference for the MVP. | Tech Lead | 🟠 Monitoring | Review costs after testing. |
| R3 | Automation bias causes clinicians to over-rely on AI recommendations instead of their own clinical judgement. | User / Safety | High (3) | High (3) | 🔴 9 | Display a clear warning that AI is decision support only; require human oversight; do not automate referral decisions. | UX Lead | 🔴 Open | Verify warnings during UI testing. |
| R4 | False negative: The model incorrectly classifies a concerning lesion as benign, potentially causing a serious condition to be missed. | Clinical Safety | Medium (2) | High (3) | 🔴 6 | Test false-negative cases; record incorrect predictions; highlight model limitations; ensure normal clinical referral procedures are followed. | Clinical Lead | 🔴 Open | High patient-safety impact. |
| R5 | Different cameras, lighting conditions or image resolutions could change model predictions. | Technical / Data | High (3) | Medium (2) | 🔴 6 | Test images under different conditions; provide image-quality guidance; flag images that cannot be processed reliably. | Tech Lead | 🟠 Monitoring | May affect prediction consistency. |
| R6 | AI is unavailable at the point of care, potentially disrupting the clinical workflow. | Technical / Operational | Medium (2) | High (3) | 🔴 6 | Display clear error messages; ensure clinicians can continue using normal clinical and referral procedures without AI. | Tech Lead | 🟠 Monitoring | The tool must not become a required step in clinical decisions. |
| R7 | Changes in legal, ethical or regulatory requirements could delay or prevent deployment of Derm-Assist and damage public trust. | Regulatory / Reputational | Medium (2) | High (3) | 🔴 6 | Monitor relevant regulations; document compliance risks; seek legal, regulatory and clinical advice before real-world deployment. | Compliance Lead | 🔴 Open | Consider UK GDPR, medical-device requirements and applicable AI regulations. |
| R8 | False positive: The model incorrectly classifies a benign lesion as potentially concerning, causing unnecessary referrals and increasing pressure on specialists and hospitals. | Clinical / Operational | High (3) | Medium (2) | 🔴 6 | Track false-positive rates; review incorrect predictions; ensure AI output does not automatically trigger referrals. | Clinical Lead | 🟠 Monitoring | Could increase waiting lists instead of reducing them. |

---

## 🧠 Risk Categories

| Category | Example Questions |
|----------|-------------------|
| **Data** | Are datasets representative, lawful, and of sufficient quality? |
| **Budget** | Are compute, storage, or API costs underestimated? |
| **User** | Could clinicians misunderstand or over-rely on AI recommendations? |
| **Clinical Safety** | Could incorrect predictions lead to missed conditions or unnecessary referrals? |
| **Technical** | Could image quality, model errors, or system availability affect results? |
| **Ethical / Compliance** | Does the system align with GDPR, applicable AI regulations, and fairness principles? |
| **Operational** | Could the tool disrupt existing clinical workflows? |
| **Reputational** | Could failures or regulatory changes damage trust in the product? |

---

## ⚙️ Risk Scoring

**Risk Score = Likelihood × Impact**

### Scoring Scale

| Level | Value |
|-------|-------|
| Low | 1 |
| Medium | 2 |
| High | 3 |

### Priority Levels

| Score | Priority |
|-------|----------|
| 6–9 | 🔴 High |
| 3–4 | 🟠 Medium |
| 1–2 | 🟢 Low |

---

## 🚨 Top 3 Risks

The three highest-priority risks for the MVP are:

1. **R1 — Model Bias (Score: 9)**  
   The model may produce less reliable results for certain demographic groups.

2. **R3 — Automation Bias (Score: 9)**  
   Clinicians may trust AI recommendations too much.

3. **R4 — False Negatives (Score: 6)**  
   A serious condition may be missed if the model incorrectly classifies a lesion as benign.

These risks should be prioritised because they directly affect patient safety, fairness, and trust.

---

## ⚙️ Review Routine

1. Review the **top 3 open risks** at the start of each sprint or workshop segment.
2. Update likelihood and impact when new evidence becomes available.
3. Check whether mitigation actions are effective.
4. Assign an owner to each risk.
5. Escalate high-impact patient-safety risks.
6. Record new risks discovered during testing.

### Status Indicators

- 🔴 **Open:** Risk requires action.
- 🟠 **Monitoring:** Mitigation is planned or being evaluated.
- 🟢 **Mitigated:** Mitigation has been implemented and its effectiveness checked.

---

## 💡 Key Considerations

- **Human oversight:** AI predictions must not replace clinical judgement.
- **Data fairness:** Model performance should be evaluated across different demographic groups.
- **Patient safety:** False negatives and false positives must be tracked separately.
- **Privacy:** The MVP should use open or proxy data rather than identifiable patient information.
- **Transparency:** Users must understand that Derm-Assist is a prototype, not a diagnostic tool.
- **MVP scope:** Focus on learning and feasibility rather than production deployment.

---

## ✅ Definition of Done

The risk register is complete for this workshop when:

- [x] At least two risks have been identified.
- [x] Each risk has a category, likelihood, and impact.
- [x] Each risk has a mitigation or action.
- [x] Each risk has an assigned role-based owner.
- [x] Risk scores have been calculated.
- [x] The top three risks have been identified.
- [ ] The team has reviewed and agreed on the risks.
- [ ] The register has been committed to GitHub.

---

**Remember:** The Derm-Assist MVP is a learning experiment, not a clinically validated diagnostic product.
