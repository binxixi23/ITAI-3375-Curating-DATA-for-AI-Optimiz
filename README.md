\# AI Data Curation and Governance Portfolio



\* \*\*Author:\*\* Cuong Dang

\* \*\*Focus:\*\* AI Data Quality Auditing, Provenance Tracking, Regulatory Governance, and Curation Economics



\---



\## About This Portfolio



This repository showcases end-to-end data curation artifacts built to ensure AI datasets are traceable, legally compliant, and fit for purpose. Rather than focusing only on model training, these projects demonstrate practical decision-making around dataset auditing, schema standardization, vendor oversight, cost modeling, and privacy risk management.



\---



\## Where to Start (Repository Guide)



Each folder below contains a standalone, documented artifact written for technical and non-technical stakeholders:



\* \*\*\[01-capstone-medical-xray-curation](./01-capstone-medical-xray-curation)\*\*  

&#x20; Contains a complete curated metadata catalog of 1,345 Viral Pneumonia chest X-ray records, a reproducible Python cleaning pipeline, a full Data Sheet, a HIPAA/NIST Governance Plan, and an empirical Validation Record. \*Start here for a complete end-to-end curation example.\*



\* \*\*\[02-vendor-due-diligence-framework](./02-vendor-due-diligence-framework)\*\*  

&#x20; Contains a practical vendor due diligence question set designed to evaluate external data annotation partners on labor ethics, inter-annotator agreement, quality control workflows, and data security before signing contracts.



\* \*\*\[03-media-archive-cost-and-risk-model](./03-media-archive-cost-and-risk-model)\*\*  

&#x20; Contains a three-year financial cost model (Excel) and executive business briefs for curating a 120,000-asset broadcast media archive (HCCTV), including a risk-tiered quality assurance plan under a 50 percent budget reduction.



\* \*\*\[04-dataset-datasheets-and-audits](./04-dataset-datasheets-and-audits)\*\*  

&#x20; Contains structured dataset documentation (Data Sheets) and manual quality audit logs identifying visual artifacts, missing demographic coverage, and source licensing gaps across public medical and tabular repositories.



\* \*\*\[05-data-governance-and-compliance](./05-data-governance-and-compliance)\*\*  

&#x20; Contains regulatory mapping (HIPAA, copyright, and NIST AI RMF), role-based decision rights, lifecycle audit checkpoints, and a 60-minute incident response protocol for handling exposed personal data.



\---



\## Course Reflection: Lessons Learned and What I Would Do Differently



\### What Was Most Difficult

The hardest part of data curation is resisting the urge to silently delete messy records just to make a dataset look clean. When auditing public medical X-ray repositories and broadcast media archives, I discovered that nearly every real-world dataset has missing patient IDs, conflicting resolution tags, or unclear third-party copyright terms. Learning how to flag, document, and manage those risks honestly—rather than hiding them—required a major shift in how I approach technical work. Balancing quality assurance depth against strict budget and time limits was also challenging, especially when modeling a 50 percent quality assurance budget cut while still protecting against privacy leaks and copyright strikes.



\### What I Learned

1\. \*\*Documentation Equals Trust:\*\* Metadata and documentation are just as important as the raw files. A dataset without a clear Data Sheet, license boundary, and validation count cannot be trusted in production AI systems.

2\. \*\*Evidence Over Assurance:\*\* Validation requires concrete numbers rather than vague assurances. Counting exact sample sizes (such as auditing 100 images by hand and finding 14 specific visual defects, or checking 500 video clips and finding a 23 percent metadata error rate) gives decision-makers real evidence to act on.

3\. \*\*Clear Usage Boundaries:\*\* Good governance means defining what a dataset must \*\*not\*\* be used for, protecting both end users and organizations from legal and safety failures.



\### What I Would Do Differently Next Time

If I were starting these curation projects again with more time, I would automate pixel-level and file-level quality checks earlier in the pipeline. For the medical X-ray curation project, I relied on metadata auditing plus a manual sample of 100 images; next time, I would run automated OpenCV scripts across all 1,345 image files to attach individual border, contrast, and text-overlay scores directly to every row in the final CSV. Additionally, in my early cost modeling work, I would separate production equipment and external contractor filming costs from data curation upkeep even more clearly from day one so financial stakeholders can track return on investment without confusion.



