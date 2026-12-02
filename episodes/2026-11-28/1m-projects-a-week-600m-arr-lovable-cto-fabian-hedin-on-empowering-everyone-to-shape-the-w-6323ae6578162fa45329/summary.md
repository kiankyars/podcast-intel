# 1M+ Projects a Week, $600M ARR: Lovable CTO Fabian Hedin on Empowering Everyone to Shape the World

- Podcast: The Cognitive Revolution
- Published: 2026-11-28
- Source: https://www.cognitiverevolution.ai/1m-projects-a-week-600m-arr-lovable-cto-fabian-hedin-on-empowering-everyone-to-shape-the-world/
- Relevance: 5/5

Lovable co-founder and CTO Fabian Hedin reports the company’s scale and describes how it routes coding tasks across models, checks generated database access rules and supports enterprise deployment. His usage and revenue figures are management reports rather than audited figures.

**Why it matters:** Lovable is an unusually concrete example of the application layer combining model routing, hosting and security controls. Its reported 800,000 paying users and one billion monthly visits make reliability and inference cost operational questions.

## Signals

- **Lovable’s CTO reports about $600 million in annual recurring revenue, 800,000 paying customers and roughly 400 employees.** [05:19; 05:54; 06:23] _companies_capital_allocation; observation; medium confidence._ Hedin says users have created over 70 million projects, adding around 1.2 million weekly, and those projects receive more than one billion visits per month. He calls the ARR number the latest public figure. The interview gives no customer cohort, churn, margin or audited revenue details.
- **Lovable says it formally checks whether generated database rules permit unintended data access.** [37:15; 37:45] _policy_geopolitics_security; observation; medium confidence._ Hedin describes a scanner that tests access properties and feeds a discovered rule flaw back to the coding agent for repair. He scopes the example to database security rules and says the check runs iteratively. It does not establish formal verification of an entire generated application.
- **Lovable routes work to different model providers and uses smaller fine tuned models for simple edits.** [1:02:06; 1:06:44] _agents_developer_tools; observation; medium confidence._ Hedin describes offline evaluations, model based judging and live product tests. More complex tasks go to stronger models while a simple color change may use a cheaper open model. He says the platform runs millions of sandboxes daily. The episode does not disclose the realized per task cost or quality gain.
- **Lovable’s enterprise work includes mapping generated apps to existing data permissions and audit systems.** [16:53; 20:46] _applications_business_models; observation; medium confidence._ Hedin says a large company may enable many employees to create applications, making permissions and data exposure a central IT concern. The team works with customers to connect applications to existing controls. This is a described deployment approach, without a count of active enterprise accounts.

## Changed Views Or Tensions

- The product’s security checks are part of the platform and can feed fixes back into generated code.

## Follow-Ups

- Track verified ARR, paid retention, project activity and hosting margin at the stated scale.
- Test false negatives in the database access checker and the number of enterprise fixes required after deployment.
