# Mia-Platform: Privacy Policy

> DRAFT of 16 December 2026, for review by MIA's legal team and Data Protection Officer. Not in force.
> Every `[CONFIRM: …]` must be resolved, and this note removed, before publication.

Last updated: [CONFIRM: publication date]

This policy explains how personal data is handled when you use **Mia-Platform** and the **Mia-Platform plugin and
connector** for AI assistants such as Claude. It is provided under Articles 13 and 14 of Regulation (EU)
2016/679 ("GDPR"). Our website, www.mia-platform.eu, has its own
[Privacy & Cookie Policy](https://www.mia-platform.eu/legal/privacy-cookie-policy).

In this document, "Mia-Platform" means the products we host for you: the **AI app-building service** (the sandbox, its web
app, and the server the plugin connects to), **Console**, **Catalog** and **AI Foundry**. Some parts of this policy apply
only to the app-building service, and say so.

## 1. Who is responsible for your data

**MIA s.r.l.** ("MIA", "we"), Via Leopardi 8, Milan, Italy, VAT No. 08045100966.

- Privacy requests and Data Protection Officer: **privacy@mia-platform.eu**

We act in two roles:

- **Controller** for the data we need to run Mia-Platform: your account, security, usage counters and support.
- **Processor** for the personal data you or your organization put in your projects, databases, files and apps. Your
  organization (or you, if you use Mia-Platform on your own) is the controller of that data, and we process it on its
  instructions under the data processing agreement we have with every customer.

If your organization gave you access to Mia-Platform, its own privacy notice applies too.

## 2. What we process

| Data | Examples | Where it comes from |
|---|---|---|
| Account | Name, email address, user identifier, organization, roles | You, your organization or its sign-in provider |
| Project content | Code, files, databases, notes, environment variables, secrets, Git history, and any personal data in them | You, your colleagues, the AI assistant acting for you |
| Platform content | Console projects and configuration, Catalog items, AI Foundry agents and prompts, and any personal data in them | You, your colleagues and the systems your organization connects |
| Requests from your AI assistant | The Mia-Platform tools it calls and what it passes to them, such as file content, commands and queries | The AI assistant you connected |
| Conversations with Mia-Platform's own assistant | Messages, files you attach and the text extracted from them, voice you dictate | You, when you use the assistant inside Mia-Platform |
| Activity records | Who created, changed, shared or published a project, when, and with which AI tool or model | Your use of Mia-Platform |
| Connected accounts | Credentials for services you link, such as Git hosts, Atlassian, Google Drive and image registries, and what Mia-Platform reads from them for you | You and those services |
| Technical data | IP address, request times, errors, request traces | Your device and Mia-Platform's systems |
| Usage counters | Daily counts of actions, not linked to a named person | Your use of Mia-Platform |
| Support | The title, text and evidence of a problem report, your name and email, the Mia-Platform version, the AI tool in use, the open project and your role in it | You, or your AI assistant after you agree |

Mia-Platform does not need special categories of personal data (Article 9 GDPR) or data about criminal convictions (Article 10).
Please do not put them in your projects unless your organization's agreement with us allows it.

## 3. Using Mia-Platform from Claude or another AI assistant

- The plugin contains instructions and the address of Mia-Platform's server. It installs no program on your computer.
- You sign in through your browser with your account. We do not receive your password for the AI assistant.
- When the assistant uses a Mia-Platform tool, Mia-Platform receives that request and returns the result, which can include code, files or
  data from your project. Mia-Platform does not receive the rest of your conversation with the assistant.
- The provider of the assistant (Anthropic, for Claude) processes your conversation and the results it receives from Mia-Platform
  under **its own** terms and privacy policy. We do not control that processing.
- You can stop access at any time by disconnecting the connector or removing the plugin. This does not delete your Mia-Platform
  projects.

### AI models inside Mia-Platform

Mia-Platform also has its own assistant, with optional voice, and lets you build agents. We do not supply an AI model of our
own for them. They use the models **your organization chooses and connects**, from providers such as Anthropic, Google or OpenAI,
or your own key where that is allowed.

When you use them, Mia-Platform sends the chosen provider what it needs to answer: your messages, the relevant project content and,
if you use voice, the audio. The provider processes it under its agreement with your organization, in the region your
organization selected. Ask your administrator which providers and regions are in use. If you connect your own key, your
agreement with that provider applies.

## 4. Why we use the data, and our legal bases

| Purpose | Legal basis (GDPR) |
|---|---|
| Provide Mia-Platform: sign-in, projects, previews, sharing, publishing | Performance of a contract, Art. 6(1)(b), or our legitimate interest in serving the organization that gave you access, Art. 6(1)(f) |
| Keep Mia-Platform secure, and prevent and investigate misuse | Legitimate interest, Art. 6(1)(f) |
| Keep activity and AI-use records, so that organizations can govern their projects | Legitimate interest, Art. 6(1)(f) |
| Measure and improve Mia-Platform with counters | Legitimate interest, Art. 6(1)(f) |
| Answer support requests and send service emails | Performance of a contract, Art. 6(1)(b), or legitimate interest, Art. 6(1)(f) |
| Meet legal obligations | Legal obligation, Art. 6(1)(c) |

We do not sell personal data, and we do not use Mia-Platform data for advertising. Mia-Platform makes no decision about you based solely on
automated processing that has legal or similarly significant effects.

**We never use your content or conversations to train AI models**, and we do not allow our service providers to do so. For an
AI provider that your organization or you connect, your agreement with that provider decides how it may use the data.

## 5. Usage counters

This section is about the app-building service. Its usage counters stay in Mia-Platform and are not sent to an analytics company. They set no cookie and do not include what
you type. To count distinct people per day, we compute a keyed hash of your user identifier that changes every day and
is deleted after two days. If your browser sends "Do Not Track" or "Global Privacy Control", the web app sends no usage
events. Some actions are still counted by our servers when they handle your request.

## 6. Who receives the data

- **People you work with.** Members of a project or workspace see its content and activity according to their role. Anyone
  with a public preview link you create can open that preview.
- **Your organization's administrators**, who manage people, plans, backups and activity records.
- **Authorized MIA staff**, where needed to operate, secure and support Mia-Platform.
- **Service providers** that process data for us:

| Provider | Purpose | Location |
|---|---|---|
| Google Cloud | Hosting | Belgium |
| Amazon Web Services | Sending service emails | Ireland |
| Okta | Sign-in | Germany |
| Auth0 | Sign-in for Console, Catalog or AI Foundry | Germany |
| MongoDB Atlas | Databases of Console, Catalog or AI Foundry | Belgium |
| Confluent | Event streaming for Console, Catalog or AI Foundry | Belgium |
| Atlassian | Support portal and problem reports | Ireland |
| OVHcloud, Google Cloud, Amazon Web Services, Microsoft Azure or Oracle Cloud, depending on the environment | Running apps published from Mia-Platform | European regions |

  MIA's general list for its hosted services is on the
  [Subprocessor page](https://docs.mia-platform.eu/info/subprocessor).
- **AI model providers** that your organization or you connect, as described in section 3.
- **Services you connect or publish to**, such as your Git host, Atlassian, Google Drive, custom MCP servers or cloud, at your
  request. You can disconnect them at any time.
- **Authorities**, where the law requires it.

If your organization runs Mia-Platform on its own infrastructure, that organization decides where the data is stored and which
providers are used.

## 7. Transfers outside the European Economic Area

Mia-Platform is hosted in the European Union, and published apps run in European regions. If one of our providers processes
personal data outside the EEA, we rely on an adequacy decision or on the European Commission's Standard Contractual Clauses.

An AI provider that your organization or you connect may process data outside the EEA, depending on the region selected. Your
organization, or you for your own key, is responsible for that choice.

## 8. How long we keep it

| Data | Period |
|---|---|
| Account | While you have access to Mia-Platform, then 6 months |
| Projects and their data | Until you delete them, or your sandbox is deleted |
| Sandbox of a person removed from an organization | 30 days, during which it can be restored, then deleted. It may be kept longer if it contains apps that are still published |
| Copy kept after a project moves to another owner | 14 days by default |
| Backups, where your administrator has enabled them | The period your administrator sets. Backups can outlive the deleted project or sandbox until that period ends |
| AI activity records | 365 days by default |
| Daily hashes used for counting | 2 days |
| Usage counters, not linked to a named person | 400 days by default |
| Conversations with Mia-Platform's own assistant | Until you delete them in **Memories**, or 6 months after your access ends |
| Technical logs and traces | 6 months |
| Support requests and problem reports | 6 months after the request is closed |

We may keep data longer where the law requires it, or to establish, exercise or defend legal claims.

## 9. Security

Connections to Mia-Platform are encrypted in transit with TLS; our
[security measures](https://docs.mia-platform.eu/docs/requirements/installation-guidelines/console/paas/security-measures)
page describes how we protect our hosted services. Each person has a separate sandbox, access depends on roles, and secrets are
stored separately from code. No system is completely secure: if you think your account or data is at risk, write to
**info@mia-platform.eu**.

## 10. Your rights

You can ask for access to your personal data, its correction or deletion, restriction of its processing, and a copy in a
portable format. You can also **object** to processing based on our legitimate interest. Where we rely on consent, you can
withdraw it at any time.

Write to **privacy@mia-platform.eu**. We answer within one month, which the GDPR allows us to extend by two months for
complex requests; we will tell you if so. If the data belongs to your organization's projects, we may pass your request to
that organization, which is its controller.

You can also complain to your data protection authority. In Italy this is the
[Garante per la protezione dei dati personali](https://www.garanteprivacy.it).

## 11. Children

Mia-Platform is a professional tool and is not intended for anyone under 18.

## 12. Changes

We will publish changes on this page and update the date above. We will tell you in Mia-Platform or by email about significant
changes before they apply.
