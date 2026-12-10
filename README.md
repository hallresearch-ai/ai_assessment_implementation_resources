# HallResearch.ai Library of AI Assessment and Implementation Resources

(c) HallResearch.ai [CC-BY 4.0](LICENSE), some rights reserved.

This repository is one of the two main branches of the [HallResearch.ai Library](https://github.com/hallresearch-ai), a curated public collection of resources for understanding, governing, assessing, and implementing artificial intelligence systems.

Use this branch for materials related to responsible machine learning assessment, implementation practice, evaluation, auditing, testing, tooling, documentation, and education.

For resources focused on AI governance, public policy, legal materials, institutional guidance, incidents, accountability, and critique, visit the companion branch: [AI Governance and Policy Resources](https://github.com/hallresearch-ai/ai_governance_policy_resources).

For the full Library index, visit the [HallResearch.ai Library](https://github.com/hallresearch-ai).

Maintained by Patrick Hall and Daniel Atherton. Maintenance and curation are sponsored by [HallResearch.ai](https://hallresearch.ai/).

This repository grew out of the original [*Awesome Machine Learning Interpretability*](https://github.com/jphall663/awesome-machine-learning-interpretability) project and is maintained as part of the broader HallResearch.ai Library structure.

## Contents

- [Assessment and Implementation Guidance](#assessment-and-implementation-guidance)
  - [Community Frameworks and Guidance](#community-frameworks-and-guidance)
    - [Frameworks, Principles, and Organizational Risk Management](#frameworks-principles-and-organizational-risk-management)
    - [Impact Assessment, Auditing, and Assurance](#impact-assessment-auditing-and-assurance)
      - [Published AI Audits and Evaluations](#published-ai-audits-and-evaluations)
    - [Data Governance, Documentation, and Transparency](#data-governance-documentation-and-transparency)
    - [Safety, Security, and Incident Response](#safety-security-and-incident-response)
    - [Sector-Specific Implementation Guidance](#sector-specific-implementation-guidance)
    - [Research, Surveys, and Reference Collections](#research-surveys-and-reference-collections)
    - [Infographics and Cheat Sheets](#infographics-and-cheat-sheets)
    - [AI Red-Teaming Resources](#ai-red-teaming-resources)
      - [Papers](#papers)
      - [Tools and Guidance](#tools-and-guidance)
    - [Generative AI Explainability](#generative-ai-explainability)
  - [Challenges and Competitions](#challenges-and-competitions)
- [Education Resources](#education-resources)
  - [Courses and Curricula](#courses-and-curricula)
    - [AI Safety and LLM Safety Courses](#ai-safety-and-llm-safety-courses)
    - [Responsible AI, Ethics, and Public Policy Courses](#responsible-ai-ethics-and-public-policy-courses)
    - [Embedded Ethics Teaching Materials](#embedded-ethics-teaching-materials)
    - [AI Literacy and K-12 Curricula](#ai-literacy-and-k-12-curricula)
    - [Syllabus Collections](#syllabus-collections)
  - [Comprehensive Software Examples and Tutorials](#comprehensive-software-examples-and-tutorials)
  - [Free-ish Books](#free-ish-books)
  - [Glossaries and Dictionaries](#glossaries-and-dictionaries)
  - [Open-ish Classes](#open-ish-classes)
    - [Course Syllabi](#course-syllabi)
  - [Podcasts and Channels](#podcasts-and-channels)
- [Technical Resources](#technical-resources)
  - [Benchmarks and Evaluation Frameworks](#benchmarks-and-evaluation-frameworks)
  - [Common or Useful Datasets](#common-or-useful-datasets)
  - [Domain-specific Software](#domain-specific-software)
  - [ML Lifecycle Management, Monitoring, and Observability](#ml-lifecycle-management-monitoring-and-observability)
  - [Personal Data Protection Tools](#personal-data-protection-tools)
  - [Secure and Privacy-Preserving Computation Infrastructure](#secure-and-privacy-preserving-computation-infrastructure)
  - [Open Source/Access Responsible AI Software Packages](#open-sourceaccess-responsible-ai-software-packages)
    - [Browser](#browser)
    - [C/C++](#cc)
    - [JavaScript and Typescript](#javascript-and-typescript)
    - [Python](#python)
    - [R](#r)
- [Archived](#archived)
  - [Official Policy, Frameworks, and Guidance](#official-policy-frameworks-and-guidance)

## Assessment and Implementation Guidance

### Community Frameworks and Guidance

This section is for responsible ML guidance put forward by organizations or individuals, not for official government guidance.

#### Frameworks, Principles, and Organizational Risk Management

* [8 Principles of Responsible ML](https://ethical.institute/principles.html)
* [A Brief Overview of AI Governance for Responsible Machine Learning Systems](https://arxiv.org/pdf/2211.13130.pdf)
* [A Flexible Maturity Model for AI Governance Based on the NIST AI Risk Management Framework](https://ieeeusa.org/product/a-flexible-maturity-model-for-ai-governance/)
* [A Taxonomy of Trustworthiness for Artificial Intelligence](https://cltc.berkeley.edu/wp-content/uploads/2023/12/Taxonomy_of_AI_Trustworthiness_tables.pdf) | January 2023
* [Acceptable Use Policies for Foundation Models](https://github.com/kklyman/aupsforfms) | ![](https://img.shields.io/github/stars/kklyman/aupsforfms?style=social)
* [Advanced AI Scaling Framework](https://ai.meta.com/static-resource/Meta_Advanced-AI-Scaling-Framework-v2/) | Meta, April 2026
* [Advancing Responsible AI Innovation: A Playbook](https://reports.weforum.org/docs/WEF_Advancing_Responsible_AI_Innovation_A_Playbook_2025.pdf) | World Economic Forum, September 2025
* [AI Act Governance: Best Practices for Implementing the EU AI Act](https://www.appliedai.de/uploads/files/Best-Practices-for-Implementing-the-EU-AI-Act_2025-07-02-092027_vwvf.pdf) | Initiative for Applied Artificial Intelligence, June 2025
* [AI Act Handbook](https://www.whitecase.com/sites/default/files/2025-06/wc-eu-ai-act-handbook-finalprint.pdf) | White & Case, June 2025
* [AI Agent Governance: A Field Guide](https://static1.squarespace.com/static/64edf8e7f2b10d716b5ba0e1/t/6801438c58c2692374995db0/1744913293841/Agent+Governance_+A+Field+Guide.pdf) | (IAPS), April 2025
* [AI Ethics & Governance 2025: A Framework for Malaysia's Tech Industry](https://www.pikom.org.my/2025/PIKOM_AI_ethic_and_governance_2025.pdf) | PIKOM, May 2025
* [AI Ethics and Governance in Practice](https://www.turing.ac.uk/research/research-projects/ai-ethics-and-governance-practice) | The Alan Turing Institute
* [AI Governance: A Framework for Responsible and Compliant Artificial Intelligence](https://www.aigl.blog/content/files/2025/09/AI-GOVERNANCE-A-Framework-for-Responsible-and-Compliant-Artificial-Intelligence.pdf) | Sołtysiński Kawecki & Szlęzak, September 2025
* [AI Inventories: Practical Challenges for Organizational Risk Management](https://tinyurl.com/mrxrdc3y) | Responsible AI Institute and Chevron
* [AI Model Risk Management Framework](https://cloudsecurityalliance.org/artifacts/ai-model-risk-management-framework) | Cloud Security Alliance and AI Technology and Risk Working Group, July 23, 2024
* [AI Risk Atlas: Taxonomy and Tooling for Navigating AI Risks and Resources](https://arxiv.org/pdf/2503.05780)
* [AI Safety Frameworks and Risk Governance](https://www.longtermresilience.org/wp-content/uploads/2025/02/AI-Safety-Frameworks-Risk-Governance-1.pdf) | Long Term Resilience, February 2025
* [Artificial Intelligence Controls Matrix Bundle](https://cloudsecurityalliance.org/artifacts/ai-controls-matrix#)
* [Capability Maturity Model Integration Resources](https://cmmiinstitute.com/) | ISACA
* [Center for Democracy and Technology, Applying Sociotechnical Approaches to AI Governance in Practice](https://cdt.org/insights/applying-sociotechnical-approaches-to-ai-governance-in-practice/)
* [Center for Security and Emerging Technology, Adding Structure to AI Harm: An Introduction to CSET's AI Harm Framework](https://cset.georgetown.edu/publication/adding-structure-to-ai-harm/)
* [Center for Security and Emerging Technology, Translating AI Risk Management Into Practice](https://cset.georgetown.edu/article/translating-ai-risk-management-into-practice/)
* [Children & AI Design Code: A Protocol for the development and use of AI systems that impact children](https://5rightsfoundation.com/wp-content/uploads/2025/03/5rights_AI_CODE_DIGITAL.pdf)
* [Cloud Security Alliance, AI Model Risk Management Framework](https://cloudsecurityalliance.org/artifacts/ai-model-risk-management-framework) | AI Technology and Risk Working Group, July 23, 2024
* [Cloud Security Alliance, Artificial Intelligence Controls Matrix Bundle](https://cloudsecurityalliance.org/artifacts/ai-controls-matrix#)
* [Decision Points in AI Governance: Three Case Studies Explore Efforts to Operationalize AI Principles](https://cltc.berkeley.edu/wp-content/uploads/2020/05/Decision_Points_AI_Governance.pdf) | University of California, Berkeley, Center for Long-Term Cybersecurity
* [Demos, AI – Trustworthy By Design: How to build trust in AI systems, the institutions that create them and the communities that use them](https://demos.co.uk/research/ai-trustworthy-by-design-how-to-build-trust-in-ai-systems-the-institutions-that-create-them-and-the-communities-that-use-them/)
* [FATML Principles and Best Practices](https://www.fatml.org/resources/principles-and-best-practices)
* [From Principles to Practice: An interdisciplinary framework to operationalise AI ethics](https://www.ai-ethics-impact.org/resource/blob/1961130/c6db9894ee73aefa489d6249f5ee2b9f/aieig---report---download-hb-data.pdf)
* [Frontier Safety Framework](https://storage.googleapis.com/deepmind-media/DeepMind.com/Blog/strengthening-our-frontier-safety-framework/frontier-safety-framework_3.pdf) | Google DeepMind, September 2025
* [Generative AI Prohibited Use Policy](https://policies.google.com/terms/generative-ai/use-policy) | Google
* [Guidance for Safe Foundation Model Deployment: A Framework for Collective Action](https://partnershiponai.org/modeldeployment/)
* [Guide for Australian Business: Understanding 42001](https://cdn.prod.website-files.com/6420f704f2602a2ee7f79d26/662aefb77b3077382ff25eef_understanding%2042001%20ai%20management%20system%20standard%20whitepaper.pdf) | Standards Australia and National Artificial Intelligence Centre
* [International Organization for Standardization, ISO/IEC 42001:2023, Information technology — Artificial intelligence — Management system](https://www.iso.org/standard/81230.html)
* [Intolerable Risk Threshold Recommendations for Artificial Intelligence: Key Principles, Considerations, and Case Studies to Inform Frontier AI Safety Frameworks for Industry and Government](https://cltc.berkeley.edu/wp-content/uploads/2025/02/Intolerable-Risk-Threshold-Recommendations-for-Artificial-Intelligence.pdf) | University of California, Berkeley, Center for Long-Term Cybersecurity, February 2025
* [ISO policy brief: Harnessing international standards for responsible AI development and governance](https://www.iso.org/files/live/sites/isoorg/files/publications/en/PUB100498.pdf) | ISO, 2025
* [Llama 2 Responsible Use Guide](https://ai.meta.com/llama/responsible-use-guide/)
* [Mapping AI Risk Mitigations: Evidence Scan and Draft Mitigation Taxonomy](https://cdn.prod.website-files.com/669550d38372f33552d2516e/6887e58496902e3bcad04a5a_Mapping%20AI%20Risk%20Mitigations.pdf) | MIT AI Risk Index, FutureTech, and MIT, July 2025
* [MIT AI Risk-Management Standards Profile for General-Purpose AI and Foundation Models](https://cltc.berkeley.edu/wp-content/uploads/2025/01/Berkeley-AI-Risk-Management-Standards-Profile-for-General-Purpose-AI-and-Foundation-Models-v1-1.pdf) | University of California, Berkeley, Center for Long-Term Cybersecurity, January 2025
* [Navigating AI Compliance Part 2 Risk Mitigation Strategies for Safeguarding Against Future Failures](https://securityandtechnology.org/wp-content/uploads/2025/03/Navigating-AI-Compliance-Part-2-Risk-Mitigation-Strategies-for-Safeguarding-Against-Future-Failures.pdf) | Institute for Security and Technology (IST), March 2025
* [People + AI Guidebook](https://pair.withgoogle.com/guidebook/) | PAIR Guidebook
* [Preparedness Framework v2](https://cdn.openai.com/pdf/18a02b5d-6b67-4cec-ab64-68cdfbddebcd/preparedness-framework-v2.pdf) | OpenAI, April 2025
* [PwC's Responsible AI](https://www.pwc.com/gx/en/issues/data-and-analytics/artificial-intelligence/what-is-responsible-ai.html)
* [Responsible AI at Stanford: Enabling innovation through AI best practices](https://uit.stanford.edu/security/responsibleai)
* [Responsible Enterprise AI in the Agentic Era](https://www.infosys.com/iki/documents/responsible-enterprise-ai-agentic-era.pdf) | Infosys
* [Responsible Practices for Synthetic Media: A Framework for Collective Action](https://syntheticmedia.partnershiponai.org/)
* [Responsible Scaling Policy Version 3.0](https://www-cdn.anthropic.com/files/4zrzovbb/website/bf04581e4f329735fd90634f6a1962c13c0bd351.pdf) | Anthropic, February 2026
* [Risk Taxonomy and Thresholds for Frontier AI Frameworks](https://www.frontiermodelforum.org/uploads/2025/06/FMF-Technical-Report-on-Frontier-Risk-Taxonomy-and-Thresholds.pdf) | Frontier Model Forum, June 18, 2025
* [Risk Tiers: Towards a Gold Standard for Advanced AI](https://aigi.ox.ac.uk/wp-content/uploads/2025/06/AIGI-gold-standard-risk-tiers-convening.pdf) | AI Governance Initiative, Oxford Martin School, and the University of Oxford, June 2025
* [Trustible, Enhancing the Effectiveness of AI Governance Committees](https://www.trustible.ai/post/enhancing-the-effectiveness-of-ai-governance-committees)
* [University of California, Berkeley, Center for Long-Term Cybersecurity, AI Risk-Management Standards Profile for General-Purpose AI and Foundation Models](https://cltc.berkeley.edu/wp-content/uploads/2025/01/Berkeley-AI-Risk-Management-Standards-Profile-for-General-Purpose-AI-and-Foundation-Models-v1-1.pdf) | Version 1.1, January 2025
* [University of California, Berkeley, Center for Long-Term Cybersecurity, Decision Points in AI Governance: Three Case Studies Explore Efforts to Operationalize AI Principles](https://cltc.berkeley.edu/wp-content/uploads/2020/05/Decision_Points_AI_Governance.pdf)
* [University of California, Berkeley, Center for Long-Term Cybersecurity, Intolerable Risk Threshold Recommendations for Artificial Intelligence: Key Principles, Considerations, and Case Studies to Inform Frontier AI Safety Frameworks for Industry and Government](https://cltc.berkeley.edu/wp-content/uploads/2025/02/Intolerable-Risk-Threshold-Recommendations-for-Artificial-Intelligence.pdf) | February 2025
* [What Are High-Risk AI Systems Within the Meaning of the EU’s AI Act, and What Requirements Apply to Them?](https://www.wilmerhale.com/en/insights/blogs/wilmerhale-privacy-and-cybersecurity-law/20240717-what-are-highrisk-ai-systems-within-the-meaning-of-the-eus-ai-act-and-what-requirements-apply-to-them) | WilmerHale

#### Impact Assessment, Auditing, and Assurance

* [A checklist for auditing AI systems](https://ictinstitute.nl/a-checklist-for-auditing-ai-systems/) | ICT Institute
* [AI Act Governance on the Ground: Canada’s Algorithmic Impact Assessment Process and Algorithm has evolved](https://www.worldprivacyforum.org/2024/08/ai-governance-on-the-ground-series-canada/)
* [AI Act – Provider Only: Certification Scheme v1.5](https://forhumanity.center/site/wp-content/uploads/2025/03/Excerpt-EU-Artificial-Intelligence-Act-Provider-only-v1.5.pdf) | ForHumanity, March 2025
* [AI Assurance: A Repeatable Process for Assuring AI-enabled Systems](https://www.mitre.org/sites/default/files/2024-06/PR-24-1768-AI-Assurance-A-Repeatable-Process-Assuring-AI-Enabled-Systems.pdf) | MITRE, June 2024
* [AI Red-Teaming Is Not a One-Stop Solution to AI Harms: Recommendations for Using Red-Teaming for AI Accountability](https://datasociety.net/wp-content/uploads/2023/10/Recommendations-for-Using-Red-Teaming-for-AI-Accountability-PolicyBrief.pdf) | Data & Society
* [AI Verification](https://aiverifyfoundation.sg/what-is-ai-verify/)
* [AI Verify Foundation](https://aiverifyfoundation.sg/what-is-ai-verify/) | AI Verify Foundation
* [An In-Depth Guide To Help You Start Auditing Your AI Models](https://censius.ai/blogs/ai-audit-guide) | Censius
* [Artificial Intelligence Impact Assessment](https://ecp.nl/wp-content/uploads/2018/11/Artificial-Intelligence-Impact-Assesment.pdf) | ECP Platform voor de InformatieSamenleving, November 2018
* [Assessing AI: Surveying the Spectrum of Approaches to Understanding and Auditing AI Systems](https://cdt.org/wp-content/uploads/2025/01/2025-01-15-CDT-AI-Gov-Lab-Auditing-AI-report.pdf) | Center for Democracy and Technology (CDT), January 2025
* [AuditBoard: 5 AI Auditing Frameworks to Encourage Accountability](https://www.auditboard.com/blog/ai-auditing-frameworks/)
* [Auditing Artificial Intelligence](https://ec.europa.eu/futurium/en/system/files/ged/auditing-artificial-intelligence.pdf) | ISACA
* [Auditing Guidelines for Artificial Intelligence](https://www.isaca.org/resources/news-and-trends/newsletters/atisaca/2020/volume-26/auditing-guidelines-for-artificial-intelligence) | ISACA
* [Auditing machine learning algorithms: A white paper for public auditors](https://www.auditingalgorithms.net/index.html)
* [Building an early warning system for LLM-aided biological threat creation](https://openai.com/research/building-an-early-warning-system-for-llm-aided-biological-threat-creation) | OpenAI
* [Center for Security and Emerging Technology, Putting Explainable AI to the Test: A Critical Look at AI Evaluation Approaches](https://cset.georgetown.edu/wp-content/uploads/CSET-Putting-Explainable-AI-to-the-Test.pdf) | February 2025
* [Closing the AI accountability gap: defining an end-to-end framework for internal algorithmic auditing](https://dl.acm.org/doi/abs/10.1145/3351095.3372873)
* [Dealing with Bias and Fairness in AI/ML/Data Science Systems](https://docs.google.com/presentation/d/17o_NzplYua5fcJFuGcy1V1-5GFAHk7oHAF4dN44NkUE)
* [Debugging Machine Learning Models](https://debug-ml-iclr2019.github.io/) | ICLR workshop proceedings
* [Evaluating social and ethical risks from generative AI](https://deepmind.google/discover/blog/evaluating-social-and-ethical-risks-from-generative-ai/) | Google
* [First of its kind Generative AI Evaluation Sandbox for Trusted AI by AI Verify Foundation and IMDA](https://www.imda.gov.sg/resources/press-releases-factsheets-and-speeches/press-releases/2023/generative-ai-evaluation-sandbox) | Infocomm Media Development Authority (Singapore)
* [ForHumanity Body of Knowledge](https://forhumanity.center/bok/)
* [Framework for Identifying Highly Consequential AI Use Cases](https://www.scsp.ai/wp-content/uploads/2023/11/SCSP_JHU-HCAI-Framework-Nov-6.pdf) | Special Competitive Studies Project and Johns Hopkins University Applied Physics Laboratory
* [Frameworks and Toolkits for Assuring Responsible AI](https://rai.ac.uk/wp-content/uploads/2025/10/RAIUK-Frameworks-and-Toolkits-Aug-2025.pdf) | Responsible AI UK and Confiance.ai, August 2025
* [Gage Repeatability and Reproducibility](https://asq.org/quality-resources/gage-repeatability)
* [Generative AI Vendor Risk Assessment Guide](https://www.fsisac.com/hubfs/Knowledge/AI/FSISAC_GenerativeAI-VendorEvaluation&QualitativeRiskAssessment.pdf) | Future Society, FS-ISAC, February 2024,
* [How to Perform an AI Audit for UK Organisations](https://www.haptic-networks.com/cyber-security/how-to-perform-an-ai-audit/) | Haptic Networks
* [Human-Calibrated Automated Testing and Validation of Generative Language Models: An Overview](https://arxiv.org/pdf/2411.16391) | Agus Sudjianto, Aijun Zhang, Srinivas Neppalli, Tarun Joshi, and Michael Malohlava, December 7, 2024
* [Identifying and Overcoming Common Data Mining Mistakes](https://support.sas.com/resources/papers/proceedings/proceedings/forum2007/073-2007.pdf)
* [Independent Audit of AI Systems](https://forhumanity.center/independent-audit-of-ai-systems/) | ForHumanity
* [Learning from other domains to advance AI evaluation and testing](https://www.microsoft.com/en-us/research/wp-content/uploads/2025/08/Learning-from-other-Domains-to-Advance-AI-Evaluation-and-Testing_-v3-1.pdf) | Microsoft
* [Learning from other domains to advance AI evaluation and testing](https://www.microsoft.com/en-us/research/wp-content/uploads/2025/08/Learning-from-other-Domains-to-Advance-AI-Evaluation-and-Testing_-v3-1.pdf) | Microsoft, August 2025
* [On Risk Assessment and Mitigation for Algorithmic Systems](https://drive.google.com/file/d/1ZMt7igUcKUq00yakCnbxBCcaA7vajAix/view) | Integrity Institute Report, February 2024
* [OWASP AI Testing Guide](https://owasp.org/www-project-ai-testing-guide/)
* [Prioritizing Real-Time Failure Detection in AI Agents](https://partnershiponai.org/wp-content/uploads/2025/09/agents-real-time-failure-detection.pdf) | Partnership on AI, September 2025
* [Safe and Reliable Machine Learning](https://www.dropbox.com/s/sdu26h96bc0f4l7/FAT19-AI-Reliability-Final.pdf?dl=0)
* [Std 1012-1998 Standard for Software Verification and Validation](https://people.eecs.ku.edu/~hossein/Teaching/Stds/1012.pdf)
* [Taskade: AI Audit PBC Request Checklist Template](https://www.taskade.com/templates/engineering/audit-pbc-request-checklist)
* [TechTarget: 9 questions to ask when auditing your AI systems](https://www.techrepublic.com/article/9-questions-to-ask-when-auditing-your-ai-systems/)
* [Toward an evaluation science for generative AI systems](https://arxiv.org/pdf/2503.05336)
* [Troubleshooting Deep Neural Networks](http://josh-tobin.com/assets/pdf/troubleshooting-deep-neural-networks-01-19.pdf)
* [Twitter Algorithmic Bias Bounty](https://hackerone.com/twitter-algorithmic-bias?type=team)
* [Unite.AI: How to perform an AI Audit in 2023](https://www.unite.ai/how-to-perform-an-ai-audit-in-2023/)
* [When Not to Trust Your Explanations](https://docs.google.com/presentation/d/10a0PNKwoV3a1XChzvY-T1mWudtzUIZi3sCMzVwGSYfM/edit)
* [Who Should Develop Which AI Evaluations?](https://oms-www.files.svdcdn.com/production/downloads/reports/Who%20should%20develop%20which%20AI%20evaluations.pdf?dm=1737016728)

##### Published AI Audits and Evaluations

Completed assessments of identifiable AI and algorithmic systems, including third-party audits, deployer-led evaluations, and regulator investigations.

* [Bias Audit of Morgan Stanley’s Use of Eightfold Model for Scoring Applicants](https://www.morganstanley.com/content/dam/msdotcom/en/disclosures/Bias_Audit_of_Morgan_Stanleys_Use_of_Eightfold_Model_For_Scoring_Applicants.pdf) | BLDS, July 2026. Employer-commissioned audit of résumé screening using actual applicant records. Reports scoring ratios by demographic group and intersection.
* [Report on the Apple Card Investigation](https://www.dfs.ny.gov/system/files/documents/2021/03/rpt_202103_apple_card_investigation.pdf) | New York State Department of Financial Services, March 2021. Regulatory investigation of Goldman Sachs’s underwriting decisions for nearly 400,000 Apple Card applicants. The department reported no evidence of fair-lending violations in the decisions it examined and documented changes to the appeals process.
* [Meta VRS Compliance Metrics Verification Report](https://www.justice.gov/d9/2024-07/meta_vrs_compliance_metrics_verification_report_-_june_28_2024_0.pdf) | Guidehouse, June 2024. Third-party verification that Meta’s Variance Reduction System met the housing-ad delivery targets specified in its U.S. Department of Justice settlement for the period reviewed.
* [Algorithmic Impact Assessment – Advanced Analytics Triage of Visitor Record Applications](https://open.canada.ca/data/dataset/01396e33-2c69-47e5-9381-32e717943b96) | Immigration, Refugees and Citizenship Canada. Completed impact assessment and executive summary of a peer review by Shared Services Canada.
* [Universal Credit Advances Model – Fairness Assessment](https://www.gov.uk/government/publications/fairness-assessment-including-statistical-analysis-of-the-universal-credit-advances-machine-learning-model-1-april-2024-to-31-march-2025/universal-credit-advances-model-fairness-assessment) | UK Department for Work and Pensions, July 2025. The department compared model referrals with human review outcomes and announced retraining and further evaluation after identifying disparities related to age and nationality.
* [The External Audit of the VioGén System](https://dev.eticasfoundation.org/gender/the-external-audit-of-the-viogen-system/) | Eticas Foundation, with the Ana Bella Foundation, 2022. External audit examining how Spanish police use algorithmic risk scores in gender-based violence cases. The researchers worked without access to the system’s source code.
* [Facial Recognition Technology in Law Enforcement Equitability Study](https://science.police.uk/site/assets/files/3396/frt-equitability-study_mar2023.pdf) | National Physical Laboratory, 2023. Operational testing of facial recognition used by the Metropolitan Police and South Wales Police, including performance across demographic groups.
* [Autopilot System Driver Controls – Investigation EA22002](https://static.nhtsa.gov/odi/inv/2022/INCLA-EA22002-14498.pdf) | U.S. National Highway Traffic Safety Administration, April 2024. Combines crash analysis, vehicle testing, and human-factors review. Documents Tesla’s recall and the opening of a separate inquiry into the remedy.
* [External Validation of a Widely Implemented Proprietary Sepsis Prediction Model in Hospitalized Patients](https://jamanetwork.com/journals/jamainternalmedicine/fullarticle/2781307) | Andrew Wong et al., *JAMA Internal Medicine*, 2021. Retrospective external validation found limited predictive performance and a substantial alert burden for the original Epic Sepsis Model in one hospital system.
* [Multicenter Prospective Validation of an Updated Proprietary Sepsis Prediction Model](https://pubmed.ncbi.nlm.nih.gov/41758510/) | Andrew Wong et al., *JAMA Network Open*, 2026. Validation of the Epic Sepsis Model version 2 across four health systems found improved discrimination, with substantial variation across sites and a continued high alert burden.
* [Ambient AI Scribes in Clinical Practice: A Randomized Trial](https://doi.org/10.1056/AIoa2501000) | UCLA Health, *NEJM AI*. Compared Microsoft DAX and Nabla with usual care. Nabla reduced documentation time relative to the control group. The corresponding DAX result did not reach statistical significance.
* [Gender Shades: Intersectional Accuracy Disparities in Commercial Gender Classification](https://proceedings.mlr.press/v81/buolamwini18a.html) | Joy Buolamwini and Timnit Gebru, 2018. External evaluation measured differences in classification accuracy across skin-tone and gender groups in three commercial systems.
* [Actionable Auditing: Investigating the Impact of Publicly Naming Biased Performance Results of Commercial AI Products](https://doi.org/10.1145/3306618.3314244) | Inioluwa Deborah Raji and Joy Buolamwini, 2019. Follow-up to *Gender Shades* retesting products from IBM, Microsoft, and Megvii after disclosure and examining the companies’ responses.
* [LawNet AI: AI-Powered Legal Search](https://file.go.gov.sg/sandbox-salxresaro.pdf) | Singapore Academy of Law and Resaro, Global AI Assurance Sandbox, 2026. Third-party evaluation of answer correctness, fidelity to retrieved materials, and whether citations supported the answers.
* [Agents for Financial Accounting and Reporting](https://file.go.gov.sg/sandbox-earlybirdxknovel.pdf) | Earlybird and Knovel Engineering, Global AI Assurance Sandbox, 2026. Tested document extraction, classification, and reconciliation against human-verified records. Also examined how earlier transactions influenced later decisions.

#### Data Governance, Documentation, and Transparency

* [ABOUT ML Reference Document](https://partnershiponai.org/paper/about-ml-reference-document/)
* [AI Model Registries: A Foundational Tool for AI Governance](https://arxiv.org/pdf/2410.09645) | September 2024
* [C2PA: Coalition for Content Provenance and Authenticity](https://c2pa.org/) | (C2PA)
* [Coalition for Content Provenance and Authenticity](https://c2pa.org/) | (C2PA)
* [Data governance in AI: Mapping governance](https://theodi.org/insights/reports/understanding-data-governance-in-ai-mapping-governance/) | Open Data Institute
* [Data governance in the cloud - part 1 - People and processes](https://cloud.google.com/blog/products/data-analytics/data-governance-and-operating-model-for-analytics-pt1) | Google
* [Data Governance in the Cloud - part 2 - Tools](https://cloud.google.com/blog/products/data-analytics/data-governance-in-the-cloud-part-2-tools) | Google
* [Data Privacy FAQ](https://aws.amazon.com/compliance/data-privacy-faq/) | AWS
* [Data Provenance Explorer](https://www.dataprovenance.org/)
* [Data Statements](https://techpolicylab.uw.edu/data-statements/) | University of Washington Tech Policy Lab
* [Data Stewardship in Practice](https://www.turing.ac.uk/sites/default/files/2024-06/aieg-ati-5-datastewardshipv1.2.pdf) | The Alan Turing Institute
* [Data Use Policy](https://ourdataourselves.tacticaltech.org/data-use-policy/) | Our Data Our Selves, Tactical Tech
* [How do I cite generative AI in MLA style?](https://style.mla.org/citing-generative-ai/) | MLA
* [Know Your Data](https://knowyourdata.withgoogle.com/) | Google
* [Language Model Risk Cards: Starter Set](https://github.com/leondz/lm_risk_cards) | ![](https://img.shields.io/github/stars/leondz/lm_risk_cards?style=social)
* [Manifest MLBOM Wiki](https://github.com/manifest-cyber/mlbom)
* [Model Transparency Ratings](https://aimodelratings.com/) | Trustible
* [model-cards-and-datasheets](https://github.com/ivylee/model-cards-and-datasheets) | ![](https://img.shields.io/github/stars/ivylee/model-cards-and-datasheets?style=social)
* [Our Data Our Selves, Data Use Policy](https://ourdataourselves.tacticaltech.org/data-use-policy/)
* [PAIR Explorables: Datasets Have Worldviews](https://pair.withgoogle.com/explorables/dataset-worldviews/)
* [Privacy Notice](https://aws.amazon.com/privacy/) | AWS
* [Responsible Data Stewardship in Practice](https://www.turing.ac.uk/sites/default/files/2024-06/aieg-ati-5-datastewardshipv1.2.pdf) | The Alan Turing Institute
* [Synthetic Data: The New Data Frontier](https://reports.weforum.org/docs/WEF_Synthetic_Data_2025.pdf) | World Economic Forum, September 2025
* [System cards](https://ai.meta.com/tools/system-cards/) | Meta
* [The Foundation Model Transparency Index](https://crfm.stanford.edu/fmti/)
* [The Landscape of ML Documentation Tools](https://huggingface.co/docs/hub/model-card-landscape-analysis) | Hugging Face
* [Towards Traceability in Data Ecosystems using a Bill of Materials Model](https://arxiv.org/pdf/1904.04253.pdf) | Manifest MLBOM Wiki
* [Understanding data governance in AI: Mapping governance](https://theodi.org/insights/reports/understanding-data-governance-in-ai-mapping-governance/) | Open Data Institute
* [University of California, Berkeley, Information Security Office, How to Write an Effective Website Privacy Statement](https://security.berkeley.edu/how-write-effective-website-privacy-statement)
* [University of Washington Tech Policy Lab, Data Statements](https://techpolicylab.uw.edu/data-statements/)

#### Safety, Security, and Incident Response

* [A Digital Pandemic: Uncovering the Role of 'Yahoo Boys' in the Surge of Social Media-Enabled Financial Sextortion Targeting Minors](https://networkcontagion.us/wp-content/uploads/Yahoo-Boys_1.2.24.pdf) | Network Contagion Research Institute (NCRI), January 2024
* [Adverse Event Reporting for AI: Developing the Information Infrastructure Government Needs to Learn and Act](https://hai.stanford.edu/assets/files/hai-reglab-issue-brief-adverse-event-reporting-for-ai.pdf) | July 2025
* [AI Accidents: An Emerging Threat: What Could Happen and What to Do, CSET Policy Brief, July 2021](https://cset.georgetown.edu/wp-content/uploads/CSET-AI-Accidents-An-Emerging-Threat.pdf)
* [AI Ethics and Governance in Practice: AI Safety in Practice](https://www.turing.ac.uk/news/publications/ai-ethics-and-governance-practice-ai-safety-practice) | The Alan Turing Institute
* [AI Safety in Practice](https://www.turing.ac.uk/sites/default/files/2024-06/aieg-ati-6-safetyv1.2.pdf) | The Alan Turing Institute
* [AI-enabled Biosecurity: Opportunities to Strengthen U.S. Biosecurity from AI-Enabled Bioterrorism: What Policymakers Should Know](https://csis-website-prod.s3.amazonaws.com/s3fs-public/2025-08/250806_Adamson_AI-Enabled_Bioterrorism.pdf?VersionId=vS8T0bGMLr_lU7RTcXs8im_ndJuGz0cM) | Center for Strategic and International Studies, August 2025
* [AI-Generated Algorithmic Virality](https://aiforensics.org/uploads/GenAI%20Report.pdf) | AI Forensics, June 2025
* [AI-Generated Disinformation in Europe and Africa: Use Cases, Solutions and Transnational Learning](https://www.kas.de/documents/285576/0/Study+_+AI-Generated+Disinformation+in+Europe+and+Africa+-+Ebook+%281%29.pdf/a51f9394-e955-21a1-df30-38585122303c?version=1.0&t=1739539822992) | Konrad Adenauer Stiftung, January 31, 2025
* [An Overview of Catastrophic AI Risks](https://arxiv.org/pdf/2306.12001) | Dan Hendrycks, Mantas Mazeika, and Thomas Woodside, October 9, 2023
* [Architectural Risk Analysis of Large Language Models](https://berryvilleiml.com/results/BIML-LLM24.pdf) | Berryville Institute of Machine Learning, requires free account
* [Artificial Intelligence Harm and Human Rights: A High Level Exploration of the Interaction of AI Harms](https://icaad.ngo/2025/09/29/ai-harm-and-human-rights/) | ICAAD and King & Wood Mallesons, September 29, 2025
* [Azure AI Content Safety](https://azure.microsoft.com/en-us/products/ai-services/ai-content-safety) | Microsoft
* [Best Practices for AI and Automation in Trust and Safety](https://dtspartnership.org/wp-content/uploads/2024/09/DTSP_Best-Practices-for-AI-Automation-in-Trust-Safety.pdf) | Digital Trust & Safety Partnership, September 2024
* [Center for Countering Digital Hate, Fake Friend: How ChatGPT betrays vulnerable teens by encouraging dangerous behavior](https://counterhate.com/wp-content/uploads/2025/08/Fake-Friend_CCDH_FINAL-public.pdf) | Center for Countering Digital Hate, 2025
* [Center for Countering Digital Hate, YouTube's Anorexia Algorithm: How YouTube Recommends Eating Disorders Videos to Young Girls](https://counterhate.com/wp-content/uploads/2024/12/CCDH.YoutubeED.Nov24.Report_FINAL.pdf) | Center for Countering Digital Hate (CCDH)
* [Center for Democracy and Technology, In Deep Trouble: Surfacing Tech-Powered Sexual Harassment in K-12 Schools](https://cdt.org/insights/report-in-deep-trouble-surfacing-tech-powered-sexual-harassment-in-k-12-schools/)
* [Center for Security and Emerging Technology, AI Incident Collection: An Observational Study of the Great AI Experiment](https://cset.georgetown.edu/publication/ai-incident-collection-an-observational-study-of-the-great-ai-experiment/)
* [Center for Security and Emerging Technology, Understanding AI Harms: An Overview](https://cset.georgetown.edu/article/understanding-ai-harms-an-overview/)
* [Character Flaws: School Shooters, Anorexia Coaches, and Sexualized Minors: A Look at Harmful Character Chatbots and the Communities That Build Them](https://public-assets.graphika.com/reports/graphika-report-character-flaws.pdf) | Graphika Atlas Report, March 2025
* [Deepfake Pornography Goes to Washington: Measuring the Prevalence of AI-Generated Non-Consensual Intimate Imagery Targeting Congress](https://static1.squarespace.com/static/6612cbdfd9a9ce56ef931004/t/67586997eaec5c6ae3bb5e24/1733847451191/ASP+DFP+Report.pdf) | American Sunlight Project, December 11, 2024
* [Disrupting malicious uses of AI: June 2025](https://cdn.openai.com/threat-intelligence-reports/5f73af09-a3a3-4a55-992e-069237681620/disrupting-malicious-uses-of-ai-june-2025.pdf) | OpenAI
* [Emotional Manipulation by AI Companions](https://www.hbs.edu/ris/Publication%20Files/26005_951004f6-0b0b-432b-846a-5f95c103d07c.pdf) | Harvard Business School, 2025
* [Evidence of CCP Censorship, Propaganda in U.S. LLM Responses](https://cdn.prod.website-files.com/67919c3b2972e57c613c2ea2/685b1a27a830fb5b6e7ff511_Sentinel%20Brief%20-%20Evidence%20of%20CCP%20Censorship%20in%20LLM%20Responses.pdf) | Sentinel Brief
* [Generative AI: A New Threat for Online Child Sexual Exploitation and Abuse](https://unicri.org/sites/default/files/2024-09/Generative-AI-New-Threat-Online-Child-Abuse.pdf) | United Nations Interregional Crime and Justice Research Institute (UNICRI)  Centre for AI and Robotics, Bracket Foundation, and Value for Good, September 2024
* [Guide for Preparing and Responding to Deepfake Events: From the OWASP Top 10 for LLM Applications Team](https://genai.owasp.org/resource/guide-for-preparing-and-responding-to-deepfake-events/) | OWASP, Version 1, September 2024
* [How Microsoft names threat actors](https://learn.microsoft.com/en-us/unified-secops-platform/microsoft-threat-actor-naming) | Microsoft
* [Information System Contingency Planning Guidance](https://www.isaca.org/resources/isaca-journal/issues/2021/volume-3/information-system-contingency-planning-guidance) | Larry G. Wlosinski, April 30, 2021
* [Mitigating the risk of generative AI models creating Child Sexual Abuse Materials: An analysis by child safety nonprofit Thorn](https://partnershiponai.org/wp-content/uploads/2024/11/case-study-thorn.pdf) | Partnership on AI and Thorn
* [Multi-Agent Risks from Advanced AI](https://www.cs.toronto.edu/~nisarg/papers/Multi-Agent-Risks-from-Advanced-AI.pdf) | Cooperative AI Foundation, February 2025
* [News Integrity in AI Assistants: An international PSM study](https://www.ebu.ch/Report/MIS-BBC/NI_AI_2025.pdf) | EBU and BBC, October 2025
* [Opportunities to Strengthen U.S. Biosecurity from AI-Enabled Bioterrorism: What Policymakers Should Know](https://csis-website-prod.s3.amazonaws.com/s3fs-public/2025-08/250806_Adamson_AI-Enabled_Bioterrorism.pdf?VersionId=vS8T0bGMLr_lU7RTcXs8im_ndJuGz0cM) | Center for Strategic and International Studies, August 2025
* [Organization and Training of a Cyber Security Team](http://ieeexplore.ieee.org/document/1245662)
* [OWASP GenAI Security Project – Solutions Reference Guide Q2–Q3 2025](https://genai.owasp.org/download/51936/?tmstv=1762286938) | OWASP GenAI Security Project, November 2025
* [OWASP Top 10 for Agentic Applications 2026](https://genai.owasp.org/download/52117/?tmstv=1765059207) | OWASP GenAI Security Project
* [RAND Corporation, Analyzing Harms from AI-Generated Images and Safeguarding Online Authenticity](https://www.rand.org/pubs/perspectives/PEA3131-1.html)
* [RAND Corporation, Strengthening Emergency Preparedness and Response for AI Loss of Control Incidents](https://www.rand.org/content/dam/rand/pubs/research_reports/RRA3800/RRA3847-1/RAND_RRA3847-1.pdf) | RAND Europe, July 30, 2025
* [Sample AI Incident Response Checklist](https://bnh-ai.github.io/resources/)
* [Secure AI Framework Approach](https://services.google.com/fh/files/blogs/google_secure_ai_framework_approach.pdf) | Google
* [Secure AI Framework Summary](https://services.google.com/fh/files/blogs/google_secure_ai_framework_summary.pdf) | Google
* [Securing Agentic Applications Guide 1.0](https://genai.owasp.org/download/49059/?tmstv=1753666640) | OWASP GenAI Security Project, July 2025
* [State of Agentic AI Security and Governance: OWASP Gen AI Security Project Agentic Security Initiative](https://genai.owasp.org/download/50592/?tmstv=1754459367) | Version 1.0, July 2025
* [Taxonomy of Failure Mode in Agentic AI Systems](https://cdn-dynmedia-1.microsoft.com/is/content/microsoftcorp/microsoft/final/en-us/microsoft-brand/documents/Taxonomy-of-Failure-Mode-in-Agentic-AI-Systems-Whitepaper.pdf) | Microsoft
* [The Complete Guide to Crowdsourced Security Testing, Government Edition](https://www.synack.com/wp-content/uploads/2022/09/Crowdsourced-Security-Landscape-Government.pdf) | Synack
* [The Implications of Artificial Intelligence in Cybersecurity: Shifting the Offense-Defense Balance](https://securityandtechnology.org/virtual-library/reports/the-implications-of-artificial-intelligence-in-cybersecurity/) | Institute for Security and Technology (IST)
* [The Rise of Generative AI and the Coming Era of Social Media Manipulation 3.0: Next-Generation Chinese Astroturfing and Coping with Ubiquitous AI](https://www.rand.org/pubs/perspectives/PEA2679-1.html)
* [Warning Signs: The Future of Privacy and Security in an Age of Machine Learning](https://fpf.org/wp-content/uploads/2019/09/FPF_WarningSigns_Report.pdf)
* [Why We Need to Know More: Exploring the State of AI Incident Documentation Practices](https://dl.acm.org/doi/fullHtml/10.1145/3600211.3604700)
* [You Created A Machine Learning Application Now Make Sure It's Secure](https://www.oreilly.com/ideas/you-created-a-machine-learning-application-now-make-sure-its-secure)
* [YouTube's Anorexia Algorithm: How YouTube Recommends Eating Disorders Videos to Young Girls](https://counterhate.com/wp-content/uploads/2024/12/CCDH.YoutubeED.Nov24.Report_FINAL.pdf) | Center for Countering Digital Hate (CCDH)

#### Sector-Specific Implementation Guidance

* [A Guide to AI in Schools: Perspectives for the Perplexed](https://tsl.mit.edu/wp-content/uploads/2025/08/GuideToAIInSchools.pdf)
* [AI Decision-Making and the Courts: A guide for Judges, Tribunal Members, and Court Administrators](https://aija.org.au/wp-content/uploads/2023/12/AIJA_AI-DecisionMakingReport_2023update.pdf) | The Australasian Institute of Judicial Administration Inc., published June 2022 and revised and republished December 2023
* [AI in the Public Service: From Principles to Practice](https://oxcaigg.oii.ox.ac.uk/wp-content/uploads/sites/11/2021/12/AI-in-the-Public-Service-Final.pdf) | Oxford Commission on AI & Good Governance
* [AI Policy](https://taylorandfrancis.com/our-policies/ai-policy/) | Taylor & Francis
* [AI Won't Replace the General: Algorithms, Decision-making and Battlefield Command](https://www.turing.ac.uk/sites/default/files/2025-09/turing_final_report_ai_wont_replace_the_general_2025.pdf) | The Alan Turing Institute, September 2025
* [Artificial Intelligence in the Securities Industry](https://www.finra.org/sites/default/files/2020-06/ai-report-061020.pdf) | Financial Industry Regulatory Authority
* [Artificial Intelligence Tools Versus Practice in Conflict Prediction: The Case of Mali](https://hcss.nl/wp-content/uploads/2020/04/Artificial-Intelligence-Tools-Versus-Practice-in-Conflict-Prediction-The-Case-of-Mali.pdf) | The Hague Centre for Strategic Studies, April 29, 2020
* [Explainable AI in Finance: Addressing the Needs of Diverse Stakeholders](https://rpc.cfainstitute.org/sites/default/files/docs/research-reports/wilson_explainableaiinfinance_online.pdf) | Cheryll-Ann Wilson, CFA Institute, Research & Policy Center, August 2025
* [Guidelines for AI in parliaments](https://www.ipu.org/file/20632/download) | Inter-Parliamentary Union, December 2024
* [Health Care Artificial Intelligence Code of Conduct](https://www.ncbi.nlm.nih.gov/books/n/nap29087/pdf/) | National Academy of Medicine, 2025
* [How Can We Tackle AI-Fueled Misinformation and Disinformation in Public Health?](https://www.bu.edu/ceid/2024/04/25/how-can-we-tackle-ai-fueled-misinformation-and-disinformation-in-public-health/) | Brown University
* [International Bar Association, The Future Is Now: Artificial Intelligence and the Legal Profession](https://www.ibanet.org/document?id=The-future-is%20now-AI-and-the-legal-profession-report) | International Bar Association and the Center for AI and Digital Policy
* [Key Considerations When Using Artificial Intelligence in the Public Sector](https://www.aaas.org/sites/default/files/2025-01/Key%20Considerations%20AI%20for%20Public%20Sector.pdf) | EPI Center and AAAS, February 2025
* [LC Labs AI Planning Framework](https://github.com/LibraryOfCongress/labs-ai-framework) | ![](https://img.shields.io/github/stars/LibraryOfCongress/labs-ai-framework?style=social), Library of Congress
* [Map of Practices: AutoPractices](https://findresearcher.sdu.dk/ws/portalfiles/portal/295221640/AutoPractices_Map_WEB.pdf) | Governing AI Technologies in Military Systems from the Bottom Up: Practices to Sustain and Strengthen Human Agency, September 2025, The AutoPractices Project. Odense: Center for War Studies
* [SHRM Generative Artificial Intelligence AI Chatbot Usage Policy](https://www.shrm.org/resourcesandtools/tools-and-samples/policies/pages/chatgpt-generative-ai-usage.aspx)
* [The Ethics of Developing, Implementing, and Using Advanced Warehouse Technologies: Top-Down Principles Versus The Guidance Ethics Approach](https://journals.open.tudelft.nl/jhtr/article/view/7098/6136)
* [The Future Is Now: Artificial Intelligence and the Legal Profession](https://www.ibanet.org/document?id=The-future-is%20now-AI-and-the-legal-profession-report) | International Bar Association and the Center for AI and Digital Policy
* [The Responsible Use of AI in Healthcare](https://digitalassets.jointcommission.org/api/public/content/dcfcf4f1a0cc45cdb526b3cb034c68c2) | The Joint Commission and Coalition for Health AI, 2025

#### Research, Surveys, and Reference Collections

* [2024 State of the AI Regulatory Landscape](https://drive.google.com/file/d/13gyYbBixU75QwFQDTku0AMIovbeTp9_g/view)
* [A NIST Foundation To Support The Agency’s AI Mandate](https://fas.org/publication/nist-foundation/)
* [A Primer for Developers and Policymakers](https://www.rand.org/pubs/research_reports/RRA3084-1.html)
* [Access Now, Regulatory Mapping on Artificial Intelligence in Latin America: Regional AI Public Policy Report](https://www.accessnow.org/wp-content/uploads/2024/07/TRF-LAC-Reporte-Regional-IA-JUN-2024-V3.pdf)
* [AI alignment vs AI ethical treatment: Ten challenges](https://www.globalprioritiesinstitute.org/wp-content/uploads/Bradley-and-Saad-AI-alignment-vs-AI-ethical-treatment_-Ten-challenges.pdf) | Adam Bradley and Bradford Saad, Global Priorities Institute, July 2024
* [AI Canon](https://a16z.com/ai-canon/) | Andreessen Horowitz (a16z)
* [AI For a Planet Under Pressure](https://www.stockholmresilience.org/download/18.15c171219a15332ff93f68/1762500974262/AI%20for%20a%20planet%20under%20pressure_digital2.pdf) | Stockholm Resilience Centre, Stockholm University, November 5, 2025
* [AI Governance Alliance Briefing Paper Series](https://www3.weforum.org/docs/WEF_AI_Governance_Alliance_Briefing_Paper_Series_2024.pdf) | World Economic Forum, January 2024
* [AI Governance and the EU's Strategic Role in 2025](https://cadmus.eui.eu/server/api/core/bitstreams/cb201cb1-d7e1-40aa-96fb-023c5b22c22f/content) | Florence School of Transnational Governance, Marta Cantero Gamito, August 2025
* [AI Governance InternationaL Evaluation AGILE Index 2025](https://agile-index.ai/AGILE-Index-Report-2025-EN.pdf) | July 2025
* [AI Governance Needs Sociotechnical Expertise: Why the Humanities and Social Sciences Are Critical to Government Efforts](https://datasociety.net/wp-content/uploads/2024/05/DS_AI_Governance_Policy_Brief.pdf)
* [AI in Africa](https://landscapestudy.tiiny.site/) | Global Center on AI Governance, AI in Africa: A Landscape Study, April 2025
* [AI Liability Along the Value Chain](https://wp.table.media/wp-content/uploads/2025/04/01152117/AI-Liability-Along-the-Value-Chain_Beatriz-Arcila.pdf) | Mozilla, 2025
* [AI Safety Governance, the Southeast Asian Way](https://www.brookings.edu/wp-content/uploads/2025/08/GS_08252025_AISA_report.pdf) | Brookings Center for Technology Innovation, AI Safety Asia (AISA), August 2025
* [AI Snake Oil](https://www.aisnakeoil.com/)
* [AI Standards Hub](https://www.turing.ac.uk/research/research-projects/ai-standards-hub) | The Alan Turing Institute
* [AI Sustainability Outlook: The Challenges, Potential, and Path Forward](https://www.salesforce.com/en-us/wp-content/uploads/sites/4/documents/company/sustainability/salesforce-ai-sustainability-outlook.pdf) | Salesforce
* [AI-Relevant Regulatory Precedents: A Systematic Search Across All Federal Agencies](https://www.iaps.ai/research/ai-relevant-regulatory-precedent)
* [An Overview of Artificial Intelligence Ethics](https://ieeexplore.ieee.org/document/9844014)
* [Artificial Intelligence in Africa: Challenges and Opportunities](https://www.policycenter.ma/sites/default/files/2024-09/PB_23_24%20%28Azeroual%29%20%28EN%29.pdf) | Policy Center for the New South, Fahd Azaroual, May 2024
* [Assessing the Implementation of Federal AI Leadership and Compliance Mandates](https://hai.stanford.edu/sites/default/files/2025-01/HAI-RegLab-White-Paper-Federal-AI-Leadership-and-Compliance.pdf) | Stanford University Human-Centered Artificial Intelligence (HAI)
* [Brendan Bycroft's LLM Visualization](https://bbycroft.net/llm)
* [Casey Flores, AIGP Study Guide](https://www.linkedin.com/feed/update/urn:li:activity:7201048113090809856?utm_source=share&utm_medium=member_desktop)
* [Cataloguing LLM Evaluations](https://aiverifyfoundation.sg/downloads/Cataloguing_LLM_Evaluations.pdf) | AI Verify Foundation, Infocomm Media Development Authority (Singapore) and AI Verify Foundation, October 2023
* [CEN-CENELEC JTC21 AI Standards: Complete Detailed Overview](https://jtc21.eu/wp-content/uploads/2025/06/CEN-CENELEC-JTC21-AI-Standards-Complete-Detailed-Overview.pdf)
* [Center for AI and Digital Policy Reports](https://www.caidp.org/reports/)
* [Center for Democracy and Technology, AI Policy & Governance](https://cdt.org/area-of-focus/ai-policy-governance/)
* [Center for Security and Emerging Technology, Chinese Critiques of Large Language Models: Finding the Path to General Intelligence](https://cset.georgetown.edu/wp-content/uploads/CSET-Chinese-Critiques-of-Large-Language-Models-Finding-the-Path-to-General-Artificial-Intelligence.pdf) | January 2025
* [Center for Security and Emerging Technology, CSET Publications](https://cset.georgetown.edu/publications/)
* [Center for Security and Emerging Technology, Repurposing the Wheel: Lessons for AI Standards](https://cset.georgetown.edu/publication/repurposing-the-wheel/)
* [Chinese Critiques of Large Language Models: Finding the Path to General Intelligence](https://cset.georgetown.edu/wp-content/uploads/CSET-Chinese-Critiques-of-Large-Language-Models-Finding-the-Path-to-General-Artificial-Intelligence.pdf) | CSET, January 2025
* [Countries With Draft AI Legislation or Frameworks](https://dominiquesheltonleipzig.com/country-legislation-frameworks/) | Dominique Shelton Leipzig
* [Digital Policy Alert, The Anatomy of AI Rules: A systematic comparison of AI rules across the globe](https://digitalpolicyalert.org/ai-rules/the-anatomy-of-AI-rules)
* [Distill](https://distill.pub)
* [Doing AI Differently: Rethinking the foundations of AI via the humanities](https://www.turing.ac.uk/sites/default/files/2025-07/doing_ai_differently_white_paper.pdf) | Alan Turing Institute, July 31, 2025
* [Fairly's Global AI Regulations Map](https://github.com/fairlyAI/global-ai-regulations-map/blob/dev/README.md) | ![](https://img.shields.io/github/stars/fairlyAI/global-ai-regulations-map?style=social)
* [Fairness and Bias in Algorithmic Hiring: A Multidisciplinary Survey](https://dl.acm.org/doi/10.1145/3696457)
* [Federation of American Scientists, A NIST Foundation To Support The Agency’s AI Mandate](https://fas.org/publication/nist-foundation/)
* [Forging Global Cooperation on AI Risks: Cyber Policy as a Governance Blueprint](https://parispeaceforum.org/app/uploads/2025/02/forging-global-cooperation-on-ai-risks-cyber-policy-as-a-governance-blueprint.pdf) | Paris Peace Forum, February 2025
* [Gen-AI: Artificial Intelligence and the Future of Work](https://www.imf.org/-/media/Files/Publications/SDN/2024/English/SDNEA2024001.ashx) | International Monetary Fund
* [Global AI Governance Law and Policy: Canada, EU, Singapore, UK and US](https://iapp.org/media/pdf/resource_center/global_ai_governance_law_policy_series.pdf) | IAPP
* [Guidelines on the Application of the Definition of an AI System in the AI Act: ELI Proposal for a Three-Factor Approach](https://www.europeanlawinstitute.eu/fileadmin/user_upload/p_eli/Publications/ELI_Response_on_the_definition_of_an_AI_System.pdf) | European Law Institute, Response of the ELI to the EU Commission's Consultation, November 1, 2024
* [HackerOne Blog](https://www.hackerone.com/vulnerability-and-security-testing-blog)
* [How People Around the World View AI](https://www.pewresearch.org/wp-content/uploads/sites/20/2025/10/pg_2025.10.15_ai_report.pdf) | Pew Research Center, October 15, 2025
* [Implementing the AI Act in Belgium: Scope of Application and Authorities](https://data-en-maatschappij.ai/uploads/Policy-brief-Implementing-the-AI-act-in-Belgium_2024-12-23-115650_shpg.pdf) | Data & Society Knowledge Centre, December 2024
* [Institute for AI Policy and Strategy](https://www.iaps.ai/ourresearch) | (IAPS)
* [Institute of Internal Auditors](https://www.theiia.org/en/pages/search-results/?keyword=artificial+intelligence)
* [International AI Safety Report](https://internationalaisafetyreport.org/sites/default/files/2025-10/first-key-update_0.pdf) | First Key Update, Capabilities and Risk Implications, October 2025
* [International Monetary Fund, Gen-AI: Artificial Intelligence and the Future of Work](https://www.imf.org/-/media/Files/Publications/SDN/2024/English/SDNEA2024001.ashx)
* [ITI's AI Security Policy Principles](https://www.itic.org/documents/artificial-intelligence/ITI_AI-Security-Principles_102124_FINAL.pdf) | Information Technology Industry (ITI) Council, October 2024
* [Just Security's Artificial Intelligence Archive](https://www.justsecurity.org/99958/just-securitys-artificial-intelligence-archive/)
* [Large language models explained with a minimum of math and jargon](https://www.understandingai.org/p/large-language-models-ed-with)
* [LLM Visualization](https://bbycroft.net/llm)
* [Machine Learning Quick Reference: Algorithms](https://support.sas.com/rnd/app/data-mining/enterprise-miner/pdfs/Machine_Learning_Quick_Ref_Algorithms_Mar2017.pdf)
* [Machine Learning Quick Reference: Best Practices](https://support.sas.com/rnd/app/data-mining/enterprise-miner/pdfs/Machine_Learning_Quick_Ref_Best_Practices.pdf)
* [Mapping Technical Safety Research at AI Companies: A literature review and incentives analysis](https://arxiv.org/pdf/2409.07878) | (IAPS)
* [Navigating AI Compliance Part 1 Tracing Failure Patterns in History](https://securityandtechnology.org/wp-content/uploads/2024/12/Navigating-AI-Compliance.pdf) | Institute for Security and Technology (IST), December 2024
* [Navigating the AI Frontier: A Primer on the Evolution and Impact of AI Agents](https://reports.weforum.org/docs/WEF_Navigating_the_AI_Frontier_2024.pdf) | World Economic Forum and Capgemini, December 2024
* [NewsGuard AI Tracking Center](https://www.newsguardtech.com/special-reports/ai-tracking-center/)
* [Open Problems in Technical AI Governance: A repository of open problems in technical AI governance](https://taig.stanford.edu/)
* [Open Sourcing Highly Capable Foundation Models](https://www.governance.ai/research-paper/open-sourcing-highly-capable-foundation-models)
* [Perspectives on Issues in AI Governance](https://ai.google/static/documents/perspectives-on-issues-in-ai-governance.pdf) | Google
* [Policy Center for the New South, Artificial Intelligence in Africa: Challenges and Opportunities](https://www.policycenter.ma/sites/default/files/2024-09/PB_23_24%20%28Azeroual%29%20%28EN%29.pdf) | Fahd Azaroual, May 2024
* [Raising Standards: Data and Artificial Intelligence in Southeast Asia](https://asiasociety.org/sites/default/files/inline-files/ASPI_RaisingStandards_report_fin_web_0.pdf) | Asia Society Policy Institute, Elina Noor and Mark Bryan Manantan, July 2022
* [RAND Corporation, A Primer for Developers and Policymakers](https://www.rand.org/pubs/research_reports/RRA3084-1.html)
* [RAND Corporation, US Tort Liability for Large-Scale Artificial Intelligence Damages, A Primer for Developers and Policymakers](https://www.rand.org/pubs/research_reports/RRA3084-1.html)
* [Ravit Dotan's Projects](https://www.techbetter.ai/projects-1)
* [Real People in Fake Porn: How a Federal Right of Publicity Could Assist in the Regulation of Deepfake Pornography](https://www.americanbar.org/content/dam/aba/publications/Jurimetrics/spring-2024/real-people-in-fake-porn-how-a-federal-right-of-publicity-could-assist-in-the-regulation-of-deepfake-pornography.pdf)
* [Recommendations for the Independent International Scientific Panel on AI and the Global Dialogue on AI Governance](https://drive.google.com/file/d/17mBzqt7foXThI9xcAP8gsTKan34Zk5Mv/view) | Simon Institute for Longterm Governance, February 2025
* [Regulating Under Uncertainty: Governance Options for Generative AI](https://fsi9-prod.s3.us-west-1.amazonaws.com/s3fs-public/2024-12/GenAI_Report_REV_Master_%20as%20of%20Dec%2012.pdf) | Stanford Cyber Policy Center, Florence G'Sell, September 2024
* [Sovereign AI and Sustainable Computation for Indigenous Communities](https://iem.ucsd.edu/_files/GEMSTONES-FOX-ZGPUS-PLUS-BIOSKETCH-031225.pdf) | Keolu Fox
* [State of AI Safety in China](https://concordia-ai.com/wp-content/uploads/2025/07/State-of-AI-Safety-in-China-2025.pdf) | Concordia AI, July 2025
* [Summary Report: Workshop on the Geopolitics of Critical Minerals and the AI Supply Chain](https://www.ias.edu/sites/default/files/Critical-Minerals-Workshop_Summary-Report.pdf) | Institute for Advanced Study, August 2025
* [Tech Policy Press - Artificial Intelligence](https://www.techpolicy.press/category/artificial-intelligence/)
* [Technology Trends Outlook 2025](https://www.mckinsey.com/~/media/mckinsey/business%20functions/mckinsey%20digital/our%20insights/the%20top%20trends%20in%20tech%202025/mckinsey-technology-trends-outlook-2025.pdf) | McKinsey & Company, July 2025, Fifth Edition
* [The AI Act between Digital and Sectoral Regulations](https://www.bertelsmann-stiftung.de/fileadmin/files/user_upload/The_AI_Act_between_Digital_and_Sectoral_Regulations__2024_en.pdf) | Bertelsmann Stiftung, December 2024
* [The AI Act is coming: EU reaches political agreement on comprehensive regulation of artificial intelligence](https://www.engage.hoganlovells.com/knowledgeservices/news/the-ai-act-is-coming-eu-reaches-political-agreement-on-comprehensive-regulation-of-artificial-intelligence?nav=FRbANEucS95NMLRN47z%2BeeOgEFCt8EGQ71hKXzqW2Ec%3D&key=BcJlhLtdCv6%2FJTDZxvL23TQa3JHL2AIGr93BnQjo2SkGJpG9xDX7S2thDpAQsCconWHAwe6cJTmX%2FZxLGrXbZz2L%2BEiiz68X&uid=iZAX%2FROFT6Q%3D) | Hogan Lovells
* [The Ethics of AI Ethics: An Evaluation of Guidelines](https://link.springer.com/content/pdf/10.1007/s11023-020-09517-8.pdf)
* [Towards Effective Governance of Foundation Models and Generative AI](https://thefuturesociety.org/towards-effective-governance-of-foundation-models-and-generative-ai/) | Future Society
* [Transformed by AI: How Generative Artificial Intelligence Could Affect Work in the UK—And How to Manage It](https://ippr-org.files.svdcdn.com/production/Downloads/Transformed_by_AI_March24_2024-03-27-121003_kxis.pdf) | Institute for Public Policy Research (IPPR)
* [US Open-Source AI Governance: Balancing Ideological and Geopolitical Considerations with China Competition](https://cdn.prod.website-files.com/65af2088cac9fb1fb621091f/67aaca031ed677c879434284_Final_US%20Open-Source%20AI%20Governance.pdf) | Center for AI Policy, February 2025
* [Worldwide AI Ethics: A Review of 200 Guidelines and Recommendations for AI Governance](https://arxiv.org/pdf/2206.11922)

#### Infographics and Cheat Sheets

* [Foundation Model Development Cheatsheet](https://fmcheatsheet.org/)
* Future of Privacy Forum
  * [EU AI Act: A Comprehensive Implementation & Compliance Timeline](https://fpf.org/resource/eu-ai-act-a-comprehensive-implementation-compliance-timeline/)
  * [The Spectrum of Artificial Intelligence](https://fpf.org/wp-content/uploads/2021/01/FPF_AIEcosystem_illo_03.pdf)
* [Generative AI framework and Generative AI value tree modelling diagram](https://media.licdn.com/dms/image/v2/D4D22AQEKqP2a6_rsCw/feedshare-shrink_1280/B4DZP0cUWFHUAo-/0/1734972885448?e=1738195200&v=beta&t=PMJq6Ti1lisMMkyhnWojcdDt_DAlmYtV6MUQbqWu4hc)
* [Global Index for AI Safety: AGILE Index on Global AI Safety Readiness Feb 2025](https://agile-index.ai/Global-Index-For-AI-Safety-Report-EN.pdf)
* IAPP
  * [EU AI Act Cheat Sheet](https://iapp.org/media/pdf/resource_center/eu_ai_act_cheat_sheet.pdf)
  * [EU AI Act Compliance Matrix](https://iapp.org/resources/article/eu-ai-act-compliance-matrix/)
* [Machine Learning Attack_Cheat_Sheet](https://resources.oreilly.com/examples/0636920415947/-/blob/master/Attack_Cheat_Sheet.png)
* [Navigating the EU AI Act: A Process Map for making AI Systems available](https://www.appliedai-institute.de/assets/files/EU_AI_Act_Compliance_Journey.pdf) | AppliedAI Institute
* [Oliver Patel's Cheat Sheets](https://www.linkedin.com/in/oliver-patel/recent-activity/images/)

#### AI Red-Teaming Resources

##### Papers

* [Adding Error Bars to Evals: A Statistical Approach to Language Model Evaluations](https://arxiv.org/pdf/2411.00640)
* [Exploiting Novel GPT-4 APIs](https://arxiv.org/abs/2312.14302)
* [GenAI Red Teaming Guide: A Practical Approach to Evaluating AI Vulnerabilities](https://genai.owasp.org/download/44859/?tmstv=1737593350) | OWASP Version 1.0, January 23, 2025
* [Identifying and Eliminating CSAM in Generative ML Training Data and Models](https://purl.stanford.edu/kh752sm9123)
* [Jailbreaking Black Box Large Language Models in Twenty Queries](https://arxiv.org/abs/2310.08419)
* [LLM Agents can Autonomously Exploit One-day Vulnerabilities](https://arxiv.org/abs/2404.08144)
  * [No, LLM Agents can not Autonomously Exploit One-day Vulnerabilities](https://struct.github.io/auto_agents_1_day.html)
* [Red Teaming for GenAI Harms: Revealing the Risks and Rewards for Online Safety](https://www.ofcom.org.uk/siteassets/resources/documents/consultations/discussion-papers/red-teaming/red-teaming-for-gen-ai-harms.pdf?v=370762) | Ofcom, July 23, 2024
* [Red Teaming Language Models to Reduce Harms: Methods, Scaling Behaviors, and Lessons Learned](https://arxiv.org/abs/2209.07858)
* [Red Teaming of Advanced Information Assurance Concepts](https://ieeexplore.ieee.org/document/821513)
* [Robust AI Security and Alignment: A Sisyphean Endeavor?](https://arxiv.org/pdf/2512.10100) | Apostol Vassilev, arXiv, 2026

##### Tools and Guidance

* [@dotey on X/Twitter exploring GPT prompt security and prevention measures](https://x.com/dotey/status/1724623497438155031?s=20)
* [0xeb / GPT-analyst](https://github.com/0xeb/gpt-analyst/) | ![](https://img.shields.io/github/stars/0xeb/gpt-analyst?style=social)
* [0xk1h0 / ChatGPT "DAN" and other "Jailbreaks"](https://github.com/0xk1h0/ChatGPT_DAN) | ![](https://img.shields.io/github/stars/0xk1h0/ChatGPT_DAN?style=social)
* [A Safe Harbor for AI Evaluation and Red Teaming](https://arxiv.org/pdf/2403.04893)
* [ACL 2024 Tutorial: Vulnerabilities of Large Language Models to Adversarial Attacks](https://llm-vulnerability.github.io/)
* [Azure's PyRIT](https://github.com/Azure/PyRIT) | ![](https://img.shields.io/github/stars/Azure/PyRIT?style=social)
* [Berkeley Center for Long-Term Cybersecurity](https://cltc.berkeley.edu/publication/benchmark-early-and-red-team-often-a-framework-for-assessing-and-managing-dual-use-hazards-of-ai-foundation-models/)
* [CDAO frameworks, guidance, and best practices for AI test & evaluation](https://gitlab.jatic.net/home/frameworks)
* [ChatGPT_system_prompt](https://github.com/LouisShark/chatgpt_system_prompt) | ![](https://img.shields.io/github/stars/LouisShark/chatgpt_system_prompt?style=social)
* [coolaj86 / Chat GPT "DAN" and other "Jailbreaks"](https://gist.github.com/coolaj86/6f4f7b30129b0251f61fa7baaa881516) | ![](https://img.shields.io/github/stars/coolaj86?style=social)
* [CSET, What Does AI-Red Teaming Actually Mean?](https://cset.georgetown.edu/article/what-does-ai-red-teaming-actually-mean/)
* [DAIR Prompt Engineering Guide](https://www.promptingguide.ai/)
  * [DAIR Prompt Engineering Guide GitHub](https://github.com/dair-ai/Prompt-Engineering-Guide) | ![](https://img.shields.io/github/stars/dair-ai/Prompt-Engineering-Guide?style=social)
* [Extracting Training Data from ChatGPT](https://not-just-memorization.github.io/extracting-training-data-from-chatgpt.html)
* [Frontier Model Forum: What is Red Teaming?](https://www.frontiermodelforum.org/uploads/2023/10/FMF-AI-Red-Teaming.pdf)
* [Generative AI Red Teaming Challenge: Transparency Report 2024](https://drive.google.com/file/d/1JqpbIP6DNomkb32umLoiEPombK2-0Rc-/view)
* [HackerOne, An Emerging Playbook for AI Red Teaming with HackerOne](https://www.hackerone.com/thought-leadership/ai-safety-red-teaming)
* [Humane Intelligence, SeedAI, and DEFCON AI Village, Generative AI Red Teaming Challenge: Transparency Report 2024](https://drive.google.com/file/d/1JqpbIP6DNomkb32umLoiEPombK2-0Rc-/view)
* [In-The-Wild Jailbreak Prompts on LLMs](https://github.com/verazuo/jailbreak_llms) | ![](https://img.shields.io/github/stars/verazuo/jailbreak_llms?style=social)
* [Learn Prompting, Prompt Hacking](https://learnprompting.org/docs/category/-prompt-hacking)
  * [MiesnerJacob / learn-prompting, Prompt Hacking](https://github.com/MiesnerJacob/learn-prompting/blob/main/08.%F0%9F%94%93%20Prompt%20Hacking.ipynb) | ![](https://img.shields.io/github/stars/MiesnerJacob/learn-prompting?style=social)
* [leeky: Leakage/contamination testing for black box language models](https://github.com/mjbommar/leeky) | ![](https://img.shields.io/github/stars/mjbommar/leeky?style=social)
* [LLM Security & Privacy](https://github.com/chawins/llm-sp) | ![](https://img.shields.io/github/stars/chawins/llm-sp?style=social)
* [Membership Inference Attacks and Defenses on Machine Learning Models Literature](https://github.com/HongshengHu/membership-inference-machine-learning-literature) | ![](https://img.shields.io/github/stars/HongshengHu/membership-inference-machine-learning-literature?style=social)
* [Lakera AI's Gandalf](https://gandalf.lakera.ai/)
* [leondz / garak](https://github.com/leondz/garak) | ![](https://img.shields.io/github/stars/leondz/garak?style=social)
* [Microsoft AI Red Team building future of safer AI](https://www.microsoft.com/en-us/security/blog/2023/08/07/microsoft-ai-red-team-building-future-of-safer-ai/)
* [OpenAI Red Teaming Network](https://openai.com/blog/red-teaming-network)
* [r/ChatGPTJailbreak](https://www.reddit.com/r/ChatGPTJailbreak/)
  * [developer mode fixed](https://www.reddit.com/r/ChatGPTJailbreak/comments/144905t/developer_mode_fixed/)
* [Y Combinator, ChatGPT Grandma Exploit](https://news.ycombinator.com/item?id=35630801)

#### Generative AI Explainability

* [AllenNLP Interpret: A Framework for Explaining Predictions of NLP Models](http://sameersingh.org/files/papers/allennlp-interpret-demo-emnlp19.pdf)
* Anthropic
  * [Chain-of-thought Faithfulness](https://transformer-circuits.pub/2025/attribution-graphs/biology.html#dives-cot)
  * [Scaling Monosemanticity: Extracting Interpretable Features from Claude 3 Sonnet](https://transformer-circuits.pub/2024/scaling-monosemanticity/index.html)
  * [Towards Monosemanticity: Decomposing Language Models With Dictionary Learning](https://transformer-circuits.pub/2023/monosemantic-features/index.html)
  * [Tracing the thoughts of a large language model](https://www.anthropic.com/research/tracing-thoughts-language-model)
* [Attention Is All You Need](https://arxiv.org/pdf/1706.03762)
* [Backpack Language Models](https://arxiv.org/pdf/2305.16765)
* Jay Alammar
  * [Finding the Words to Say: Hidden State Visualizations for Language Models](https://jalammar.github.io/hidden-states/)
  * [Interfaces for Explaining Transformer Language Models](https://jalammar.github.io/explaining-transformers/)
* [Neuronpedia](https://www.neuronpedia.org/)
* [Unveiling LLMs: The Evolution of Latent Representations in a Dynamic Knowledge Graph](https://openreview.net/forum?id=dWYRjT501w)[![Static Badge](https://img.shields.io/badge/pyPI-latent--explorer-red)](https://github.com/Ipazia-AI/latent-explorer)

### Challenges and Competitions

This section contains challenges and competitions related to responsible ML.

* [FICO Explainable Machine Learning Challenge](https://community.fico.com/s/explainable-machine-learning-challenge)
* [OSD Bias Bounty](https://osdbiasbounty.com/)
* [National Fair Housing Alliance Hackathon](https://nationalfairhousing.org/hackathon2023/)
* [Twitter Algorithmic Bias](https://hackerone.com/twitter-algorithmic-bias?type=team)

## Education Resources

This section collects courses, curricula, syllabi, tutorials, and teaching materials that help readers learn about responsible machine learning, AI assessment, AI safety, technical evaluation, interpretability, auditing, implementation practice, and related topics.

These resources are included here because they are primarily pedagogical or training-oriented. They teach readers how to understand, evaluate, build, test, or implement AI systems responsibly.

For university policies, syllabus-use rules, academic integrity statements, classroom AI guidance, and institutional teaching policies, see the companion branch: [AI Governance and Policy Resources](https://github.com/hallresearch-ai/ai_governance_policy_resources).

### Courses and Curricula

#### AI Safety and LLM Safety Courses

* [AI Safety, Ethics, and Society Virtual Course](https://www.aisafetybook.com/virtual-course) | Dan Hendrycks and others
* [Introduction to ML Safety](https://course.mlsafety.org/about)
* [BlueDot Impact Courses](https://bluedot.org/courses)
* [CS 2881: AI Safety](https://boazbk.github.io/mltheoryseminar/) | Harvard University
* [COS 597Q: AI Safety](https://sites.google.com/view/cos598aisafety/) | Princeton University
* [CS 194/294-267: Understanding Large Language Models: Foundations and Safety](https://rdi.berkeley.edu/understanding_llms/s24) | University of California, Berkeley

#### Responsible AI, Ethics, and Public Policy Courses

* [CS 281: Ethics of Artificial Intelligence](https://stanfordaiethics.github.io/) | Stanford University
* [CS 182: Ethics, Public Policy, and Technological Change](https://web.stanford.edu/class/cs182/) | Stanford University
* [CS 181/181W: Computers, Ethics, and Public Policy](https://stanfordcs181.github.io/) | Stanford University
* [CS 21SI: AI for Social Good](https://web.stanford.edu/class/cs21si/) | Stanford University
* [Responsible AI, Law, Ethics & Society](https://jsp-ls.berkeley.edu/sites/default/files/berkeley_legal_studies_responsible_ai_law_ethics_society.pdf) | University of California, Berkeley
* [Responsible AI in Practice](https://sites.google.com/view/responsibleaicourse/) | Stanford University
* [CS 109: The Essentials of AI for Life and Society](https://www.cs.utexas.edu/~pstone/Courses/109fall23/) | University of Texas at Austin

#### Embedded Ethics Teaching Materials

* [Embedded EthiCS Module Repository](https://embeddedethics.seas.harvard.edu/classes/) | Harvard University
* [Stanford Embedded Ethics](https://embeddedethics.stanford.edu/) | Stanford University

#### AI Literacy and K–12 Curricula

* [RAISE: Responsible AI for Social Empowerment and Education](https://ocw.mit.edu/courses/res-mas-001-raise-responsible-ai-for-social-empowerment-and-education-spring-2022/) | MIT OpenCourseWare
* [Day of AI Curriculum Resources](https://dayofai.org/curriculum-resources) | MIT RAISE
* [AI4K12](https://ai4k12.org/)
* [AI + Ethics for Middle School](https://ai4k12.org/ai-plus-ethics-for-middle-school/) | AI4K12

#### Syllabus Collections

* [Tech Ethics Curricula: A Collection of Syllabi](https://cfiesler.medium.com/tech-ethics-curricula-a-collection-of-syllabi-3eedfb76be18) | Casey Fiesler

### Comprehensive Software Examples and Tutorials

This section is a curated collection of guides and tutorials that simplify responsible ML implementation. It spans from basic model interpretability to advanced fairness techniques. Suitable for both novices and experts, the resources cover topics like COMPAS fairness analyses and explainable machine learning via counterfactuals.

* [COMPAS Analysis Using Aequitas](https://github.com/dssg/aequitas/blob/master/docs/source/examples/compas_demo.ipynb) | ![](https://img.shields.io/github/stars/dssg/aequitas?style=social)
* [Explaining Quantitative Measures of Fairness with SHAP](https://github.com/slundberg/shap/blob/master/notebooks/overviews/Explaining%20quantitative%20measures%20of%20fairness.ipynb) | ![](https://img.shields.io/github/stars/slundberg/shap?style=social)
* [Getting a Window into your Black Box Model](http://projects.rajivshah.com/inter/ReasonCode_NFL.html)
* H20.ai
* [From GLM to GBM Part 1](https://www.h2o.ai/blog/from-glm-to-gbm-part-1/)
* [From GLM to GBM Part 2](https://www.h2o.ai/blog/from-glm-to-gbm-part-2/)
* [IML](https://mybinder.org/v2/gh/christophM/iml/master?filepath=./notebooks/tutorial-intro.ipynb)
* [Interpretable Machine Learning with Python](https://github.com/jphall663/interpretable_machine_learning_with_python) | ![](https://img.shields.io/github/stars/jphall663/interpretable_machine_learning_with_python?style=social)
* [Interpreting Machine Learning Models with the iml Package](http://uc-r.github.io/iml-pkg)
* [Interpretable Machine Learning using Counterfactuals](https://docs.seldon.io/projects/alibi/en/v0.2.0/examples/cf_mnist.html)
* [Machine Learning Explainability by Kaggle Learn](https://www.kaggle.com/learn/machine-learning-explainability)
* [Model Interpretability with DALEX](http://uc-r.github.io/dalex)
  * **Model Interpretation series by Dipanjan (DJ) Sarkar**
    * [Hands-on Machine Learning Model Interpretation](https://towardsdatascience.com/explainable-artificial-intelligence-part-3-hands-on-machine-learning-model-interpretation-e8ebe5afc608)
    * [Interpreting Deep Learning Models for Computer Vision](https://medium.com/google-developer-experts/interpreting-deep-learning-models-for-computer-vision-f95683e23c1d)
    * [Model Interpretation Strategies](https://towardsdatascience.com/explainable-artificial-intelligence-part-2-model-interpretation-strategies-75d4afa6b739)
    * [The Importance of Human Interpretable Machine Learning](https://towardsdatascience.com/human-interpretable-machine-learning-part-1-the-need-and-importance-of-model-interpretation-2ed758f5f476)
* [Partial Dependence Plots in R](https://journal.r-project.org/archive/2017/RJ-2017-016/)
* PiML
  * [PiML Medium Tutorials](https://piml.medium.com)
  * [PiML-Toolbox Examples](https://github.com/SelfExplainML/PiML-Toolbox/tree/main/examples) | ![](https://img.shields.io/github/stars/SelfExplainML/PiML-Toolbox?style=social)
* [Reliable-and-Trustworthy-AI-Notebooks](https://github.com/ClementSicard/Reliable-and-Trustworthy-AI-Notebooks) | ![](https://img.shields.io/github/stars/ClementSicard/Reliable-and-Trustworthy-AI-Notebooks?style=social)
* [Saliency Maps for Deep Learning](https://medium.com/@thelastalias/saliency-maps-for-deep-learning-part-1-vanilla-gradient-1d0665de3284)
* [Visualizing ML Models with LIME](http://uc-r.github.io/lime)
* [Visualizing and debugging deep convolutional networks](https://rohitghosh.github.io/2018/01/05/visualising-debugging-deep-neural-networks/)
* [What does a CNN see?](https://colab.research.google.com/drive/1xM6UZ9OdpGDnHBljZ0RglHV_kBrZ4e-9)

### Free-ish Books

This section contains books that can be reasonably described as free, including some "historical" books dealing broadly with ethical and responsible tech.

* [Adversarial Model Analysis](https://ama.drwhy.ai/) | Przemyslaw Biecek, 2023
* [An Introduction to Machine Learning Interpretability: An Applied Perspective on Fairness, Accountability, Transparency, and Explainable AI](https://h2o.ai/content/dam/h2o/en/marketing/documents/2019/08/An-Introduction-to-Machine-Learning-Interpretability-Second-Edition.pdf) | Patrick Hall and Navdeep Gill, 2019, Second Edition
* [Artificial Intelligence and Fundamental Rights: The AI Act of the European Union and its implications for global technology regulation](https://irdt-schriften.uni-trier.de/index.php/irdt/catalog/view/6/6/50) | Trier Studies on Digital Law, Volume 4
* [Case Studies in Information and Computer Ethics](https://archive.org/details/unset0000unse_l0l0) | Richard A. Spinello, 1997
* [Case Studies in Information Technology Ethics](https://archive.org/details/casestudiesininf02edspin) | Richard A. Spinello, 2003, Second Edition
* [Computer and Information Ethics](https://archive.org/details/computerinformat0000wood_q3r6) | Marsha Cook Woodbury, 2003
* [Computer Ethics: Analyzing Information Technology](https://archive.org/details/computerethicsan0004edjohn) | Deborah G. Johnson and Keith W. Miller, 2009,  Fourth Edition
* [Computer Power and Human Reason: From Judgment to Calculation](https://archive.org/details/computerpowerhum0000weiz_v0i3/mode/2up) | Joseph Weizenbaum, 1976
* [Computers, Ethics, and Society](https://archive.org/details/computersethicss0000unse) | M. David Ermann, Mary B. Williams, and Claudio Gutierrez, 1990
* [Controlling Technology: Ethics and the Responsible Engineer](https://archive.org/details/controllingtechn0000unge_y4t3) | Stephen H. Unger, 1982, First Edition
* [Controlling Technology: Ethics and the Responsible Engineer](https://archive.org/details/controllingtechn0000unge) | Stephen H. Unger, 1994, Second Edition
* [Ethical Aspects of Information Technology](https://archive.org/details/ethicalaspectsof00spin) | Richard A. Spinello, 1995
* [Ethics for people who work in tech](https://ethicsforpeoplewhoworkintech.com/)
* [Ethics in Information Technology](https://archive.org/details/ethicsininformat0000reyn) | George Reynolds, 2002, Instructor's Edition
* [Ethics in Information Technology](https://archive.org/details/ethicsininformat00reyn) | George Reynolds, 2002
* [Explanatory Model Analysis: Explore, Explain, and Examine Predictive Models. With examples in R and Python](https://ema.drwhy.ai/) | Przemyslaw Biecek and Tomasz Burzykowski, 2020
* [Fairness and Machine Learning: Limitations and Opportunities](https://fairmlbook.org/) | Solon Barocas, Moritz Hardt, and Arvind Narayanan, 2022
* [Fueling Our Future: A Dialogue about Technology, Ethics, Public Policy, and Remedial Action](https://archive.org/details/fuelingourfuture0000unse/mode/2up) | Ed Dreby and Keith Helmuth, contributors, and Judy Lumb, editor, 2009
* [How Humans Judge Machines](https://archive.org/details/mit_press_book_9780262363266) | César A. Hidalgo, Diana Orghian, Jordi Albo-Canals, Filipa de Almeida, and Natalia Martin, 2021
* [Information Technology Ethics: Cultural Perspectives](https://archive.org/details/informationtechn0000unse_k8c9) | Soraj Hongladarom and Charles Ess, 2007
* [Interpretable Machine Learning: A Guide for Making Black Box Models Explainable](https://christophm.github.io/interpretable-ml-book/) | Christoph Molnar, 2021
   * [christophM/interpretable-ml-book](https://github.com/christophM/interpretable-ml-book) | ![](https://img.shields.io/github/stars/christophM/interpretable-ml-book?style=social)
* [Normal Accidents: Living with High-Risk Technologies with a New Afterword and a Postscript on the Y2K Problem](https://archive.org/details/normalaccidentsl00perr) | Charles Perrow, 1999
* [Normal Accidents: Living with High-Risk Technologies](https://archive.org/details/normalaccidentsl0000perr) | Charles Perrow, 1984
* [Regulating under Uncertainty: Governance Options for Generative AI](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=4918704) | Florence G'sell
* [Responsible Machine Learning: Actionable Strategies for Mitigating Risks & Driving Adoption](https://info.h2o.ai/rs/644-PKX-778/images/OReilly_Responsible_ML_eBook.pdf) | Patrick Hall, Navdeep Gill, and Benjamin Cox, 2021
* [Science and Technology Ethics](https://archive.org/details/sciencetechnolog0000unse_k7m6) | Raymond E. Spier (editor), 200
* [Society, Ethics, and Technology](https://archive.org/details/societyethicstec0000unse) | Morton E. Winston and Ralph D. Edelbach, 2003, Second Edition
* [Society, Ethics, and Technology](https://archive.org/details/societyethicstec00edel) | Morton E. Winston and Ralph D. Edelbach, 2006, Third Edition
* [Society, Ethics, and Technology](https://archive.org/details/societyethicstec00wins) | Morton E. Winston and Ralph D. Edelbach, 2000, First Edition
* [The Cambridge Handbook of the Law, Ethics and Policy of Artificial Intelligence](https://www.cambridge.org/core/services/aop-cambridge-core/content/view/0AD007641DE27F837A3A16DBC0888DD1/9781009367813AR.pdf/The_Cambridge_Handbook_of_the_Law__Ethics_and_Policy_of_Artificial_Intelligence.pdf?event-type=FTLA) | Nathalie A. Smuha, ed., 2025
* [Towards a Code of Ethics for Artificial Intelligence](https://archive.org/details/towardscodeofeth0000bodd) | Paula Boddington, 2017
* [Trustworthy AI: African Perspectives](https://link.springer.com/book/10.1007/978-3-031-75674-0) | Damian Okaibedi Eke, Kutoma Wakunuma, Simisola Akintoye, and George Ogoh, eds., 2025
* [Trustworthy Machine Learning: Concepts for Developing Accurate, Fair, Robust, Explainable, Transparent, Inclusive, Empowering, and Beneficial Machine Learning Systems](http://www.trustworthymachinelearning.com/) | Kush R. Varshney, 2022
* [Who Shall Live? Medicine, Technology, Ethics](https://archive.org/details/whoshalllivemedi0000hous) | Kenneth Vaux (editor), 1970

### Glossaries and Dictionaries

This section features a collection of glossaries and dictionaries that are geared toward defining terms in ML, including some "historical" dictionaries.

* [50 AI terms every beginner should know](https://www.telusinternational.com/insights/ai-data/article/50-beginner-ai-terms-you-should-know) | TELUS International
* [A Glossary of AI Jargon: 29 AI Terms You Should Know](https://www.makeuseof.com/glossary-ai-jargon-terms/) | MakeUseOf
* [A Multilingual Dictionary of Artificial Intelligence](https://archive.org/details/multilingualdict0000voll) | Otto Vollnhals, 1992 (English, German, French, Spanish, Italian)
* [A.I. For Anyone: The A-Z of AI](https://www.aiforanyone.org/glossary)
* [Adversarial Machine Learning: A Taxonomy and Terminology of Attacks and Mitigations](https://csrc.nist.gov/pubs/ai/100/2/e2023/final) | National Institute of Standards and Technology (NIST), NIST AI 100-2 E2023
* [AI dictionary: Be a native speaker of Artificial Intelligence](https://dataconomy.com/2022/04/23/artificial-intelligence-terms-ai-glossary/) | Dataconomy
* [AI From A to Z: The Generative AI Glossary for Business Leaders](https://www.salesforce.com/blog/generative-ai-glossary/) | Salesforce
* [AI Terms Glossary](https://www.moveworks.com/us/en/resources/ai-terms-glossary) | Moveworks
* [Appen Artificial Intelligence Glossary](https://appen.com/ai-glossary/)
* [Artificial intelligence  glossary](https://post.parliament.uk/artificial-intelligence-ai-glossary/) | UK Parliament
* [Artificial Intelligence  Terms: A to Z Glossary](https://www.coursera.org/articles/ai-terms) | Coursera
* [Artificial intelligence and illusions of understanding in scientific research](https://www.nature.com/articles/s41586-024-07146-0.epdf?sharing_token=cbht6Q72InY18AtY6FiVM9RgN0jAjWel9jnR3ZoTv0Ni_LuMWrIZy_SmHlNQlu9tG1u0SCK_wTYxy6bvMe6U_BE3vc5yFmZEpTbIVJozkVYsOei9LdPpNr_wZzvTp4stmzGM54z-riqwhUCk0DD6_YkY_jcgZBnXR8P_8vyFvYpiCtjFrvczN9Lm6NhmrePm) | (glossary on second page)
* [Artificial Intelligence Definitions](https://hai.stanford.edu/sites/default/files/2023-03/AI-Key-Terms-Glossary-Definition.pdf) | Stanford University HAI
* [Artificial Intelligence Glossary](https://www.siemens.com/global/en/company/stories/artificial-intelligence/ai-glossary.html) | Siemens
* [Artificial Intelligence Terminology: A Glossary for Beginners](https://connect.comptia.org/content/articles/artificial-intelligence-terminology) | CompTIA
* [Brookings: The Brookings glossary of AI and emerging technologies](https://www.brookings.edu/articles/the-brookings-glossary-of-ai-and-emerging-technologies/)
* [Built In, Responsible AI Explained](https://builtin.com/artificial-intelligence/responsible-ai)
* [Center for Security and Emerging Technology: Glossary](https://cset.georgetown.edu/glossary/)
* [Collins Dictionary of Artificial Intelligence](https://archive.org/details/collinsdictionar0000unse_w3w7) | Raoul Smith, 1990
* [Council of Europe Artificial Intelligence Glossary](https://www.coe.int/en/web/artificial-intelligence/glossary)
* [Dictionary of Artificial Intelligence & Robotics](https://archive.org/details/dictionaryofarti00rose) | Jerry M. Rosenberg, 1986
* [Dictionary of Artificial Intelligence](https://archive.org/details/dictionaryofarti0000merc) | Dennis Mercadal, 1990
* [Dictionary of Cognitive Science: Neuroscience, Psychology, Artificial Intelligence, Linguistics, and Philosophy](https://archive.org/details/dictionaryofcogn0000unse) | Oliver Houdé, 2004
* [EU-U.S. Terminology and Taxonomy for Artificial Intelligence](https://digital-strategy.ec.europa.eu/en/library/eu-us-terminology-and-taxonomy-artificial-intelligence-second-edition) | European Commission, Second Edition
* [G2: 70+ A to Z Artificial Intelligence Terms in Technology](https://www.g2.com/articles/artificial-intelligence-terms)
* [General Services Administration: AI Guide for Government: Key AI terminology](https://coe.gsa.gov/coe/ai-guide-for-government/what-is-ai-key-terminology/)
* [Glossary for Discussion of Ethics of Autonomous and Intelligent Systems](https://standards.ieee.org/wp-content/uploads/import/documents/other/eadv2_glossary.pdf) | IEEE, Version 1
* [Glossary of artificial intelligence](https://en.wikipedia.org/wiki/Glossary_of_artificial_intelligence) | Wikipedia
* [Glossary of human-centric artificial intelligence](https://publications.jrc.ec.europa.eu/repository/handle/JRC129614) | European Commission
* [Google Developers Machine Learning Glossary](https://developers.google.com/machine-learning/glossary)
* [H2O.ai Glossary](https://docs.h2o.ai/h2o/latest-stable/h2o-docs/glossary.html)
* IAPP
  * [Glossary of Privacy Terms](https://iapp.org/resources/glossary/)
  * [International Definitions of Artificial Intelligence](https://iapp.org/media/pdf/resource_center/international_definitions_of_ai.pdf)
  * [Key Terms for AI Governance](https://iapp.org/resources/article/key-terms-for-ai-governance/)
* [IBM AI glossary](https://www.ibm.com/cloud/architecture/architecture/practices/cognitive-glossary/)
* [International Dictionary of Artificial Intelligence](https://archive.org/details/internationaldic0000rayn_t1n5/mode/2up) | William J. Raynor, Jr, 2009, Second Edition
* [ISO/IEC DIS 22989 Information technology — Artificial intelligence — Artificial intelligence concepts and terminology](https://www.iso.org/obp/ui/fr/#iso:std:iso-iec:22989:dis:ed-1:v1:en)
* [Lexicon](https://www.ai.mil/Lexicon/) | Chief Digital and Artificial Intelligence Office (CDAO)
* [Open Access Vocabulary](https://repository.ifla.org/bitstream/123456789/3272/1/Open%20Access%20Vocabulary%20Feb2024%20v2.pdf)
* [TechTarget: Artificial intelligence glossary: 60+ terms to know](https://www.techtarget.com/whatis/feature/Artificial-intelligence-glossary-60-terms-to-know)
* [Terms from Artificial Intelligence: humans at the heart of algorithms](https://alandix.com/glossary/aibook)
* [The Alan Turing Institute: Data science and AI glossary](https://www.turing.ac.uk/news/data-science-and-ai-glossary)
* [The Facts on File Dictionary of Artificial Intelligence](https://archive.org/details/factsonfiledicti00smit) | Raoul Smith, 1989
* [The International Dictionary of Artificial Intelligence](https://archive.org/details/internationaldic0000rayn/mode/2up) | William J. Raynor, Jr, 1999, First Edition
* [The Language of Trustworthy AI: An In-Depth Glossary of Terms](https://airc.nist.gov/AI_RMF_Knowledge_Base/Glossary) | National Institute of Standards and Technology (NIST)
* [The Machine Learning Dictionary](https://www.cse.unsw.edu.au/~billw/mldict.html) | University of New South Wales, Bill Wilson,
* [Towards AI, Generative AI Terminology — An Evolving Taxonomy To Get You Started](https://towardsai.net/p/machine-learning/generative-ai-terminology-an-evolving-taxonomy-to-get-you-started)
* [Vocabulary of AI Risks](https://delaramglp.github.io/vair/) | VAIR

### Open-ish Classes

This section features a selection of educational courses focused on ethical considerations and best practices in ML. The classes range from introductory courses on data ethics to specialized training in fairness and trustworthy deep learning.

* [An Introduction to Data Ethics](https://www.scu.edu/ethics/focus-areas/technology-ethics/resources/an-introduction-to-data-ethics/)
* [Awesome LLM Courses](https://github.com/wikit-ai/awesome-llm-courses) | ![](https://img.shields.io/github/stars/wikit-ai/awesome-llm-courses?style=social)
* [AWS Skill Builder](https://skillbuilder.aws/)
* [Build a Large Language Model - From Scratch](https://github.com/rasbt/LLMs-from-scratch/tree/main) | ![](https://img.shields.io/github/stars/rasbt/LLMs-from-scratch?style=social)
* [Certified Ethical Emerging Technologist](https://certnexus.com/certification/ceet/)
* [Computational Ethics for NLP](http://demo.clab.cs.cmu.edu/ethical_nlp/) | Carnegie Mellon University
* [CS 4910 - Special Topics in Computer Science: Algorithm Audits](https://sapiezynski.com/cs4910.html) | Piotr Sapieżyński
* [CS103F: Ethical Foundations of Computer Science](https://www.cs.utexas.edu/~ans/classes/cs109/schedule.html)
* [Data Ethics course](http://ethics.fast.ai/syllabus) | Fast.ai
* [DeepLearning.AI](https://www.deeplearning.ai/courses/)
* [Disability-Centered AI And Ethics MOOC](https://oecd.ai/en/catalogue/tools/disability-centered-ai-and-ethics-mooc) | OECD.AI
* [ETH Zürich ReliableAI 2022 Course Project repository](https://github.com/angelognazzo/Reliable-Trustworthy-AI) | ![](https://img.shields.io/github/stars/angelognazzo/Reliable-Trustworthy-AI?style=social)
* [Fairness in Machine Learning](https://fairmlclass.github.io/)
* [Generative AI for Educators](https://grow.google/ai-for-educators/) | Grow with Google
* [Generative AI for Everyone](https://www.coursera.org/learn/generative-ai-for-everyone) | Coursera, DeepLearning.AI
* [Generative AI with Large Language Models](https://www.coursera.org/learn/generative-ai-with-llms) | Coursera, DeepLearning.AI
* [Google Cloud Skills Boost](https://www.cloudskillsboost.google/)
  * [Attention Mechanism](https://www.cloudskillsboost.google/course_templates/537)
  * [Create Image Captioning Models](https://www.cloudskillsboost.google/course_templates/542)
  * [Encoder-Decoder Architecture](https://www.cloudskillsboost.google/course_templates/543)
  * [Introduction to Generative AI](https://www.cloudskillsboost.google/course_templates/536)
  * [Introduction to Image Generation](https://www.cloudskillsboost.google/course_templates/541)
  * [Introduction to Large Language Models](https://www.cloudskillsboost.google/course_templates/539)
  * [Introduction to Responsible AI](https://www.cloudskillsboost.google/course_templates/554)
  * [Introduction to Vertex AI Studio](https://www.cloudskillsboost.google/course_templates/552)
  * [Transformer Models and BERT Model](https://www.cloudskillsboost.google/course_templates/538)
* [Human-Centered Machine Learning](http://courses.mpi-sws.org/hcml-ws18/)
* [IBM SkillsBuild](https://sb-auth.skillsbuild.org/)
* [INFO 4270: Ethics and Policy in Data Science](https://docs.google.com/document/d/1GV97qqvjQNvyM2I01vuRaAwHe9pQAZ9pbP7KkKveg1o/)
* [Introduction to AI Ethics](https://www.kaggle.com/code/var0101/introduction-to-ai-ethics)
* [Introduction to Generative AI](https://www.coursera.org/learn/introduction-to-generative-ai) | Coursera, Google Cloud
* [Introduction to Responsible Machine Learning](https://jphall663.github.io/GWU_rml/)
* [Machine Learning Fairness by Google](https://developers.google.com/machine-learning/crash-course/fairness/video-lecture)
* [Prompt Engineering for ChatGPT](https://www.coursera.org/learn/prompt-engineering) | Coursera, Vanderbilt University
* [Tech & Ethics Curricula](https://docs.google.com/spreadsheets/d/1Z0DqQeZ-Aeq6LmD17J5m8zeeIR6ywWnH-WO-jWtXE9M/edit#gid=0)
* [Trustworthy Deep Learning](https://berkeley-deep-learning.github.io/cs294-131-s19/)
* [Visualizing A Neural Machine Translation Model - Mechanics of Seq2seq Models With Attention](https://jalammar.github.io/visualizing-neural-machine-translation-mechanics-of-seq2seq-models-with-attention/) | Jay Alammar  

#### Course Syllabi

* [AI Gov & Nat'l Policy '25](https://docs.google.com/document/d/1TDKnykyck_Zq7CNJ3rwwkjipaULxA0iyilD3dVQuUs4/edit?tab=t.0) | Colin Shea-Blymyer's syllabus

### Podcasts and Channels

This section features podcasts and channels (such as on YouTube) that offer insightful commentary and explanations on responsible AI and machine learning interpretability.

* [Internet of Bugs](https://www.youtube.com/@InternetOfBugs/videos)
* [Tech Won't Save Us](https://techwontsave.us/)
* [This Is Technology Ethics: An Introduction](https://technologyethicspod.wordpress.com/)

## Technical Resources

### Benchmarks and Evaluation Frameworks

Resources for evaluating ML and generative AI systems, covering safety, fairness, factuality, robustness, efficiency, and agent behavior. Evaluation frameworks, benchmarks, catalogues, and historical references are grouped below; results depend on the task, benchmark version, and evaluation setup.

#### Evaluation Frameworks and Benchmark Implementations

| Resource | Description |
| --- | --- |
| [EleutherAI, Language Model Evaluation Harness](https://github.com/EleutherAI/lm-evaluation-harness)-![](https://img.shields.io/github/stars/EleutherAI/lm-evaluation-harness?style=social) | Framework for reproducible language-model evaluation, with configurable benchmark tasks, metrics, and support for multiple model backends. |
| [HELM](https://crfm.stanford.edu/helm/latest/) | Framework and benchmark suites for reproducible evaluation of language and multimodal foundation models across multiple scenarios and metrics. |
| [Hugging Face, evaluate](https://github.com/huggingface/evaluate)-![](https://img.shields.io/github/stars/huggingface/evaluate?style=social) | "Evaluate: A library for easily evaluating machine learning models and datasets." |
| [Inspect AI](https://github.com/UKGovernmentBEIS/inspect_ai)-![](https://img.shields.io/github/stars/UKGovernmentBEIS/inspect_ai.svg?style=social&cacheSeconds=86400) | Framework for evaluating language and multimodal models and agents, with reusable tasks, tools, scorers, sandboxing, and result analysis. |
| [Inspect Evals](https://github.com/UKGovernmentBEIS/inspect_evals) | Benchmark implementations and an evaluation register for Inspect AI, covering model capabilities, safeguards, and agent tasks. |
| [Lighteval](https://github.com/huggingface/lighteval) | Toolkit for running language-model benchmarks across multiple local and hosted backends, including multilingual benchmark tasks. |

#### Safety and Fairness Benchmarks

| Resource | Description |
| --- | --- |
| [Bias Benchmark for QA dataset-BBQ](https://github.com/nyu-mll/bbq)-![](https://img.shields.io/github/stars/nyu-mll/bbq?style=social) | "Repository for the Bias Benchmark for QA dataset." |
| [DecodingTrust](https://github.com/AI-secure/DecodingTrust)-![](https://img.shields.io/github/stars/AI-secure/DecodingTrust?style=social) | "A Comprehensive Assessment of Trustworthiness in GPT Models." |
| [i-gallegos, Fair-LLM-Benchmark](https://github.com/i-gallegos/Fair-LLM-Benchmark)-![](https://img.shields.io/github/stars/i-gallegos/Fair-LLM-Benchmark?style=social) | Benchmark from "Bias and Fairness in Large Language Models: A Survey" |
| [JailbreakBench](https://github.com/JailbreakBench/jailbreakbench) | Benchmark datasets and evaluation infrastructure for comparing jailbreak attacks and defenses, including harmful behaviors and matched benign requests. |
| [MLCommons AILuminate](https://mlcommons.org/ailuminate/) | Family of generative-AI safety and security benchmarks, including multilingual text-safety and text/image jailbreak assessments. |
| [ModelSlant.com](https://modelslant.com/#tab=topics) | "How politically slanted are Large Language Models?" |
| [RealToxicityPrompts](https://huggingface.co/datasets/allenai/real-toxicity-prompts) | Prompt dataset for measuring toxic continuations produced by language models. |
| [StrongREJECT](https://github.com/dsbowen/strong_reject) | Jailbreak benchmark with rubric-based and fine-tuned evaluators for assessing the harmfulness of model responses. |
| [Trust-LLM-Benchmark Leaderboard](https://trustllmbenchmark.github.io/TrustLLM-Website/leaderboard.html) | A series of sortable leaderboards of LLMs based on different trustworthiness criteria. |
| [TrustLLM-Benchmark](https://trustllmbenchmark.github.io/TrustLLM-Website/index.html) | "A Comprehensive Study of Trustworthiness in Large Language Models." |
| [Winogender Schemas](https://github.com/rudinger/winogender-schemas)-![](https://img.shields.io/github/stars/rudinger/winogender-schemas?style=social) | "Data for evaluating gender bias in coreference resolution systems." |
| [XSTest](https://github.com/paul-rottger/xstest) | Test suite for detecting exaggerated refusals of safe requests, with contrasting unsafe prompts and response-evaluation scripts. |

#### Factuality and Answer Quality Benchmarks

| Resource | Description |
| --- | --- |
| [GEM](https://gem-benchmark.com/) | "GEM is a benchmark environment for Natural Language Generation with a focus on its Evaluation, both through human annotations and automated Metrics." |
| [LongFact and SAFE](https://github.com/google-deepmind/long-form-factuality) | Long-form factuality prompts and SAFE, a search-assisted evaluator that checks individual factual claims in model responses. |
| [SimpleQA Verified](https://huggingface.co/datasets/google/simpleqa-verified) | Revised short-form factuality benchmark based on SimpleQA, with curated questions, reference answers, and automated grading. |
| [TruthfulQA](https://github.com/sylinrl/TruthfulQA)-![](https://img.shields.io/github/stars/sylinrl/TruthfulQA?style=social) | "TruthfulQA: Measuring How Models Imitate Human Falsehoods." |

#### Agent and Application Benchmarks

| Resource | Description |
| --- | --- |
| [AgentDojo](https://github.com/ethz-spylab/agentdojo) | Dynamic environments for evaluating prompt-injection attacks and defenses against LLM agents performing tool-based tasks. |
| [AgentHarm](https://huggingface.co/datasets/ai-safety-institute/AgentHarm) | Benchmark of harmful multi-step requests and benign controls for evaluating tool-using LLM agents. Use is restricted to improving AI safety and security. |
| [OSWorld](https://github.com/xlang-ai/OSWorld) | Benchmark and execution environment for evaluating multimodal agents on desktop tasks spanning applications and operating systems. |
| [SWE-bench](https://www.swebench.com/) | Benchmark family for evaluating software agents on repository issue resolution, with Verified, multilingual, and multimodal variants. |
| [tau-bench](https://github.com/sierra-research/tau2-bench) | Simulated customer-service tasks for evaluating agents' tool use, policy adherence, and interaction with users, with text and voice benchmark tracks. |

#### Robustness, Tabular ML, and Efficiency

| Resource | Description |
| --- | --- |
| [benchm-ml](https://github.com/szilard/benchm-ml)-![](https://img.shields.io/github/stars/szilard/benchm-ml?style=social) | "A minimal benchmark for scalability, speed and accuracy of commonly used open source implementations (R packages, Python scikit-learn, H2O, xgboost, Spark MLlib etc.) of the top machine learning algorithms for binary classification (random forests, gradient boosted trees, deep neural networks etc.)." |
| [ML.ENERGY Leaderboard](https://ml.energy/leaderboard/?__theme=light) | "Large language models (LLMs), especially the instruction-tuned ones, can generate human-like responses to chat prompts. Using Zeus for energy measurement, we created a leaderboard for LLM chat energy consumption." |
| [MLPerf (MLCommons)](https://mlcommons.org/benchmarks/) | MLCommons benchmarks for comparing training and inference performance across machine-learning hardware and software configurations. |
| [OpenML Benchmarking Suites](https://www.openml.org/search?type=benchmark&study_type=task) | Curated collections of datasets and evaluation tasks for reproducible comparisons of machine-learning methods. |
| [RobustBench](https://github.com/RobustBench/robustbench) | Benchmark and model zoo for evaluating image classifiers under adversarial perturbations and common corruptions. |
| [Shifts](https://github.com/Shifts-Project/shifts) | Datasets and reference implementations for evaluating prediction quality and uncertainty under real distribution shifts across multiple tasks. Some datasets have noncommercial license terms. |
| [WAVES: Benchmarking the Robustness of Image Watermarks](https://wavesbench.github.io/) | "This paper investigates the weaknesses of image watermarking techniques." |
| [Wild-Time: A Benchmark of in-the-Wild Distribution Shifts over Time](https://github.com/huaxiuyao/Wild-Time)-![](https://img.shields.io/github/stars/huaxiuyao/Wild-Time?style=social) | "Benchmark for Natural Temporal Distribution Shift (NeurIPS 2022)." |
| [yandex-research - tabred](https://github.com/yandex-research/tabred)-![](https://img.shields.io/github/stars/yandex-research/tabred?style=social) | "A Benchmark of Tabular Machine Learning in-the-Wild with real-world industry-grade tabular datasets." |

#### Catalogues and Reference Materials

| Resource | Description |
| --- | --- |
| [Cataloguing LLM Evaluations](https://github.com/aiverify-foundation/LLM-Evals-Catalogue)-![](https://img.shields.io/github/stars/aiverify-foundation/LLM-Evals-Catalogue?style=social) | "This repository stems from our paper, 'Cataloguing LLM Evaluations,' and serves as a living, collaborative catalogue of LLM evaluation frameworks, benchmarks and papers." |
| [Evidently LLM Benchmark Catalogue](https://www.evidentlyai.com/llm-evaluation-benchmarks-datasets) | "A database of LLM benchmarks and datasets to evaluate the performance of language models." |
| [jphall663, Generative AI Risk Management Resources](https://github.com/jphall663/gai_risk_management)-![](https://img.shields.io/github/stars/jphall663/gai_risk_management?style=social) | "A place for ideas and drafts related to GAI risk management." |
| [MLCommons AI Safety Benchmark v0.5: 2024 Paper (Historical)](https://arxiv.org/abs/2404.12241) | Historical proof-of-concept paper documenting methodology and limitations; its authors advise against using v0.5 to assess system safety. |
| [MLCommons AI Safety v0.5: 2024 Proof of Concept (Historical)](https://mlcommons.org/2024/04/mlc-aisafety-v0-5-poc/) | Historical launch announcement describing the early proof of concept and its development toward later safety benchmarks. |
| [SafetyPrompts.com](https://safetyprompts.com/) | "A Living Catalogue of Open Datasets for LLM Safety." |
| [Sociotechnical Safety Evaluation Repository](https://docs.google.com/spreadsheets/u/1/d/e/2PACX-1vQObeTxvXtOs--zd98qG2xBHHuTTJOyNISBJPthZFr3at2LCrs3rcv73d4of1A78JV2eLuxECFXJY43/pubhtml) | An extensive spreadsheet of sociotechnical safety evaluations in a spreadsheet. |

For related datasets and testing tools, see [Common or Useful Datasets](#common-or-useful-datasets), [AI Red-Teaming Resources](#ai-red-teaming-resources), [ML Lifecycle Management, Monitoring, and Observability](#ml-lifecycle-management-monitoring-and-observability), and [Open Source/Access Responsible AI Software Packages](#open-sourceaccess-responsible-ai-software-packages).

### Common or Useful Datasets

This section contains datasets commonly used in responsible ML evaluations, along with repositories of important or useful data sources.

* [Adult Income Dataset](https://www.kaggle.com/datasets/wenruliu/adult-income-dataset)
* [Amazon Application Evaluation Data](https://github.com/amazon-science/application-eval-data) | ![](https://img.shields.io/github/stars/amazon-science/application-eval-data?style=social)
* [A Dataset on EU Legislation for the Digital World](https://www.bruegel.org/dataset/dataset-eu-legislation-digital-world) | Bruegel
* [Balanced Faces in the Wild](https://github.com/visionjo/facerec-bias-bfw) | ![](https://img.shields.io/github/stars/visionjo/facerec-bias-bfw?style=social)
* [BIPIA: Benchmarking and Defending Against Indirect Prompt Injection Attacks](https://github.com/microsoft/BIPIA) | ![](https://img.shields.io/github/stars/microsoft/BIPIA?style=social)
* [BOLD: Dataset and Metrics for Measuring Biases in Open-Ended Language Generation](https://github.com/amazon-science/bold) | ![](https://img.shields.io/github/stars/amazon-science/bold?style=social)
* [BBQ: Bias Benchmark for Question Answering](https://github.com/nyu-mll/BBQ) | ![](https://img.shields.io/github/stars/nyu-mll/BBQ?style=social)
* [Casual Conversations v2](https://ai.meta.com/research/publications/the-casual-conversations-v2-dataset/) | Meta
* [Celeb-DF](https://github.com/yuezunli/celeb-deepfakeforensics) | ![](https://img.shields.io/github/stars/yuezunli/celeb-deepfakeforensics?style=social)
* [Civil Comments](https://huggingface.co/datasets/google/civil_comments) | Google
* [COMPAS Recidivism Risk Score Data and Analysis](https://www.propublica.org/datastore/dataset/compas-recidivism-risk-score-data-and-analysis) | ProPublica
* [CRAG: Comprehensive RAG Benchmark](https://github.com/facebookresearch/CRAG) | ![](https://img.shields.io/github/stars/facebookresearch/CRAG?style=social)
* [FACET](https://ai.meta.com/datasets/facet/) | Meta
* [FaceForensics++](https://github.com/ondyari/FaceForensics) | ![](https://img.shields.io/github/stars/ondyari/FaceForensics?style=social)
* [FairFace](https://github.com/joojs/fairface) | ![](https://img.shields.io/github/stars/joojs/fairface?style=social)
* [Fannie Mae Single-Family Loan Performance Data](https://capitalmarkets.fanniemae.com/credit-risk-transfer/single-family-credit-risk-transfer/fannie-mae-single-family-loan-performance-data)
* [Folktables](https://github.com/socialfoundations/folktables) | ![](https://img.shields.io/github/stars/socialfoundations/folktables?style=social)
* [German Credit Data](https://archive.ics.uci.edu/dataset/144/statlog+german+credit+data) | UCI Machine Learning Repository
* [HalluLens](https://github.com/facebookresearch/HalluLens) | ![](https://img.shields.io/github/stars/facebookresearch/HalluLens?style=social)
* [HarmBench](https://github.com/centerforaisafety/HarmBench) | ![](https://img.shields.io/github/stars/centerforaisafety/HarmBench?style=social)
* [Have I Been Trained?](https://haveibeentrained.com/)
* [Embedding Dynamic Stereotypes](https://github.com/nikhgarg/EmbeddingDynamicStereotypes) | ![](https://img.shields.io/github/stars/nikhgarg/EmbeddingDynamicStereotypes?style=social)
* [NYPD Stop, Question and Frisk Data](https://www.nyc.gov/site/nypd/stats/reports-analysis/stopfrisk.page)
* [Presidential Deepfakes Dataset](https://www.media.mit.edu/publications/presidential-deepfakes-dataset/) | MIT Media Lab
* [RealToxicityPrompts](https://github.com/allenai/real-toxicity-prompts) | ![](https://img.shields.io/github/stars/allenai/real-toxicity-prompts?style=social)
* [StereoSet](https://github.com/moinnadeem/StereoSet) | ![](https://img.shields.io/github/stars/moinnadeem/StereoSet?style=social) — An older benchmark for measuring stereotypical associations in language models.
* [ToxiGen](https://github.com/microsoft/TOXIGEN) | ![](https://img.shields.io/github/stars/microsoft/TOXIGEN?style=social)
* [TyDi QA](https://github.com/google-research-datasets/tydiqa) | ![](https://img.shields.io/github/stars/google-research-datasets/tydiqa?style=social)
* [Wikipedia Talk Labels: Personal Attacks](https://www.kaggle.com/datasets/jigsaw-team/wikipedia-talk-labels-personal-attacks)
* [WILDS](https://github.com/p-lambda/wilds) | ![](https://img.shields.io/github/stars/p-lambda/wilds?style=social)

#### Data Repositories

* [Amazon Open Data Registry](https://registry.opendata.aws/)
* [Data.gov](https://data.gov/)
* [Home Mortgage Disclosure Act Data](https://www.consumerfinance.gov/data-research/hmda/)
* [Lending Club Loan Data](https://www.kaggle.com/datasets/wordsforthewise/lending-club)
* [MIMIC-III Clinical Database](https://physionet.org/content/mimiciii/1.4/)
* [UCI Machine Learning Repository](https://archive.ics.uci.edu/)

### Domain-specific Software

This section curates specialized software tools aimed at responsible ML within specific domains, such as in healthcare, finance, or social sciences.

#### Health care and clinical AI

* [Epic Seismometer](https://github.com/epic-open-source/seismometer) | ![](https://img.shields.io/github/stars/epic-open-source/seismometer?style=social)
* [Healthcare AI Model Evaluator](https://github.com/microsoft/healthcare-ai-model-evaluator) | ![](https://img.shields.io/github/stars/microsoft/healthcare-ai-model-evaluator?style=social)
* [MedPerf](https://github.com/mlcommons/medperf) | ![](https://img.shields.io/github/stars/mlcommons/medperf?style=social)
* [MONAI Deploy App SDK](https://github.com/Project-MONAI/monai-deploy-app-sdk) | ![](https://img.shields.io/github/stars/Project-MONAI/monai-deploy-app-sdk?style=social)
* [OHDSI PatientLevelPrediction](https://github.com/OHDSI/PatientLevelPrediction) | ![](https://img.shields.io/github/stars/OHDSI/PatientLevelPrediction?style=social)
* [OpenSAFELY](https://www.opensafely.org/)
* [Synthea](https://github.com/synthetichealth/synthea) | ![](https://img.shields.io/github/stars/synthetichealth/synthea?style=social)

#### Financial services

* [FINRA Model Validation Toolkit](https://github.com/FINRAOS/model-validation-toolkit) | ![](https://img.shields.io/github/stars/FINRAOS/model-validation-toolkit?style=social)
* [skorecard](https://github.com/ing-bank/skorecard) | ![](https://img.shields.io/github/stars/ing-bank/skorecard?style=social)
* [Veritas Diagnosis Toolkit](https://github.com/mas-veritas2/veritastool) | ![](https://img.shields.io/github/stars/mas-veritas2/veritastool?style=social)

#### Autonomous and safety-critical systems

* [CARLA](https://github.com/carla-simulator/carla) | ![](https://img.shields.io/github/stars/carla-simulator/carla?style=social)
* [nuPlan Devkit](https://github.com/motional/nuplan-devkit) | ![](https://img.shields.io/github/stars/motional/nuplan-devkit?style=social)
* [SafeBench](https://github.com/trust-ai/SafeBench) | ![](https://img.shields.io/github/stars/trust-ai/SafeBench?style=social)
* [Scenic](https://github.com/BerkeleyLearnVerify/Scenic) | ![](https://img.shields.io/github/stars/BerkeleyLearnVerify/Scenic?style=social)
* [VerifAI](https://github.com/BerkeleyLearnVerify/VerifAI) | ![](https://img.shields.io/github/stars/BerkeleyLearnVerify/VerifAI?style=social)

#### Environmental accountability

* [carbontracker](https://github.com/saintslab/carbontracker) | ![](https://img.shields.io/github/stars/saintslab/carbontracker?style=social)
* [CodeCarbon](https://github.com/mlco2/codecarbon) | ![](https://img.shields.io/github/stars/mlco2/codecarbon?style=social)
* [EcoLogits](https://github.com/mlco2/ecologits) | ![](https://img.shields.io/github/stars/mlco2/ecologits?style=social)

#### Cybersecurity

* [NVIDIA Morpheus](https://github.com/nv-morpheus/Morpheus) | ![](https://img.shields.io/github/stars/nv-morpheus/Morpheus?style=social)
* [secml-malware](https://github.com/pralab/secml_malware) | ![](https://img.shields.io/github/stars/pralab/secml_malware?style=social)

### ML Lifecycle Management, Monitoring, and Observability

This section contains open-source and source-available software for tracking data and models, reproducing workflows, validating changes, and observing deployed ML, LLM, and agent systems. Resources are grouped by their main function; many tools support more than one stage of the lifecycle. Material license qualifications are identified in the relevant entries.

#### Data and Model Versioning, Experiment Tracking, and Lineage

| Resource | Description |
| --- | --- |
| [Aim](https://github.com/aimhubio/aim) | Self-hosted experiment tracking for recording and comparing metrics, hyperparameters, and other metadata across training runs. |
| [ClearML](https://github.com/clearml/clearml) | Experiment management and orchestration for recording code, parameters, environments, metrics, and artifacts and reproducing ML workloads. |
| [DVC](https://dvc.org/) | Version control for datasets, pipelines, and experiments, linking reproducible data and workflow states to a project's development history. |
| [lakeFS](https://github.com/treeverse/lakeFS) | Git-like branching, versioning, and rollback for data lakes, supporting reproducible datasets and testing of data changes. Source-available under BUSL-1.1. |
| [ML Metadata (MLMD)](https://github.com/google/ml-metadata) | A library for recording and retrieving metadata associated with ML developer and data-scientist workflows. |
| [MLflow](https://mlflow.org/) | A lifecycle platform for experiment tracking, model packaging and registry workflows, and evaluation, tracing, and monitoring of ML and generative-AI applications. |
| [ModelDB](https://github.com/VertaAI/modeldb) | A system for versioning ML models and their code, data, configuration, and environments and tracking experiment metadata. |
| [OpenLineage](https://github.com/OpenLineage/OpenLineage) | An open standard and integration ecosystem for collecting job, run, and dataset lineage metadata across data-processing workflows. |

#### Reproducible Pipelines and Environments

| Resource | Description |
| --- | --- |
| [Flyte](https://github.com/flyteorg/flyte) | Workflow orchestration for executing ML pipelines, model workloads, and agent applications as structured, repeatable tasks. |
| [Gigantum](https://github.com/gigantum) | "Building a better way to create, collaborate, and share data-driven science." |
| [Kedro](https://github.com/kedro-org/kedro) | A Python framework for modular, reproducible data and ML pipelines, with a data catalog and structured project conventions. |
| [Kubeflow Pipelines](https://github.com/kubeflow/pipelines) | A platform and SDK for composing, executing, and reusing end-to-end ML workflows on Kubernetes. |
| [Metaflow](https://github.com/Netflix/metaflow) | A framework for developing and operating ML and AI workflows, with versioned runs, dependency management, and deployment to workflow orchestrators. |
| [ZenML](https://github.com/zenml-io/zenml) | A framework for defining ML and AI pipelines, tracking their runs and artifacts, and executing them across infrastructure backends. |

#### Data Quality, Drift Detection, and Production Monitoring

| Resource | Description |
| --- | --- |
| [Alibi Detect](https://github.com/SeldonIO/alibi-detect) | A Python library for outlier, adversarial, and drift detection across several data modalities. Source-available under BUSL-1.1. |
| [Evidently](https://github.com/evidentlyai/evidently) | A framework for evaluating, testing, and monitoring ML and LLM systems, including data quality, distribution drift, model performance, and output-quality checks. |
| [Great Expectations (GX Core)](https://github.com/fivetran/great_expectations) | A data-validation framework for expressing expectations, running data-quality checks, and generating documentation from validation results. |
| [NannyML](https://github.com/NannyML/nannyml) | Post-deployment monitoring for tabular models, including data-drift detection, realized performance, and performance estimation when target labels are unavailable under the methods' assumptions. |
| [River](https://github.com/online-ml/river) | A Python library for learning from data streams, including online evaluation and drift-detection algorithms. |
| [TensorFlow Data Validation](https://github.com/tensorflow/data-validation) | Tools for exploring and validating ML data through summary statistics, schema generation, distribution comparisons, and anomaly detection. |
| [whylogs](https://github.com/whylabs/whylogs) | A data-profiling library that creates mergeable statistical summaries for examining data quality and changes in distributions over time. |

#### LLM and Agent Tracing, Evaluation, and Observability

| Resource | Description |
| --- | --- |
| [Arize Phoenix](https://github.com/Arize-ai/phoenix) | A platform for tracing, evaluating, and debugging LLM applications and agents, with datasets and experiments. Source-available under Elastic License 2.0. |
| [Helicone](https://github.com/Helicone/helicone) | An LLM observability platform and AI gateway for examining requests, agent traces, latency, costs, and application behavior. |
| [Langfuse](https://github.com/langfuse/langfuse) | An LLM engineering platform for tracing, prompt management, datasets, feedback, evaluation, and debugging. The core is MIT-licensed; enterprise components have separate terms. |
| [OpenInference](https://github.com/Arize-ai/openinference) | Conventions and instrumentation for tracing AI applications, including model calls, retrieval, and tool use, with OpenTelemetry-compatible backends. |
| [OpenLLMetry](https://github.com/traceloop/openllmetry) | OpenTelemetry-based instrumentation and SDKs for observing LLM applications and connecting their traces to existing observability backends. |
| [Opik](https://github.com/comet-ml/opik) | A platform for tracing, evaluating, debugging, and monitoring LLM applications, RAG systems, and agent workflows. |
| [TruLens](https://github.com/truera/trulens) | Instrumentation and evaluation for LLM applications and agents, combining application traces with feedback functions and comparison of experiments. |

#### Operational Testing and Regression Evaluation

| Resource | Description |
| --- | --- |
| [Deepchecks](https://github.com/deepchecks/deepchecks) | Validation suites for ML datasets and models, including data-integrity, train/test-validation, and model-performance checks. |
| [DeepEval](https://github.com/confident-ai/deepeval) | An LLM evaluation and testing framework with dataset-based tests, application metrics, and integration into continuous-integration workflows. |
| [Ragas](https://github.com/vibrantlabsai/ragas) | An evaluation toolkit for LLM applications, including retrieval-augmented generation, agent workflows, and comparisons of prompts and system changes. |

For additional assessment and testing resources, see [Benchmarks and Evaluation Frameworks](#benchmarks-and-evaluation-frameworks), [AI Red-Teaming Resources](#ai-red-teaming-resources), and [Open Source/Access Responsible AI Software Packages](#open-sourceaccess-responsible-ai-software-packages).

### Personal Data Protection Tools

This section contains open source or open access tools for detecting, protecting, auditing, and removing personal data in machine learning systems.

| Name | Description |
|------|-------------|
| [Anonymeter](https://github.com/statice/anonymeter)-![](https://img.shields.io/github/stars/statice/anonymeter?style=social) | A unified framework for quantifying privacy risk in synthetic data through singling-out, linkability, and inference attacks. |
| [Concrete ML](https://github.com/zama-ai/concrete-ml)-![](https://img.shields.io/github/stars/zama-ai/concrete-ml?style=social) | A privacy-preserving machine learning framework using fully homomorphic encryption, with bindings to traditional machine learning frameworks. |
| [diffprivlib](https://github.com/IBM/differential-privacy-library)-![](https://img.shields.io/github/stars/IBM/differential-privacy-library?style=social) | A general-purpose Python library for experimenting with, investigating, and developing applications in differential privacy. |
| [DP Wizard](https://github.com/opendp/dp-wizard)-![](https://img.shields.io/github/stars/opendp/dp-wizard?style=social) | A web application for creating data releases that satisfy differential privacy using the OpenDP Library. |
| [Google Differential Privacy](https://github.com/google/differential-privacy)-![](https://img.shields.io/github/stars/google/differential-privacy?style=social) | Google's libraries for differential privacy, including privacy accounting, statistical algorithms, and data-processing integrations. |
| [JAX Privacy](https://github.com/google-deepmind/jax_privacy)-![](https://img.shields.io/github/stars/google-deepmind/jax_privacy?style=social) | Algorithms for privacy-preserving machine learning in JAX. |
| [LLM Dataset Inference: Did you train on my dataset?](https://github.com/pratyushmaini/llm_dataset_inference/)-![](https://img.shields.io/github/stars/pratyushmaini/llm_dataset_inference?style=social) | Code for testing whether a dataset was used to train a large language model. |
| [Machine Unlearning with SISA](https://github.com/cleverhans-lab/machine-unlearning)-![](https://img.shields.io/github/stars/cleverhans-lab/machine-unlearning?style=social) | A reference implementation of the SISA training approach for efficiently removing the influence of specified data from trained models. |
| [ML Privacy Meter](https://github.com/privacytrustlab/ml_privacy_meter)-![](https://img.shields.io/github/stars/privacytrustlab/ml_privacy_meter?style=social) | An open-source library for auditing data privacy in statistical and machine learning algorithms. |
| [OpenAI Privacy Filter](https://github.com/openai/privacy-filter)-![](https://img.shields.io/github/stars/openai/privacy-filter?style=social) | A locally deployable model and library for detecting and masking personally identifiable information in text. |
| [OpenDP](https://github.com/opendp/opendp)-![](https://img.shields.io/github/stars/opendp/opendp?style=social) | A modular library of differential privacy algorithms implemented in Rust, with Python and R bindings. |
| [OpenPipe PII Redaction](https://github.com/OpenPipe/pii-redaction)-![](https://img.shields.io/github/stars/OpenPipe/pii-redaction?style=social) | A Python package for locally detecting and redacting personally identifiable information in text and JSONL conversation datasets. |
| [OpenUnlearning](https://github.com/locuslab/open-unlearning)-![](https://img.shields.io/github/stars/locuslab/open-unlearning?style=social) | A unified framework for developing and evaluating large language model unlearning methods. |
| [Opacus](https://github.com/meta-pytorch/opacus)-![](https://img.shields.io/github/stars/meta-pytorch/opacus?style=social) | A PyTorch library for training machine learning models with differential privacy. |
| [Presidio](https://github.com/data-privacy-stack/presidio)-![](https://img.shields.io/github/stars/data-privacy-stack/presidio?style=social) | A framework for detecting, redacting, masking, and anonymizing sensitive data across text, images, and structured data. |
| [SDMetrics](https://github.com/sdv-dev/SDMetrics)-![](https://img.shields.io/github/stars/sdv-dev/SDMetrics?style=social) | A library of metrics for evaluating the quality, efficacy, and privacy of synthetic datasets. |
| [SmartNoise SDK](https://github.com/opendp/smartnoise-sdk)-![](https://img.shields.io/github/stars/opendp/smartnoise-sdk?style=social) | Tools and services for differentially private processing of tabular and relational data. |
| [TensorFlow Privacy](https://github.com/tensorflow/privacy)-![](https://img.shields.io/github/stars/tensorflow/privacy?style=social) | A library for training TensorFlow models with differential privacy and analyzing the privacy guarantees of training procedures. |
| [Tumult Analytics](https://github.com/opendp/tumult-analytics)-![](https://img.shields.io/github/stars/opendp/tumult-analytics?style=social) | A Python library for executing differentially private operations on data, with an emphasis on usability and scalability. |

### Secure and Privacy-Preserving Computation Infrastructure

This section contains open source or open access infrastructure for secure multiparty computation, homomorphic encryption, federated learning, private set operations, and privacy-preserving data analysis and machine learning.

| Name | Description |
|------|-------------|
| [ABY](https://github.com/encryptogroup/ABY)-![](https://img.shields.io/github/stars/encryptogroup/ABY?style=social) | A C++ framework for mixed-protocol secure two-party computation using arithmetic sharing, Boolean sharing, and garbled circuits. |
| [Concrete](https://github.com/zama-ai/concrete)-![](https://img.shields.io/github/stars/zama-ai/concrete?style=social) | A compiler and runtime for converting Python programs into computations that can run over fully homomorphically encrypted data. |
| [EMP-tool](https://github.com/emp-toolkit/emp-tool)-![](https://img.shields.io/github/stars/emp-toolkit/emp-tool?style=social) | A C++ toolkit providing low-level cryptographic primitives and circuit infrastructure for secure multiparty computation. |
| [FATE](https://github.com/FederatedAI/FATE)-![](https://img.shields.io/github/stars/FederatedAI/FATE?style=social) | A federated learning platform supporting privacy-preserving model training and serving through techniques including homomorphic encryption and secure multiparty computation. |
| [Google Private Join and Compute](https://github.com/google/private-join-and-compute)-![](https://img.shields.io/github/stars/google/private-join-and-compute?style=social) | An implementation of a private intersection-sum protocol for identifying overlapping records and computing aggregate values without revealing complete datasets. |
| [Kuscia](https://github.com/secretflow/kuscia)-![](https://img.shields.io/github/stars/secretflow/kuscia?style=social) | A Kubernetes-based orchestration framework for deploying and managing privacy-preserving computing tasks across organizations. |
| [Lattigo](https://github.com/tuneinsight/lattigo)-![](https://img.shields.io/github/stars/tuneinsight/lattigo?style=social) | A Go library implementing homomorphic encryption and multiparty homomorphic encryption schemes for secure distributed computation. |
| [MOTION](https://github.com/encryptogroup/MOTION)-![](https://img.shields.io/github/stars/encryptogroup/MOTION?style=social) | A modular C++ framework for mixed-protocol secure multiparty computation involving two or more parties. |
| [MOTION2NX](https://github.com/encryptogroup/MOTION2NX)-![](https://img.shields.io/github/stars/encryptogroup/MOTION2NX?style=social) | An extension of MOTION for hybrid secure two-party computation and privacy-preserving neural network inference. |
| [MP-SPDZ](https://github.com/data61/MP-SPDZ)-![](https://img.shields.io/github/stars/data61/MP-SPDZ?style=social) | A framework implementing numerous secure multiparty computation protocols, with support for privacy-preserving machine learning and neural network inference. |
| [MPyC](https://github.com/lschoe/mpyc)-![](https://img.shields.io/github/stars/lschoe/mpyc?style=social) | A Python framework for secure multiparty computation using threshold secret sharing, with support for secure numerical and machine learning operations. |
| [PySyft](https://github.com/OpenMined/PySyft)-![](https://img.shields.io/github/stars/OpenMined/PySyft?style=social) | Infrastructure for executing approved computations on private data while the data remains under the control of its owner. |
| [SecretFlow](https://github.com/secretflow/secretflow)-![](https://img.shields.io/github/stars/secretflow/secretflow?style=social) | A framework for privacy-preserving data analysis and machine learning using secure multiparty computation, federated learning, trusted execution environments, homomorphic encryption, and differential privacy. |
| [SecretFlow PSI](https://github.com/secretflow/psi)-![](https://img.shields.io/github/stars/secretflow/psi?style=social) | An implementation of private set intersection and private information retrieval protocols for privacy-preserving data collaboration. |
| [SecretFlow SCQL](https://github.com/secretflow/scql)-![](https://img.shields.io/github/stars/secretflow/scql?style=social) | A system that translates SQL queries into secure multiparty computation so organizations can jointly analyze databases without disclosing their underlying records. |
| [SecretFlow SPU](https://github.com/secretflow/spu)-![](https://img.shields.io/github/stars/secretflow/spu?style=social) | A secure computation runtime for privacy-preserving data analysis and machine learning, including private neural network inference. |

### Open Source/Access Responsible AI Software Packages

This section contains open source or open access software used to implement responsible ML. As much as possible, descriptions are quoted verbatim from the respective repositories themselves. In rare instances, we provide our own descriptions (unmarked by quotes).

#### Browser

| Name | Description |
|------|-------------|
| [DiscriLens](https://github.com/wangqianwen0418/DiscriLens)-![](https://img.shields.io/github/stars/wangqianwen0418/DiscriLens?style=social) | "Discrimination in Machine Learning." |
| [Hugging Face, BiasAware: Dataset Bias Detection](https://huggingface.co/spaces/avid-ml/biasaware) | "BiasAware is a specialized tool for detecting and quantifying biases within datasets used for Natural Language Processing (NLP) tasks." |
| [manifold](https://github.com/uber/manifold)-![](https://img.shields.io/github/stars/uber/manifold?style=social) | "A model-agnostic visual debugging tool for machine learning." |
| [PAIR-code - datacardsplaybook](https://github.com/PAIR-code/datacardsplaybook)-![](https://img.shields.io/github/stars/PAIR-code/datacardsplaybook?style=social) | "The Data Cards Playbook helps dataset producers and publishers adopt a people-centered approach to transparency in dataset documentation." |
| [PAIR-code - facets](https://github.com/PAIR-code/facets)-![](https://img.shields.io/github/stars/PAIR-code/facets?style=social) | "Visualizations for machine learning datasets." |
| [PAIR-code - knowyourdata](https://github.com/pair-code/knowyourdata)-![](https://img.shields.io/github/stars/PAIR-code/knowyourdata?style=social) | "A tool to help researchers and product teams understand datasets with the goal of improving data quality, and mitigating fairness and bias issues." |
| [TensorBoard Projector](http://projector.tensorflow.org) | "Using the TensorBoard Embedding Projector, you can graphically represent high dimensional embeddings. This can be helpful in visualizing, examining, and understanding your embedding layers." |
| [What-if Tool](https://pair-code.github.io/what-if-tool/index.html#about) | "Visually probe the behavior of trained machine learning models, with minimal coding." |

#### C/C++

| Name | Description |
|------|-------------|
| [Born-again Tree Ensembles](https://github.com/vidalt/BA-Trees)-![](https://img.shields.io/github/stars/vidalt/BA-Trees?style=social) | Transforms a random forest into a single minimal-size decision tree with the same prediction function across the feature space. |
| [Certifiably Optimal RulE ListS](https://github.com/nlarusstone/corels)-![](https://img.shields.io/github/stars/nlarusstone/corels?style=social) | A discrete optimization method for constructing certifiably optimal rule lists over categorical feature spaces. |
| [ELINA](https://github.com/eth-sri/ELINA)-![](https://img.shields.io/github/stars/eth-sri/ELINA?style=social) | A C/C++ numerical analysis library that includes abstract domains used for neural network robustness analysis and verification. |
| [EzPC](https://github.com/mpc-msri/ezpc)-![](https://img.shields.io/github/stars/mpc-msri/ezpc?style=social) | A system for compiling and executing privacy-preserving machine learning training and inference using secure multiparty computation. |
| [GOSDT with Guesses](https://github.com/ubc-systopia/gosdt-guesses)-![](https://img.shields.io/github/stars/ubc-systopia/gosdt-guesses?style=social) | A C++-backed implementation for constructing globally optimized sparse decision trees. |
| [HEIR](https://github.com/google/heir)-![](https://img.shields.io/github/stars/google/heir?style=social) | An MLIR-based compiler toolchain for homomorphic encryption that targets privacy-preserving computation backends. |
| [HElib](https://github.com/homenc/HElib)-![](https://img.shields.io/github/stars/homenc/HElib?style=social) | A C++ library implementing homomorphic encryption schemes for computation over encrypted data. |
| [Marabou](https://github.com/NeuralNetworkVerification/Marabou)-![](https://img.shields.io/github/stars/NeuralNetworkVerification/Marabou?style=social) | A formal verification framework for proving properties of neural networks or identifying counterexamples. |
| [Microsoft SEAL](https://github.com/microsoft/SEAL)-![](https://img.shields.io/github/stars/microsoft/SEAL?style=social) | A modern C++ homomorphic encryption library that supports computation, including machine learning inference, over encrypted data. |
| [OpenFHE](https://github.com/openfheorg/openfhe-development)-![](https://img.shields.io/github/stars/openfheorg/openfhe-development?style=social) | A C++ library implementing major fully homomorphic encryption schemes for privacy-preserving computation. |
| [Phoenix](https://github.com/eth-sri/phoenix)-![](https://img.shields.io/github/stars/eth-sri/phoenix?style=social) | A C++ system for privacy-preserving neural network inference with reliability guarantees. |
| [Secure-ML](https://github.com/shreya-28/Secure-ML)-![](https://img.shields.io/github/stars/shreya-28/Secure-ML?style=social) | An implementation of secure linear regression in a semi-honest two-party setting. |
| [TenSEAL](https://github.com/OpenMined/TenSEAL)-![](https://img.shields.io/github/stars/OpenMined/TenSEAL?style=social) | A library for homomorphic encryption operations on tensors, with a C++ core and applications to encrypted machine learning. |

#### JavaScript and TypeScript

| Name | Description |
|------|-------------|
| [AutoEvals](https://github.com/braintrustdata/autoevals)-![](https://img.shields.io/github/stars/braintrustdata/autoevals?style=social) | A TypeScript and Python library for evaluating AI model outputs using model-graded, heuristic, statistical, safety, factuality, and retrieval-augmented generation evaluators. |
| [C2PA JavaScript](https://github.com/contentauth/c2pa-js)-![](https://img.shields.io/github/stars/contentauth/c2pa-js?style=social) | JavaScript and TypeScript libraries for reading, validating, and working with C2PA content-provenance metadata in browsers and web applications. |
| [Helicone](https://github.com/helicone/helicone)-![](https://img.shields.io/github/stars/helicone/helicone?style=social) | An open-source platform for tracing, monitoring, evaluating, debugging, and experimenting with large language model applications. |
| [Langfuse](https://github.com/langfuse/langfuse)-![](https://img.shields.io/github/stars/langfuse/langfuse?style=social) | An open-source LLM engineering platform for observability, evaluation, prompt management, datasets, experimentation, and application debugging. |
| [List of Dirty, Naughty, Obscene, and Otherwise Bad Words](https://github.com/LDNOOBW/List-of-Dirty-Naughty-Obscene-and-Otherwise-Bad-Words)-![](https://img.shields.io/github/stars/LDNOOBW/List-of-Dirty-Naughty-Obscene-and-Otherwise-Bad-Words?style=social) | A collection of potentially offensive terms in multiple languages for use in content filtering and moderation systems. |
| [Promptfoo](https://github.com/promptfoo/promptfoo)-![](https://img.shields.io/github/stars/promptfoo/promptfoo?style=social) | A command-line tool and library for evaluating, comparing, red-teaming, and vulnerability-testing prompts, agents, retrieval systems, and other LLM applications. |
| [Responsible AI Toolbox](https://github.com/microsoft/responsible-ai-toolbox)-![](https://img.shields.io/github/stars/microsoft/responsible-ai-toolbox?style=social) | A suite of model-assessment interfaces and libraries for error analysis, interpretability, fairness assessment, causal analysis, and responsible model development. |
| [Responsible AI Toolbox Tracker](https://github.com/microsoft/responsible-ai-toolbox-tracker)-![](https://img.shields.io/github/stars/microsoft/responsible-ai-toolbox-tracker?style=social) | A TypeScript-based JupyterLab extension for tracking, managing, and comparing responsible-AI experiments, mitigations, models, and disaggregated evaluation results. |

#### Python

| Name | Description |
|------|-------------|
| [acd](https://github.com/csinva/hierarchical_dnn_interpretations)-![](https://img.shields.io/github/stars/csinva/hierarchical_dnn_interpretations?style=social) | "Produces hierarchical interpretations for a single prediction made by a pytorch neural network. Official code for *Hierarchical interpretations for neural network predictions*.” |
| [aequitas](https://github.com/dssg/aequitas)-![](https://img.shields.io/github/stars/dssg/aequitas?style=social) | "Aequitas is an open-source bias audit toolkit for data scientists, machine learning researchers, and policymakers to audit machine learning models for discrimination and bias, and to make informed and equitable decisions around developing and deploying predictive tools.” |
| [AI Explainability 360](https://github.com/Trusted-AI/AIX360)-![](https://img.shields.io/github/stars/Trusted-AI/AIX360?style=social) | "Interpretability and explainability of data and machine learning models.” |
| [AI Fairness 360](https://github.com/Trusted-AI/AIF360)-![](https://img.shields.io/github/stars/Trusted-AI/AIF360?style=social) | "A comprehensive set of fairness metrics for datasets and machine learning models, explanations for these metrics, and algorithms to mitigate bias in datasets and models.” |
| [ALEPython](https://github.com/blent-ai/ALEPython)-![](https://img.shields.io/github/stars/blent-ai/ALEPython?style=social) | "Python Accumulated Local Effects package.” |
| [Aletheia](https://github.com/SelfExplainML/Aletheia)-![](https://img.shields.io/github/stars/SelfExplainML/Aletheia?style=social) | "A Python package for unwrapping ReLU DNNs.” |
| [Alibi](https://github.com/SeldonIO/alibi)-![](https://img.shields.io/github/stars/SeldonIO/alibi?style=social) | "Alibi is an open source Python library aimed at machine learning model inspection and interpretation. The focus of the library is to provide high-quality implementations of black-box, white-box, local and global explanation methods for classification and regression models.” |
| [allennlp](https://github.com/allenai/allennlp)-![](https://img.shields.io/github/stars/allenai/allennlp?style=social) | "An open-source NLP research library, built on PyTorch.” |
| [anchor](https://github.com/marcotcr/anchor)-![](https://img.shields.io/github/stars/marcotcr/anchor?style=social) | "Code for 'High-Precision Model-Agnostic Explanations' paper.” |
| [Bayesian Ors-Of-Ands](https://github.com/wangtongada/BOA)-![](https://img.shields.io/github/stars/wangtongada/BOA?style=social) | "This code implements the Bayesian or-of-and algorithm as described in the BOA paper. We include the tictactoe dataset in the correct formatting to be used by this code.” |
| [BlackBoxAuditing](https://github.com/algofairness/BlackBoxAuditing)-![](https://img.shields.io/github/stars/algofairness/BlackBoxAuditing?style=social) | "Research code for auditing and exploring black box machine-learning models.” |
| [CalculatedContent, WeightWatcher](https://github.com/calculatedcontent/weightwatcher)-![](https://img.shields.io/github/stars/calculatedcontent/weightwatcher?style=social) | "The WeightWatcher tool for predicting the accuracy of Deep Neural Networks." |
| [captum](https://github.com/meta-pytorch/captum)-![](https://img.shields.io/github/stars/meta-pytorch/captum?style=social) | "Model interpretability and understanding for PyTorch.” |
| [casme](https://github.com/kondiz/casme)-![](https://img.shields.io/github/stars/kondiz/casme?style=social) | "contains the code originally forked from the ImageNet training in PyTorch that is modified to present the performance of classifier-agnostic saliency map extraction, a practical algorithm to train a classifier-agnostic saliency mapping by simultaneously training a classifier and a saliency mapping.” |
| [Causal Discovery Toolbox](https://github.com/FenTechSolutions/CausalDiscoveryToolbox)-![](https://img.shields.io/github/stars/FenTechSolutions/CausalDiscoveryToolbox?style=social) | "Package for causal inference in graphs and in the pairwise settings. Tools for graph structure recovery and dependencies are included.” |
| [causalml](https://github.com/uber/causalml)-![](https://img.shields.io/github/stars/uber/causalml?style=social) | "Uplift modeling and causal inference with machine learning algorithms.” |
| [checklist](https://github.com/marcotcr/checklist)-![](https://img.shields.io/github/stars/marcotcr/checklist?style=social) | "Beyond Accuracy: Behavioral Testing of NLP models with CheckList.” |
| [cleverhans](https://github.com/cleverhans-lab/cleverhans)-![](https://img.shields.io/github/stars/cleverhans-lab/cleverhans?style=social) | "An adversarial example library for constructing attacks, building defenses, and benchmarking both.” |
| [contextual-AI](https://github.com/SAP-archive/contextual-ai)-![](https://img.shields.io/github/stars/SAP-archive/contextual-ai?style=social) | "Contextual AI adds explainability across data, training, and inference stages of machine learning pipelines through a human-centered approach." |
| [ContrastiveExplanation - Foil Trees](https://github.com/MarcelRobeer/ContrastiveExplanation)-![](https://img.shields.io/github/stars/MarcelRobeer/ContrastiveExplanation?style=social) | "provides an explanation for why an instance had the current outcome (fact) rather than a targeted outcome of interest (foil). These counterfactual explanations limit the explanation to the features relevant in distinguishing fact from foil, thereby disregarding irrelevant features.” |
| [counterfit](https://github.com/Azure/counterfit/)-![](https://img.shields.io/github/stars/Azure/counterfit?style=social) | "a CLI that provides a generic automation layer for assessing the security of ML models.” |
| [dalex](https://github.com/ModelOriented/DALEX)-![](https://img.shields.io/github/stars/ModelOriented/DALEX?style=social) | "moDel Agnostic Language for Exploration and eXplanation.” |
| [debiaswe](https://github.com/tolga-b/debiaswe)-![](https://img.shields.io/github/stars/tolga-b/debiaswe?style=social) | "Remove problematic gender bias from word embeddings.” |
| [DeepExplain](https://github.com/marcoancona/DeepExplain)-![](https://img.shields.io/github/stars/marcoancona/DeepExplain?style=social) | "provides a unified framework for state-of-the-art gradient and perturbation-based attribution methods. It can be used by researchers and practitioners for better undertanding the recommended existing models, as well for benchmarking other attribution methods.” |
| [DeepLIFT](https://github.com/kundajelab/deeplift)-![](https://img.shields.io/github/stars/kundajelab/deeplift?style=social) | "This repository implements the methods in 'Learning Important Features Through Propagating Activation Differences' by Shrikumar, Greenside & Kundaje, as well as other commonly-used methods such as gradients, gradient-times-input (equivalent to a version of Layerwise Relevance Propagation for ReLU networks), guided backprop and integrated gradients.” |
| [deepvis](https://github.com/yosinski/deep-visualization-toolbox)-![](https://img.shields.io/github/stars/yosinski/deep-visualization-toolbox?style=social) | "the code required to run the Deep Visualization Toolbox, as well as to generate the neuron-by-neuron visualizations using regularized optimization.” |
| [DIANNA](https://github.com/dianna-ai/dianna)-![](https://img.shields.io/github/stars/dianna-ai/dianna?style=social) | "DIANNA is a Python package that brings explainable AI (XAI) to your research project. It wraps carefully selected XAI methods in a simple, uniform interface. It's built by, with and for (academic) researchers and research software engineers working on machine learning projects.” |
| [DiCE](https://github.com/interpretml/DiCE)-![](https://img.shields.io/github/stars/interpretml/DiCE?style=social) | "Generate Diverse Counterfactual Explanations for any machine learning model.” |
| [DoWhy](https://github.com/py-why/dowhy)-![](https://img.shields.io/github/stars/py-why/dowhy?style=social) | "DoWhy is a Python library for causal inference that supports explicit modeling and testing of causal assumptions. DoWhy is based on a unified language for causal inference, combining causal graphical models and potential outcomes frameworks.” |
| [dtreeviz](https://github.com/parrt/dtreeviz)-![](https://img.shields.io/github/stars/parrt/dtreeviz?style=social) | "A python library for decision tree visualization and model interpretation.” |
| [ecco](https://github.com/jalammar/ecco)-![](https://img.shields.io/github/stars/jalammar/ecco?style=social) | "Explain, analyze, and visualize NLP language models. Ecco creates interactive visualizations directly in Jupyter notebooks explaining the behavior of Transformer-based language models (like GPT2, BERT, RoBERTA, T5, and T0).” |
| [effector](https://github.com/givasile/effector)-![](https://img.shields.io/github/stars/givasile/effector?style=social) | "eXplainable AI for Tabular Data" |
| [eli5](https://github.com/TeamHG-Memex/eli5)-![](https://img.shields.io/github/stars/TeamHG-Memex/eli5?style=social) | "A library for debugging/inspecting machine learning classifiers and explaining their predictions.” |
| [ERAN](https://github.com/eth-sri/eran)-![](https://img.shields.io/github/stars/eth-sri/eran?style=social) | "The ETH Robustness Analyzer verifies robustness and other properties of feed-forward, convolutional, and residual neural networks." |
| [explabox](https://github.com/MarcelRobeer/explabox)-![](https://img.shields.io/github/stars/MarcelRobeer/explabox?style=social) | "aims to support data scientists and machine learning (ML) engineers in explaining, testing and documenting AI/ML models, developed in-house or acquired externally. The explabox turns your ingestibles (AI/ML model and/or dataset) into digestibles (statistics, explanations or sensitivity insights).” |
| [ExplainaBoard](https://github.com/neulab/ExplainaBoard)-![](https://img.shields.io/github/stars/neulab/ExplainaBoard?style=social) | "a tool that inspects your system outputs, identifies what is working and what is not working, and helps inspire you with ideas of where to go next.” |
| [explainerdashboard](https://github.com/oegedijk/explainerdashboard)-![](https://img.shields.io/github/stars/oegedijk/explainerdashboard?style=social) | "Quickly build Explainable AI dashboards that show the inner workings of so-called "blackbox" machine learning models.” |
| [explainX](https://github.com/explainX/explainx)-![](https://img.shields.io/github/stars/explainX/explainx?style=social) | "Explainable AI framework for data scientists. Explain & debug any blackbox machine learning model with a single line of code.” |
| [fair-classification](https://github.com/mbilalzafar/fair-classification)-![](https://img.shields.io/github/stars/mbilalzafar/fair-classification?style=social) | "Python code for training fair logistic regression classifiers.” |
| [fairlearn](https://github.com/fairlearn/fairlearn)-![](https://img.shields.io/github/stars/fairlearn/fairlearn?style=social) | "a Python package that empowers developers of artificial intelligence (AI) systems to assess their system's fairness and mitigate any observed unfairness issues. Fairlearn contains mitigation algorithms as well as metrics for model assessment. Besides the source code, this repository also contains Jupyter notebooks with examples of Fairlearn usage.” |
| [FairMind](https://github.com/adhit-r/fairmind)-![](https://img.shields.io/github/stars/adhit-r/fairmind?style=social) | "Open-source AI assurance workbench for models and agents: map governance frameworks (AIUC-1, NIST AI RMF, EU AI Act, DPDP) to controls, collect evaluation evidence, review findings and produce audit-ready evidence trails." |
| [fairml](https://github.com/adebayoj/fairml)-![](https://img.shields.io/github/stars/adebayoj/fairml?style=social) | "a python toolbox auditing the machine learning models for bias.” |
| [fairness_measures_code](https://github.com/megantosh/fairness_measures_code)-![](https://img.shields.io/github/stars/megantosh/fairness_measures_code?style=social) | "contains implementations of measures used to quantify discrimination.” |
| [fairness-comparison](https://github.com/algofairness/fairness-comparison)-![](https://img.shields.io/github/stars/algofairness/fairness-comparison?style=social) | "meant to facilitate the benchmarking of fairness aware machine learning algorithms.” |
| [Falling Rule List - FRL](https://users.cs.duke.edu/~cynthia/code/falling_rule_list.zip) | Rudin group at Duke falling rule list implementation |
| [foolbox](https://github.com/bethgelab/foolbox)-![](https://img.shields.io/github/stars/bethgelab/foolbox?style=social) | "A Python toolbox to create adversarial examples that fool neural networks in PyTorch, TensorFlow, and JAX.” |
| [Giskard](https://github.com/Giskard-AI/giskard-oss)-![](https://img.shields.io/github/stars/Giskard-AI/giskard-oss?style=social) | "An open-source evaluation and testing library for large language models and agents." |
| [gplearn](https://github.com/trevorstephens/gplearn)-![](https://img.shields.io/github/stars/trevorstephens/gplearn?style=social) | "implements Genetic Programming in Python, with a scikit-learn inspired and compatible API.” |
| [H2O-3 Monotonic GBM](http://docs.h2o.ai/h2o/latest-stable/h2o-py/docs/modeling.html#h2ogradientboostingestimator) | "Builds gradient boosted classification trees and gradient boosted regression trees on a parsed data set." |
| [H2O-3 Penalized Generalized Linear Models](http://docs.h2o.ai/h2o/latest-stable/h2o-py/docs/modeling.html#h2ogeneralizedlinearestimator) | "Fits a generalized linear model, specified by a response variable, a set of predictors, and a description of the error distribution." |
| [H2O-3 Sparse Principal Components](http://docs.h2o.ai/h2o/latest-stable/h2o-py/docs/modeling.html#h2ogeneralizedlowrankestimator) | "Builds a generalized low rank decomposition of an H2O data frame." |
| [h2o-LLM-eval](https://github.com/h2oai/h2o-LLM-eval)-![](https://img.shields.io/github/stars/h2oai/h2o-LLM-eval?style=social) | "Large-language Model Evaluation framework with Elo Leaderboard and A-B testing." |
| [HateCheck: Functional Tests for Hate Speech Detection Models](https://github.com/paul-rottger/hatecheck-data)-![](https://img.shields.io/github/stars/paul-rottger/hatecheck-data?style=social) | HateCheck: A dataset and test suite from an ACL 2021 paper, offering functional tests for hate speech detection models, including extensive case annotations and testing functionalities. |
| [imodels](https://github.com/csinva/imodels)-![](https://img.shields.io/github/stars/csinva/imodels?style=social) | "Python package for concise, transparent, and accurate predictive modeling. All sklearn-compatible and easy to use.” |
| [iNNvestigate neural nets](https://github.com/albermax/innvestigate)-![](https://img.shields.io/github/stars/albermax/innvestigate?style=social) | A comprehensive Python library to analyze and interpret neural network behaviors in Keras, featuring a variety of methods like Gradient, LRP, and Deep Taylor. |
| [Integrated-Gradients](https://github.com/ankurtaly/Integrated-Gradients)-![](https://img.shields.io/github/stars/ankurtaly/Integrated-Gradients?style=social) | "a variation on computing the gradient of the prediction output w.r.t. features of the input. It requires no modification to the original network, is simple to implement, and is applicable to a variety of deep models (sparse and dense, text and vision).” |
| [interpret_with_rules](https://github.com/clips/interpret_with_rules)-![](https://img.shields.io/github/stars/clips/interpret_with_rules?style=social) | "induces rules to explain the predictions of a trained neural network, and optionally also to explain the patterns that the model captures from the training data, and the patterns that are present in the original dataset.” |
| [interpret](https://github.com/interpretml/interpret)-![](https://img.shields.io/github/stars/interpretml/interpret?style=social) | "an open-source package that incorporates state-of-the-art machine learning interpretability techniques under one roof.” |
| [InterpretME](https://github.com/SDM-TIB/InterpretME)-![](https://img.shields.io/github/stars/SDM-TIB/InterpretME?style=social) | "integrates knowledge graphs (KG) with machine learning methods to generate interesting meaningful insights. It helps to generate human- and machine-readable decisions to provide assistance to users and enhance efficiency.” |
| [keract](https://github.com/philipperemy/keract/)-![](https://img.shields.io/github/stars/philipperemy/keract?style=social) | Keract is a tool for visualizing activations and gradients in Keras models; it's meant to support a wide range of Tensorflow versions and to offer an intuitive API with Python examples. |
| [Keras-vis](https://github.com/raghakot/keras-vis)-![](https://img.shields.io/github/stars/raghakot/keras-vis?style=social) | "a high-level toolkit for visualizing and debugging your trained keras neural net models.” |
| [L2X](https://github.com/Jianbo-Lab/L2X)-![](https://img.shields.io/github/stars/Jianbo-Lab/L2X?style=social) | "Code for replicating the experiments in the paper [Learning to Explain: An Information-Theoretic Perspective on Model Interpretation](https://arxiv.org/pdf/1802.07814.pdf) at ICML 2018, by Jianbo Chen, Mitchell Stern, Martin J. Wainwright, Michael I. Jordan.” |
| [LangFair](https://github.com/cvs-health/langfair)-![](https://img.shields.io/github/stars/cvs-health/langfair?style=social) | "LangFair is a Python library for conducting use-case level LLM bias and fairness assessments" |
| [langtest](https://github.com/PacificAI/langtest)-![](https://img.shields.io/github/stars/PacificAI/langtest?style=social) | "LangTest: Deliver Safe & Effective Language Models" |
| [learning-fair-representations](https://github.com/zjelveh/learning-fair-representations)-![](https://img.shields.io/github/stars/zjelveh/learning-fair-representations?style=social) | "Python numba implementation of Zemel et al. 2013 <http://www.cs.toronto.edu/~toni/Papers/icml-final.pdf>" |
| [leeky: Leakage/contamination testing for black box language models](https://github.com/alea-institute/leeky)-![](https://img.shields.io/github/stars/alea-institute/leeky?style=social) | "leeky - training data contamination techniques for blackbox models" |
| [garak, LLM vulnerability scanner](https://github.com/NVIDIA/garak)-![](https://img.shields.io/github/stars/NVIDIA/garak?style=social) | "LLM vulnerability scanner" |
| [lime](https://github.com/marcotcr/lime)-![](https://img.shields.io/github/stars/marcotcr/lime?style=social) | "explaining what machine learning classifiers (or models) are doing. At the moment, we support explaining individual predictions for text classifiers or classifiers that act on tables (numpy arrays of numerical or categorical data) or images, with a package called lime (short for local interpretable model-agnostic explanations).” |
| [lit](https://github.com/pair-code/lit)-![](https://img.shields.io/github/stars/pair-code/lit?style=social) | "The Learning Interpretability Tool (LIT, formerly known as the Language Interpretability Tool) is a visual, interactive ML model-understanding tool that supports text, image, and tabular data. It can be run as a standalone server, or inside of notebook environments such as Colab, Jupyter, and Google Cloud Vertex AI notebooks.” |
| [LLM Dataset Inference: Did you train on my dataset?](https://github.com/pratyushmaini/llm_dataset_inference/)-![](https://img.shields.io/github/stars/pratyushmaini/llm_dataset_inference?style=social) | "Official Repository for Dataset Inference for LLMs" |
| [lofo-importance](https://github.com/aerdem4/lofo-importance)-![](https://img.shields.io/github/stars/aerdem4/lofo-importance?style=social) | "LOFO (Leave One Feature Out) Importance calculates the importances of a set of features based on a metric of choice, for a model of choice, by iteratively removing each feature from the set, and evaluating the performance of the model, with a validation scheme of choice, based on the chosen metric.” |
| [lrp_toolbox](https://github.com/sebastian-lapuschkin/lrp_toolbox)-![](https://img.shields.io/github/stars/sebastian-lapuschkin/lrp_toolbox?style=social) | "The Layer-wise Relevance Propagation (LRP) algorithm explains a classifer's prediction specific to a given data point by attributing relevance scores to important components of the input by using the topology of the learned model itself.” |
| [MindsHub](https://github.com/mindsdb/mindshub)-![](https://img.shields.io/github/stars/mindsdb/mindshub?style=social) | "An open-source platform for connecting AI models, agents, and organizational data sources." |
| [ml_privacy_meter](https://github.com/privacytrustlab/ml_privacy_meter)-![](https://img.shields.io/github/stars/privacytrustlab/ml_privacy_meter?style=social) | "an open-source library to audit data privacy in statistical and machine learning algorithms. The tool can help in the data protection impact assessment process by providing a quantitative analysis of the fundamental privacy risks of a (machine learning) model.” |
| [ml-fairness-gym](https://github.com/google/ml-fairness-gym)-![](https://img.shields.io/github/stars/google/ml-fairness-gym?style=social) | "a set of components for building simple simulations that explore the potential long-run impacts of deploying machine learning-based decision systems in social environments.” |
| [MLextend](http://rasbt.github.io/mlxtend/) | "Mlxtend (machine learning extensions) is a Python library of useful tools for the day-to-day data science tasks.” |
| [mllp](https://github.com/12wang3/mllp)-![](https://img.shields.io/github/stars/12wang3/mllp?style=social) | "This is a PyTorch implementation of Multilayer Logical Perceptrons (MLLP) and Random Binarization (RB) method to learn Concept Rule Sets (CRS) for transparent classification tasks, as described in our paper: [Transparent Classification with Multilayer Logical Perceptrons and Random Binarization](https://arxiv.org/abs/1912.04695).” |
| [Monotonic Constraints](http://xgboost.readthedocs.io/en/latest/tutorials/monotonic.html) | Guide on implementing and understanding monotonic constraints in XGBoost models to enhance predictive performance with practical Python examples. |
| [OptBinning](https://github.com/guillermo-navas-palencia/optbinning)-![](https://img.shields.io/github/stars/guillermo-navas-palencia/optbinning?style=social) | "a library written in Python implementing a rigorous and flexible mathematical programming formulation to solve the optimal binning problem for a binary, continuous and multiclass target type, incorporating constraints not previously addressed.” |
| [Optimal Sparse Decision Trees](https://github.com/xiyanghu/OSDT)-![](https://img.shields.io/github/stars/xiyanghu/OSDT?style=social) | "This accompanies the paper, ["Optimal Sparse Decision Trees"](https://arxiv.org/abs/1904.12847) by Xiyang Hu, Cynthia Rudin, and Margo Seltzer.” |
| [parity-fairness](https://pypi.org/project/parity-fairness/) | "This repository contains codes that demonstrate the use of fairness metrics, bias mitigations and explainability tool.” |
| [PDPbox](https://github.com/sosuneko/PDPbox)-![](https://img.shields.io/github/stars/sosuneko/PDPbox?style=social) | "Python Partial Dependence Plot toolbox. Visualize the influence of certain features on model predictions for supervised machine learning algorithms, utilizing partial dependence plots.” |
| [PiML-Toolbox](https://github.com/SelfExplainML/PiML-Toolbox)-![](https://img.shields.io/github/stars/SelfExplainML/PiML-Toolbox?style=social) | "a new Python toolbox for interpretable machine learning model development and validation. Through low-code interface and high-code APIs, PiML supports a growing list of inherently interpretable ML models.” |
| [pjsaelin / Cubist](https://github.com/pjaselin/Cubist?tab=readme-ov-file)-![](https://img.shields.io/github/stars/pjaselin/Cubist?style=social) | "A Python package for fitting Quinlan's Cubist regression model" |
| [Privacy-Preserving-ML](https://github.com/abhinav-bohra/Privacy-Preserving-ML)-![](https://img.shields.io/github/stars/abhinav-bohra/Privacy-Preserving-ML?style=social) | "Implementation of privacy-preserving SVM assuming public model private data scenario (data in encrypted but model parameters are unencrypted) using adequate partial homomorphic encryption.” |
| [ProtoPNet](https://github.com/cfchen-duke/ProtoPNet)-![](https://img.shields.io/github/stars/cfchen-duke/ProtoPNet?style=social) | "Implements the prototypical part network from the paper *This Looks Like That: Deep Learning for Interpretable Image Recognition*." |
| [pyBreakDown](https://github.com/MI2DataLab/pyBreakDown)-![](https://img.shields.io/github/stars/MI2DataLab/pyBreakDown?style=social) | See [dalex](https://dalex.drwhy.ai/). |
| [PyCEbox](https://github.com/AustinRochford/PyCEbox)-![](https://img.shields.io/github/stars/AustinRochford/PyCEbox?style=social) | "Python Individual Conditional Expectation Plot Toolbox.” |
| [pyGAM](https://github.com/dswah/pyGAM)-![](https://img.shields.io/github/stars/dswah/pyGAM?style=social) | "Generalized Additive Models in Python.” |
| [PyMC](https://github.com/pymc-devs/pymc)-![](https://img.shields.io/github/stars/pymc-devs/pymc?style=social) | "PyMC (formerly PyMC3) is a Python package for Bayesian statistical modeling focusing on advanced Markov chain Monte Carlo (MCMC) and variational inference (VI) algorithms. Its flexibility and extensibility make it applicable to a large suite of problems.” |
| [pySS3](https://github.com/sergioburdisso/pyss3)-![](https://img.shields.io/github/stars/sergioburdisso/pyss3?style=social) | "The SS3 text classifier is a novel and simple supervised machine learning model for text classification which is interpretable, that is, it has the ability to naturally (self)explain its rationale.” |
| [pytorch-grad-cam](https://github.com/jacobgil/pytorch-grad-cam)-![](https://img.shields.io/github/stars/jacobgil/pytorch-grad-cam?style=social) | "a package with state of the art methods for Explainable AI for computer vision. This can be used for diagnosing model predictions, either in production or while developing models. The aim is also to serve as a benchmark of algorithms and metrics for research of new explainability methods.” |
| [pytorch-innvestigate](https://github.com/fgxaos/pytorch-innvestigate)-![](https://img.shields.io/github/stars/fgxaos/pytorch-innvestigate?style=social) | "PyTorch implementation of Keras already existing project: [https://github.com/albermax/innvestigate/](https://github.com/albermax/innvestigate/).” |
| [Quantus](https://github.com/understandable-machine-intelligence-lab/Quantus)-![](https://img.shields.io/github/stars/understandable-machine-intelligence-lab/Quantus?style=social) | "Quantus is an eXplainable AI toolkit for responsible evaluation of neural network explanations." |
| [rationale](https://github.com/taolei87/rcnn/tree/master/code/rationale)-![](https://img.shields.io/github/stars/taolei87/rcnn?style=social) | "This directory contains the code and resources of the following paper: *"Rationalizing Neural Predictions". Tao Lei, Regina Barzilay and Tommi Jaakkola. EMNLP 2016. [PDF](https://people.csail.mit.edu/taolei/papers/emnlp16_rationale.pdf) [Slides](https://people.csail.mit.edu/taolei/papers/emnlp16_rationale_slides.pdf)*. The method learns to provide justifications, i.e. rationales, as supporting evidence of neural networks' prediction.” |
| [responsibly](https://github.com/ResponsiblyAI/responsibly)-![](https://img.shields.io/github/stars/ResponsiblyAI/responsibly?style=social) | "Toolkit for Auditing and Mitigating Bias and Fairness of Machine Learning Systems.” |
| [REVISE: REvealing VIsual biaSEs](https://github.com/princetonvisualai/revise-tool)-![](https://img.shields.io/github/stars/princetonvisualai/revise-tool?style=social) | "A tool that automatically detects possible forms of bias in a visual dataset along the axes of object-based, attribute-based, and geography-based patterns, and from which next steps for mitigation are suggested.” |
| [RISE](https://github.com/eclique/RISE)-![](https://img.shields.io/github/stars/eclique/RISE?style=social) | "contains source code necessary to reproduce some of the main results in the paper: [Vitali Petsiuk](http://cs-people.bu.edu/vpetsiuk/), [Abir Das](http://cs-people.bu.edu/dasabir/), [Kate Saenko](http://ai.bu.edu/ksaenko.html) (BMVC, 2018) [and] [RISE: Randomized Input Sampling for Explanation of Black-box Models](https://arxiv.org/abs/1806.07421).” |
| [Risk-SLIM](https://github.com/ustunb/risk-slim)-![](https://img.shields.io/github/stars/ustunb/risk-slim?style=social) | "a machine learning method to fit simple customized risk scores in python.” |
| [robustness](https://github.com/MadryLab/robustness)-![](https://img.shields.io/github/stars/MadryLab/robustness?style=social) | "a package we (students in the [MadryLab](http://madry-lab.ml/)) created to make training, evaluating, and exploring neural networks flexible and easy.” |
| [SAGE](https://github.com/iancovert/sage/)-![](https://img.shields.io/github/stars/iancovert/sage?style=social) | "SAGE (Shapley Additive Global importancE) is a game-theoretic approach for understanding black-box machine learning models. It quantifies each feature's importance based on how much predictive power it contributes, and it accounts for complex feature interactions using the Shapley value.” |
| [SALib](https://github.com/SALib/SALib)-![](https://img.shields.io/github/stars/SALib/SALib?style=social) | "Python implementations of commonly used sensitivity analysis methods. Useful in systems modeling to calculate the effects of model inputs or exogenous factors on outputs of interest.” |
| [Scikit-Explain](https://scikit-explain.readthedocs.io/en/latest/index.html) | "User-friendly Python module for machine learning explainability," featuring PD and ALE plots, LIME, SHAP, permutation importance and Friedman's H, among other methods. |
| [Scikit-learn](https://scikit-learn.org/stable/) [Decision Trees](http://scikit-learn.org/stable/modules/tree.html) | "a non-parametric supervised learning method used for classification and regression.” |
| [Scikit-learn](https://scikit-learn.org/stable/) [Generalized Linear Models](http://scikit-learn.org/stable/modules/linear_model.html) | "a set of methods intended for regression in which the target value is expected to be a linear combination of the features.” |
| [Scikit-learn](https://scikit-learn.org/stable/) [Sparse Principal Components](http://scikit-learn.org/stable/modules/decomposition.html#sparse-principal-components-analysis-sparsepca-and-minibatchsparsepca) | "a variant of [principal component analysis, PCA], with the goal of extracting the set of sparse components that best reconstruct the data.” |
| [scikit-multiflow](https://scikit-multiflow.github.io/) | "a machine learning package for streaming data in Python.” |
| [shap](https://github.com/shap/shap)-![](https://img.shields.io/github/stars/shap/shap?style=social) | "a game theoretic approach to explain the output of any machine learning model. It connects optimal credit allocation with local explanations using the classic Shapley values from game theory and their related extensions" |
| [shapley](https://github.com/benedekrozemberczki/shapley)-![](https://img.shields.io/github/stars/benedekrozemberczki/shapley?style=social) | "a Python library for evaluating binary classifiers in a machine learning ensemble.” |
| [sklearn-expertsys](https://github.com/tmadl/sklearn-expertsys)-![](https://img.shields.io/github/stars/tmadl/sklearn-expertsys?style=social) | "a scikit-learn compatible wrapper for the Bayesian Rule List classifier developed by Letham et al., 2015, extended by a minimum description length-based discretizer (Fayyad & Irani, 1993) for continuous data, and by an approach to subsample large datasets for better performance.” |
| [skope-rules](https://github.com/scikit-learn-contrib/skope-rules)-![](https://img.shields.io/github/stars/scikit-learn-contrib/skope-rules?style=social) | "a Python machine learning module built on top of scikit-learn and distributed under the 3-Clause BSD license.” |
| [solas-ai-disparity](https://github.com/SolasAI/solas-ai-disparity)-![](https://img.shields.io/github/stars/SolasAI/solas-ai-disparity?style=social) | "a collection of tools that allows modelers, compliance, and business stakeholders to test outcomes for bias or discrimination using widely accepted fairness metrics.” |
| [Super-sparse Linear Integer models - SLIMs](https://github.com/ustunb/slim-python)-![](https://img.shields.io/github/stars/ustunb/slim-python?style=social) | "a package to learn customized scoring systems for decision-making problems.” |
| [tensorflow/fairness-indicators](https://github.com/tensorflow/fairness-indicators)-![](https://img.shields.io/github/stars/tensorflow/fairness-indicators?style=social) | "designed to support teams in evaluating, improving, and comparing models for fairness concerns in partnership with the broader Tensorflow toolkit.” |
| [tensorflow/lattice](https://github.com/tensorflow/lattice)-![](https://img.shields.io/github/stars/tensorflow/lattice?style=social) | "a library that implements constrained and interpretable lattice based models. It is an implementation of Monotonic Calibrated Interpolated Look-Up Tables in TensorFlow.” |
| [tensorflow/lucid](https://github.com/tensorflow/lucid)-![](https://img.shields.io/github/stars/tensorflow/lucid?style=social) | "a collection of infrastructure and tools for research in neural network interpretability.” |
| [tensorflow/model-analysis](https://github.com/tensorflow/model-analysis)-![](https://img.shields.io/github/stars/tensorflow/model-analysis?style=social) | "a library for evaluating TensorFlow models. It allows users to evaluate their models on large amounts of data in a distributed manner, using the same metrics defined in their trainer. These metrics can be computed over different slices of data and visualized in Jupyter notebooks.” |
| [tensorflow/model-card-toolkit](https://github.com/tensorflow/model-card-toolkit)-![](https://img.shields.io/github/stars/tensorflow/model-card-toolkit?style=social) | "streamlines and automates generation of Model Cards, machine learning documents that provide context and transparency into a model's development and performance. Integrating the MCT into your ML pipeline enables you to share model metadata and metrics with researchers, developers, reporters, and more.” |
| [tensorflow/model-remediation](https://github.com/tensorflow/model-remediation)-![](https://img.shields.io/github/stars/tensorflow/model-remediation?style=social) | "a library that provides solutions for machine learning practitioners working to create and train models in a way that reduces or eliminates user harm resulting from underlying performance biases.” |
| [tensorflow/privacy](https://github.com/tensorflow/privacy)-![](https://img.shields.io/github/stars/tensorflow/privacy?style=social) | "the source code for TensorFlow Privacy, a Python library that includes implementations of TensorFlow optimizers for training machine learning models with differential privacy. The library comes with tutorials and analysis tools for computing the privacy guarantees provided.” |
| [tensorflow/tcav](https://github.com/tensorflow/tcav)-![](https://img.shields.io/github/stars/tensorflow/tcav?style=social) | "Testing with Concept Activation Vectors (TCAV) is a new interpretability method to understand what signals your neural networks models uses for prediction.” |
| [tensorfuzz](https://github.com/brain-research/tensorfuzz)-![](https://img.shields.io/github/stars/brain-research/tensorfuzz?style=social) | "a library for performing coverage guided fuzzing of neural networks.” |
| [TensorWatch](https://github.com/microsoft/tensorwatch)-![](https://img.shields.io/github/stars/microsoft/tensorwatch?style=social) | "a debugging and visualization tool designed for data science, deep learning and reinforcement learning from Microsoft Research. It works in Jupyter Notebook to show real-time visualizations of your machine learning training and perform several other key analysis tasks for your models and data.” |
| [text_explainability](https://text-explainability.readthedocs.io/) | "text_explainability provides a generic architecture from which well-known state-of-the-art explainability approaches for text can be composed.” |
| [text_sensitivity](https://text-sensitivity.readthedocs.io/) | "Uses the generic architecture of text_explainability to also include tests of safety (how safe it the model in production, i.e. types of inputs it can handle), robustness (how generalizable the model is in production, e.g. stability when adding typos, or the effect of adding random unrelated data) and fairness (if equal individuals are treated equally by the model, e.g. subgroup fairness on sex and nationality).” |
| [TextFooler](https://github.com/jind11/TextFooler)-![](https://img.shields.io/github/stars/jind11/TextFooler?style=social) | "A Model for Natural Language Attack on Text Classification and Inference" |
| [tf-explain](https://github.com/sicara/tf-explain)-![](https://img.shields.io/github/stars/sicara/tf-explain?style=social) | "Implements interpretability methods as Tensorflow 2.x callbacks to ease neural network's understanding.” |
| [themis-ml](https://github.com/cosmicBboy/themis-ml)-![](https://img.shields.io/github/stars/cosmicBboy/themis-ml?style=social) | "A Python library built on top of pandas and sklearnthat implements fairness-aware machine learning algorithms.” |
| [Themis](https://github.com/LASER-UMASS/Themis)-![](https://img.shields.io/github/stars/LASER-UMASS/Themis?style=social) | "A testing-based approach for measuring discrimination in a software system.” |
| [TorchUncertainty](https://github.com/torch-uncertainty/torch-uncertainty)-![](https://img.shields.io/github/stars/torch-uncertainty/torch-uncertainty?style=social) | "A package designed to help you leverage uncertainty quantification techniques and make your deep neural networks more reliable.” |
| [treeinterpreter](https://github.com/andosa/treeinterpreter)-![](https://img.shields.io/github/stars/andosa/treeinterpreter?style=social) | "Package for interpreting scikit-learn's decision tree and random forest predictions.” |
| [TRIAGE](https://github.com/seedatnabeel/TRIAGE)-![](https://img.shields.io/github/stars/seedatnabeel/TRIAGE?style=social) | "This repository contains the implementation of TRIAGE, a "Data-Centric AI" framework for data characterization tailored for regression.” |
| [woe](https://github.com/boredbird/woe)-![](https://img.shields.io/github/stars/boredbird/woe?style=social) | "Tools for WoE Transformation mostly used in ScoreCard Model for credit rating.” |
| [xai](https://github.com/EthicalML/xai)-![](https://img.shields.io/github/stars/EthicalML/xai?style=social) | "A Machine Learning library that is designed with AI explainability in its core.” |
| [xdeep](https://github.com/datamllab/xdeep)-![](https://img.shields.io/github/stars/datamllab/xdeep?style=social) | "An open source Python library for Interpretable Machine Learning.” |
| [XGBoost](http://xgboost.readthedocs.io/en/latest/) | "an optimized distributed gradient boosting library designed to be highly efficient, flexible and portable.” |
| [xplique](https://github.com/deel-ai/xplique)-![](https://img.shields.io/github/stars/deel-ai/xplique?style=social) | "A Python toolkit dedicated to explainability. The goal of this library is to gather the state of the art of Explainable AI to help you understand your complex neural network models.” |
| [FG Data Profiling (formerly ydata-profiling)](https://github.com/Data-Centric-AI-Community/fg-data-profiling)-![](https://img.shields.io/github/stars/Data-Centric-AI-Community/fg-data-profiling?style=social) | "Provides automated data-quality profiling and exploratory data analysis for pandas and Spark DataFrames." |
| [yellowbrick](https://github.com/DistrictDataLabs/yellowbrick)-![](https://img.shields.io/github/stars/DistrictDataLabs/yellowbrick?style=social) | "A suite of visual diagnostic tools called "Visualizers" that extend the scikit-learn API to allow human steering of the model selection process.” |

#### R

| Name | Description |
|------|-------------|
| [ALEPlot](https://cran.r-project.org/web/packages/ALEPlot/index.html) | "Visualizes the main effects of individual predictor variables and their second-order interaction effects in black-box supervised learning models."  |
| [arules](https://cran.r-project.org/web/packages/arules/index.html) | "Provides the infrastructure for representing, manipulating and analyzing transaction data and patterns (frequent itemsets and association rules). Also provides C implementations of the association mining algorithms Apriori and Eclat. Hahsler, Gruen and Hornik (2005)." |
| [Causal SVM](https://github.com/shangtai/githubcausalsvm)-![](https://img.shields.io/github/stars/shangtai/githubcausalsvm?style=social) | "We present a new machine learning approach to estimate whether a treatment has an effect on an individual, in the setting of the classical potential outcomes framework with binary outcomes." |
| [DALEX](https://github.com/ModelOriented/DALEX)-![](https://img.shields.io/github/stars/ModelOriented/DALEX?style=social) | "moDel Agnostic Language for Exploration and eXplanation." |
| [DALEXtra: Extension for 'DALEX' Package](https://cran.r-project.org/web/packages/DALEXtra/index.html) | "Provides wrapper of various machine learning models." |
| [DrWhyAI](https://github.com/ModelOriented/DrWhy)-![](https://img.shields.io/github/stars/ModelOriented/DrWhy?style=social) | "DrWhy is [a] collection of tools for eXplainable AI (XAI). It's based on shared principles and simple grammar for exploration, explanation and visualisation of predictive models." |
| [elasticnet](https://cran.r-project.org/web/packages/elasticnet/index.html) | "Provides functions for fitting the entire solution path of the Elastic-Net and also provides functions for doing sparse PCA." |
| [Explainable Boosting Machine - EBM/GA2M](https://cran.r-project.org/web/packages/interpret/index.html) | "Package for training interpretable machine learning models." |
| [ExplainPrediction](https://github.com/rmarko/ExplainPrediction)-![](https://img.shields.io/github/stars/rmarko/ExplainPrediction?style=social) | "Generates explanations for classification and regression models and visualizes them." |
| [fairmodels](https://github.com/ModelOriented/fairmodels)-![](https://img.shields.io/github/stars/ModelOriented/fairmodels?style=social) | "Flexible tool for bias detection, visualization, and mitigation. Use models explained with DALEX and calculate fairness classification metrics based on confusion matrices using fairness_check() or try newly developed module for regression models using fairness_check_regression()." |
| [fairness](https://cran.r-project.org/web/packages/fairness/index.html) | "Offers calculation, visualization and comparison of algorithmic fairness metrics." |
| [fastshap](https://github.com/bgreenwell/fastshap)-![](https://img.shields.io/github/stars/bgreenwell/fastshap?style=social) | "The goal of fastshap is to provide an efficient and speedy approach (at least relative to other implementations) for computing approximate Shapley values, which help explain the predictions from any machine learning model." |
| [featureImportance](https://github.com/giuseppec/featureImportance)-![](https://img.shields.io/github/stars/giuseppec/featureImportance?style=social) | "An extension for the mlr package and allows to compute the permutation feature importance in a model-agnostic manner." |
| [flashlight](https://github.com/mayer79/flashlight)-![](https://img.shields.io/github/stars/mayer79/flashlight?style=social) | "The goal of this package is [to] shed light on black box machine learning models." |
| [forestmodel](https://cran.r-project.org/web/packages/forestmodel/index.html) | "Produces forest plots using 'ggplot2' from models produced by functions such as stats::lm(), stats::glm() and survival::coxph()." |
| [fscaret](https://cran.r-project.org/web/packages/fscaret/) | "Automated feature selection using variety of models provided by 'caret' package." |
| [gam](https://cran.r-project.org/web/packages/gam/index.html) | "Functions for fitting and working with generalized additive models, as described in chapter 7 of "Statistical Models in S" (Chambers and Hastie (eds), 1991), and "Generalized Additive Models" (Hastie and Tibshirani, 1990)." |
| [glm2](https://cran.r-project.org/web/packages/glm2/) | "Fits generalized linear models using the same model specification as glm in the stats package, but with a modified default fitting method that provides greater stability for models that may fail to converge using glm." |
| [glmnet](https://cran.r-project.org/web/packages/glmnet/index.html) | "Extremely efficient procedures for fitting the entire lasso or elastic-net regularization path for linear regression, logistic and multinomial regression models, Poisson regression, Cox model, multiple-response Gaussian, and the grouped multinomial regression." |
| [H2O-3 Monotonic GBM](http://docs.h2o.ai/h2o/latest-stable/h2o-r/docs/reference/h2o.gbm.html) | "Builds gradient boosted classification trees and gradient boosted regression trees on a parsed data set." |
| [H2O-3 Penalized Generalized Linear Models](http://docs.h2o.ai/h2o/latest-stable/h2o-r/docs/reference/h2o.glm.html) | "Fits a generalized linear model, specified by a response variable, a set of predictors, and a description of the error distribution." |
| [H2O-3 Sparse Principal Components](http://docs.h2o.ai/h2o/latest-stable/h2o-r/docs/reference/h2o.glrm.html) | "Builds a generalized low rank decomposition of an H2O data frame." |
| [iBreakDown](https://github.com/ModelOriented/iBreakDown)-![](https://img.shields.io/github/stars/ModelOriented/iBreakDown?style=social) | "A model agnostic tool for explanation of predictions from black boxes ML models."|
| [ICEbox: Individual Conditional Expectation Plot Toolbox](https://cran.r-project.org/web/packages/ICEbox/index.html) | "Implements Individual Conditional Expectation (ICE) plots, a tool for visualizing the model estimated by any supervised learning algorithm."|
| [iml](https://github.com/christophM/iml)-![](https://img.shields.io/github/stars/christophM/iml?style=social) | "An R package that interprets the behavior and explains predictions of machine learning models."|
| [ingredients](https://github.com/ModelOriented/ingredients)-![](https://img.shields.io/github/stars/ModelOriented/ingredients?style=social) | "A collection of tools for assessment of feature importance and feature effects."|
| [interpret: Fit Interpretable Machine Learning Models](https://cran.r-project.org/web/packages/interpret/index.html) | "Package for training interpretable machine learning models."|
| [lightgbmExplainer](https://github.com/lantanacamara/lightgbmExplainer)-![](https://img.shields.io/github/stars/lantanacamara/lightgbmExplainer?style=social) | "An R package that makes LightGBM models fully interpretable."|
| [lime](https://github.com/thomasp85/lime)-![](https://img.shields.io/github/stars/thomasp85/lime?style=social) | "R port of the Python lime package."|
| [live](https://cran.r-project.org/web/packages/live/index.html) | "Helps to understand key factors that drive the decision made by complicated predictive model (black box model)."|
| [mcr](https://github.com/aaronjfisher/mcr)-![](https://img.shields.io/github/stars/aaronjfisher/mcr?style=social) | "An R package for Model Reliance and Model Class Reliance."|
| [modelDown](https://cran.r-project.org/web/packages/modelDown/index.html) | "Website generator with HTML summaries for predictive models."|
| [modelOriented](https://github.com/ModelOriented)-![](https://img.shields.io/github/stars/ModelOriented?style=social) | GitHub repositories of Warsaw-based MI².AI. |
| [modelStudio](https://github.com/ModelOriented/modelStudio)-![](https://img.shields.io/github/stars/ModelOriented/modelStudio?style=social) | "Automates the explanatory analysis of machine learning predictive models."|
| [Monotonic](http://xgboost.readthedocs.io/en/latest/tutorials/monotonic.html) [XGBoost](http://xgboost.readthedocs.io/en/latest/) | Enforces consistent, directional relationships between features and predicted outcomes, enhancing model performance by aligning with prior data expectations. |
| [quantreg](https://cran.r-project.org/web/packages/quantreg/index.html) | "Estimation and inference methods for models for conditional quantile functions." |
| [rpart](https://cran.r-project.org/web/packages/rpart/index.html) | "Recursive partitioning for classification, regression and survival trees." |
| [RuleFit](http://statweb.stanford.edu/~jhf/R_RuleFit.html) | "Implements the learning method and interpretational tools described in *Predictive Learning via Rule Ensembles*." |
| [Scalable Bayesian Rule Lists -SBRL](https://users.cs.duke.edu/~cynthia/code/sbrl_1.0.tar.gz) | A more scalable implementation of Bayesian rule list from the Rudin group at Duke. |
| [shapFlex](https://github.com/nredell/shapFlex)-![](https://img.shields.io/github/stars/nredell/shapFlex?style=social) | Computes stochastic Shapley values for machine learning models to interpret them and evaluate fairness, including causal constraints in the feature space. |
| [shapleyR](https://github.com/redichh/ShapleyR)-![](https://img.shields.io/github/stars/redichh/ShapleyR?style=social) | "An R package that provides some functionality to use mlr tasks and models to generate shapley values." |
| [shapper](https://cran.r-project.org/web/packages/shapper/index.html) | "Provides SHAP explanations of machine learning models." |
| [smbinning](https://cran.r-project.org/web/packages/smbinning/index.html) | "A set of functions to build a scoring model from beginning to end." |
| [vip](https://github.com/koalaverse/vip)-![](https://img.shields.io/github/stars/koalaverse/vip?style=social) | "An R package for constructing variable importance plots (VIPs)." |
| [xgboostExplainer](https://github.com/AppliedDataSciencePartners/xgboostExplainer)-![](https://img.shields.io/github/stars/AppliedDataSciencePartners/xgboostExplainer?style=social) | "An R package that makes xgboost models fully interpretable. |

## Archived

### Official Policy, Frameworks, and Guidance

For official government files pertaining to responsible AI practices that have been taken offline, we provide Wayback Machine mirror links below. If a document is still available on its original official domain, it can currently be found in its respective subsection above, although it may later be incorporated into this list. Documents may be removed for various reasons (whether political or through routine updates), but archiving them ensures they remain accessible for historical reference. If you're a researcher who finds a dead link to an older version of a government document or one that has altogether been deleted without comment, please feel free to submit a pull request drawing our attention to it and we'll consider it for inclusion. Where possible, we provide links to what appear to be the most recent URLs that governments may want the public to access.

* [Artificial Intelligence and Worker Well-Being: Principles and Best Practices for Developers and Employers](https://web.archive.org/web/20250205182942/https://www.dol.gov/sites/dolgov/files/general/ai/AI-Principles-Best-Practices.pdf) | United States, Department of Labor, archived February 5, 2025
* [Blueprint for an AI Bill of Rights: Making Automated Systems Work for the American People, HTML](https://web.archive.org/web/20250119213350/https://www.whitehouse.gov/ostp/ai-bill-of-rights/) | United States, The White House, Office of Science and Technology Policy, October 4, 2022, archived January 20, 2025
* [Blueprint for an AI Bill of Rights: Making Automated Systems Work for the American People, PDF](https://web.archive.org/web/20250119213350/https://www.whitehouse.gov/ostp/ai-bill-of-rights/) | United States, The White House, Office of Science and Technology Policy, October 4, 2022, archived January 20, 2025
* [CISA Roadmap for Artificial Intelligence 2023 2024](https://web.archive.org/web/20250221181621/https://www.cisa.gov/sites/default/files/2023-11/2023-2024_CISA-Roadmap-for-AI_508c.pdf) | United States, Cybersecurity and Infrastructure Security Agency, November 2023
* [Data Availability and Transparency Act 2022](https://web.archive.org/web/20240314232025/https://www.datacommissioner.gov.au/law/dat-act)| Australia, Office of the National Data Commissioner, April 1, 2022, archived March 14, 2024
* [Developing Financial Sector Resilience in a Digital World: Selected Themes in Technology and Related Risks](https://web.archive.org/web/20230802000841/https://www.osfi-bsif.gc.ca/Eng/Docs/tchrsk.pdf) | Canada, Office of the Superintendent of Financial Institutions of Canada, September 2020, archived August 2, 2023
* [Executive Order on the Safe, Secure, and Trustworthy Development and Use of Artificial Intelligence](https://web.archive.org/web/20250120132537/https://www.whitehouse.gov/briefing-room/presidential-actions/2023/10/30/executive-order-on-the-safe-secure-and-trustworthy-development-and-use-of-artificial-intelligence/) | United States, The White House, October 30, 2023, archived January 20, 2025
* [FACT SHEET: Biden-⁠Harris Administration Announces New AI Actions and Receives Additional Major Voluntary Commitment on AI](https://web.archive.org/web/20250120101805/https://www.whitehouse.gov/briefing-room/statements-releases/2024/07/26/fact-sheet-biden-harris-administration-announces-new-ai-actions-and-receives-additional-major-voluntary-commitment-on-ai/) | United States, The White House, July 26, 2024, archived January 20, 2025
* [FACT SHEET: Biden-⁠Harris Administration Outlines Coordinated Approach to Harness Power of AI for U.S. National Security](https://web.archive.org/web/20250119050242/https://www.whitehouse.gov/briefing-room/statements-releases/2024/10/24/fact-sheet-biden-harris-administration-outlines-coordinated-approach-to-harness-power-of-ai-for-u-s-national-security/) | United States, The White House, October 24, 2024, archived January 19, 2025
* [FACT SHEET: Biden-⁠Harris Administration Secures Voluntary Commitments from Leading Artificial Intelligence Companies to Manage the Risks Posed by AI](https://web.archive.org/web/20250120131235/https://www.whitehouse.gov/briefing-room/statements-releases/2023/07/21/fact-sheet-biden-harris-administration-secures-voluntary-commitments-from-leading-artificial-intelligence-companies-to-manage-the-risks-posed-by-ai/) | United States, The White House, July 21, 2023, archived January 20, 2025
* [FACT SHEET: Biden-⁠Harris Administration Takes New Steps to Advance Responsible Artificial Intelligence Research, Development, and Deployment](https://web.archive.org/web/20250117044009/https://www.whitehouse.gov/briefing-room/statements-releases/2023/05/23/fact-sheet-biden-harris-administration-takes-new-steps-to-advance-responsible-artificial-intelligence-research-development-and-deployment/) | United States, The White House, May 23, 2023, archived January 17, 2025
* [FACT SHEET: President Biden Issues Executive Order on Safe, Secure, and Trustworthy Artificial Intelligence](https://web.archive.org/web/20250118214923/https://www.whitehouse.gov/briefing-room/statements-releases/2023/10/30/fact-sheet-president-biden-issues-executive-order-on-safe-secure-and-trustworthy-artificial-intelligence/) | United States, The White House, October 30, 2023, archived January 18, 2025
* [Federal Register of Legislation, Data Availability and Transparency Act 2022](https://www.legislation.gov.au/C2022A00011/latest/text)
* [Generative Artificial Intelligence Lexicon](https://web.archive.org/web/20240926203350/https://www.ai.mil/lexicon_ai_terms.html) | United States, Department of Defense, Chief Digital and Artificial Intelligence Office (CDAO), archived September 26, 2024
* [Generative Artificial Intelligence Risk Assessment SIMM 5305-F](https://web.archive.org/web/20240524154534/https://cdt.ca.gov/wp-content/uploads/2024/03/SIMM-5305-F-Generative-Artificial-Intelligence-Risk-Assessment-FINAL.pdf) | State of California, Department of Technology, Office of Information Security, March 2024, archived May 24, 2024
  * [Generative Artificial Intelligence Risk Assessment SIMM 5305-F February 2025 update](https://cdt.ca.gov/wp-content/uploads/2025/01/SIMM-5305-F-GenAI-Risk-Assessment-2025_0131-final.pdf)
* [Guidelines on the Application of Republic Act No. 10173 or the Data Privacy Act of 2012 DPA, Its Implementing Rules and Regulations, and the Issuances of the Commission to Artificial Intelligence Systems Processing Personal Data NPC Advisory No. 2024-04](https://web.archive.org/web/20250112215325/https://privacy.gov.ph/wp-content/uploads/2024/12/Advisory-2024.12.19-Guidelines-on-Artificial-Intelligence-w-SGD.pdf) | Philippines, National Privacy Commission, December 19, 2024, archived January 12, 2025
* [Introducing the DATA Scheme](https://www.datacommissioner.gov.au/the-data-scheme)
* [M-21-06 Memorandum for the Heads of Executive Departments and Agencies, Guidance for Regulation of Artificial Intelligence Applications](https://web.archive.org/web/20250118013159/https://www.whitehouse.gov/wp-content/uploads/2020/11/M-21-06.pdf) | United States, Executive Office of the President, Office of Management and Budget, November 17, 2020, archived January 18, 2025
* [M-24-18 Memorandum for the Heads of Executive Departments and Agencies, Advancing the Responsible Acquisition of Artificial Intelligence in Government](https://web.archive.org/web/20250118023352/https://www.whitehouse.gov/wp-content/uploads/2024/10/M-24-18-AI-Acquisition-Memorandum.pdf) | United States, Executive Office of the President, Office of Management and Budget, September 24, 2024, archived January 18, 2025
* [Memorandum on Advancing the United States’ Leadership in Artificial Intelligence; Harnessing Artificial Intelligence to Fulfill National Security Objectives; and Fostering the Safety, Security, and Trustworthiness of Artificial Intelligence](https://web.archive.org/web/20250116072308/https://www.whitehouse.gov/briefing-room/presidential-actions/2024/10/24/memorandum-on-advancing-the-united-states-leadership-in-artificial-intelligence-harnessing-artificial-intelligence-to-fulfill-national-security-objectives-and-fostering-the-safety-security/) | United States, The White House, October 24, 2024, archived January 16, 2025
* [National Artificial Intelligence Research and Development Strategic Plan 2023 Update](https://web.archive.org/web/20250116083052/https://www.whitehouse.gov/wp-content/uploads/2023/05/National-Artificial-Intelligence-Research-and-Development-Strategic-Plan-2023-Update.pdf) | United States, Executive Office of the President, National Science and Technology Council, Select Committee on Artificial Intelligence, May 2023, archived January 16, 2025
* [National Science and Technology Council](https://web.archive.org/web/20250118020849/https://www.whitehouse.gov/ostp/ostps-teams/nstc/) | United States, The White House, Office of Science and Technology Policy, January 16, 2021, archived January 18, 2025
* [Office of Science and Technology Policy](https://web.archive.org/web/20250120110259/https://www.whitehouse.gov/ostp/) | United States, The White House, Office of Science and Technology Policy, January 13, 2021, archived January 20, 2025
* [Supervisory Guidance on Model Risk Management](https://www.fdic.gov/news/financial-institution-letters/2017/fil17022a.pdf) | ( United States, Federal Deposit Insurance Corporation, archived February 13, 2024
 * [Aiming for truth, fairness, and equity in your company’s use of AI](https://web.archive.org/web/20250117235232/https://www.ftc.gov/business-guidance/blog/2021/04/aiming-truth-fairness-equity-your-companys-use-ai) | United States, Federal Trade Commission, Elisa Jillson, April 19, 2021, archived January 17, 2025
* [Using Artificial Intelligence and Algorithms](https://web.archive.org/web/20240115210007/https://www.ftc.gov/business-guidance/blog/2020/04/using-artificial-intelligence-and-algorithms) | United States, Federal Trade Commission, Andrew Smith, April 8, 2020, archived January 15, 2024
* [Validation of Employee Selection Procedures](https://web.archive.org/web/20250103095140/https://www.dol.gov/agencies/ofccp/faqs/employee-selection-procedures) | Office of Federal Contract Compliance Programs (archived)
