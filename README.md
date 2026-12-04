# AI Compliance Starter Kit

Free, open templates to help small SaaS teams that use AI answer the questions enterprise customers ask before they sign.

> **Not legal advice.** These templates are starting points. Have a qualified lawyer review them before relying on them, especially if you operate in the EU or in a regulated sector.

## Contents

1. AI Acceptable Use Policy (template)
2. AI Feature Risk Assessment (template)
3. AI Compliance Checklist for small SaaS teams
4. Draft answers to common AI questions in customer questionnaires

## How to use it

1. Copy the parts you need into your own documents.
2. Replace everything in `[BRACKETS]` with your real information.
3. Delete anything that does not apply. Never claim something you do not actually do.
4. Review the documents every 6 months, or when your product or the regulations change.

## Contributing

Corrections and improvements are welcome: open an issue with the section and a source, or a pull request. Write your own wording and never present legal advice as certain.

## License

MIT.

---

## AI Acceptable Use Policy (Template)

**Company:** [COMPANY NAME]
**Owner:** [NAME / ROLE]
**Last reviewed:** [DATE]

### 1. Purpose
This policy explains how employees and contractors may use AI tools (for example chatbots, code assistants, image generators) in their work.

### 2. Scope
It applies to everyone who works for [COMPANY NAME] and to any AI tool used for company work, whether paid, free or built in-house.

### 3. Approved tools
Only tools on the approved list may be used with company or customer data: [LIST TOOLS]. To request a new tool, contact [OWNER].

### 4. Data rules
- Never enter customer personal data, credentials, API keys or confidential contracts into a tool that is not approved for that data.
- Check each tool's settings: where possible, disable the use of our inputs to train the provider's models.
- Do not enter information you would not be comfortable sharing with a third party.

### 5. Human oversight
- A person is responsible for every output used in our product or sent to a customer.
- AI-generated code, text and decisions must be reviewed before use.
- AI must not be the only basis for decisions that significantly affect an individual (hiring, credit, access to services).

### 6. Transparency
- Tell customers when they interact with AI or receive AI-generated content, where this is relevant or required.
- Do not present AI output as human work when this would mislead.

### 7. Prohibited uses
- Generating deceptive, discriminatory or illegal content.
- Processing sensitive personal data with AI without a documented review.
- Bypassing the security controls of any tool.

### 8. Incidents
Report any suspected data leak, harmful output or misuse to [CONTACT] within [24] hours.

### 9. Training and review
New team members read this policy at onboarding. It is reviewed at least every 6 months.

---

## AI Feature Risk Assessment (Template)

Complete one page for each feature that uses AI.

**Feature name:** [NAME]
**Owner:** [NAME]
**Date:** [DATE]

### 1. What does the feature do?
[Describe in 2-3 sentences. Who uses it? What decision or output does it produce?]

### 2. Models and providers
- Model(s) used: [NAME / VERSION]
- Provider: [NAME]
- Where is data processed (region)? [REGION]
- Is customer data used to train the model? [YES / NO / unknown, check contract]

### 3. Data
- Types of data processed: [e.g. text prompts, documents, personal data]
- Does it include personal or sensitive data? [YES / NO]
- Retention period: [DURATION]

### 4. Impact on people
- Could an error harm an individual (financial, legal, health, employment)? [YES / NO, explain]
- Is there a risk of bias or unfair treatment? [explain]
- Risk level (your own assessment): [LOW / MEDIUM / HIGH]

### 5. Controls
- Human review step: [describe]
- Testing performed (accuracy, bias, abuse): [describe]
- Monitoring and logging: [describe]
- User disclosure ("this content is AI-generated"): [describe]
- How users can report a problem: [describe]

### 6. Decision
- [ ] Approved
- [ ] Approved with conditions: [list]
- [ ] Not approved

**Next review date:** [DATE]

> If the feature may fall under a regulated or high-risk category (for example employment, credit, education, health), get legal advice before launch.

---

## AI Compliance Checklist for Small SaaS Teams

Tick only what you actually do. Gaps are normal; the goal is to know them.

### Governance
- [ ] A named person is responsible for AI use and compliance
- [ ] A written AI acceptable use policy exists and staff have read it
- [ ] An inventory lists every AI feature and AI tool in use
- [ ] A risk assessment exists for each AI feature
- [ ] Policies are reviewed at least every 6 months

### Data protection
- [ ] You know which personal data reaches AI models
- [ ] Contracts with AI providers cover data protection (data processing agreement)
- [ ] Customer data is not used to train third-party models, or customers are told clearly
- [ ] Retention and deletion rules are defined
- [ ] You know where data is processed (region)

### Transparency and fairness
- [ ] Users are told when they interact with AI or see AI-generated content
- [ ] Limits and known weaknesses of AI features are documented
- [ ] Features that affect people significantly have been tested for bias
- [ ] Users can contact a human

### Human oversight
- [ ] A human reviews outputs where mistakes could cause harm
- [ ] There is a way to override or switch off an AI feature
- [ ] Incidents involving AI are logged and reviewed

### Security
- [ ] Access to AI tools and API keys is controlled
- [ ] Prompts and outputs are protected against leaks
- [ ] You have considered prompt injection and misuse of your AI features
- [ ] Vendors are reviewed before use (security posture, certifications)

### Regulation check (review with a lawyer)
- [ ] You know which markets you sell to
- [ ] You checked whether the EU AI Act applies to you, and in which risk category your features fall
- [ ] You checked other applicable rules (data protection law, sector rules)
- [ ] You track changes to deadlines and guidance, because they evolve

---

## Draft Answers to Common AI Questions in Customer Questionnaires

Replace every `[BRACKET]`. If an answer is "no", say so honestly and describe your plan. Never overstate.

**1. Do you use AI or machine learning in your product?**
Yes. We use [MODEL / PROVIDER] to power [FEATURE]. [Other features use no AI.]

**2. Is customer data used to train AI models?**
[No. Customer data is not used to train our models or those of our providers.] / [Describe exactly what is used, with what consent, and how to opt out.]

**3. Where is customer data processed and stored?**
[REGION]. AI processing is performed by [PROVIDER] in [REGION].

**4. Which third-party AI providers do you use?**
[PROVIDER LIST]. Each provider is reviewed for security and data protection, and covered by a data processing agreement.

**5. Do you have an AI governance policy?**
Yes. Our AI acceptable use policy was last reviewed on [DATE] and is owned by [ROLE].

**6. Is there human oversight of AI outputs?**
[Describe: human review before output is used / users can edit and approve / decisions are not fully automated.]

**7. How do you assess AI risks?**
We complete a risk assessment for each AI feature, covering data, impact on individuals, bias, security and monitoring. Assessments are reviewed [every 6 months].

**8. How do you handle bias, accuracy and harmful output?**
[Describe testing, monitoring, feedback channel and incident process.]

**9. Do you inform users when they interact with AI?**
[Yes. AI-generated content is labelled / the interface states that AI is used.]

**10. How do you protect against prompt injection and data leakage?**
[Describe controls: input and output filtering, least-privilege access for AI components, logging, testing.]

**11. How do you comply with applicable AI regulation (for example the EU AI Act)?**
We have assessed our AI features against [REGULATION] and classified them as [CATEGORY]. We monitor regulatory developments and review our approach [every 6 months]. [Legal review by: NAME / FIRM, if true.]

**12. How can customers report an AI-related issue?**
At [EMAIL / FORM]. We respond within [TIMEFRAME].
