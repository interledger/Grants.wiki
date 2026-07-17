## Overview

The [Interledger Foundation](https://interledger.org/?ref=github)’s SDK grant program will provide funding to improve the developer experience of [Open Payments](https://openpayments.dev/) by enabling software development kits (SDKs) to be generated from [its OpenAPI document](https://github.com/interledger/open-payments-node/tree/main/packages/openapi). 

SDKs reduce the time and effort required to integrate a web API into an app. However, creating bespoke SDKs in many programming languages requires broad expertise and duplicative maintenance effort. Tools exist to automate the creation and maintenance of SDKs, but do not yet support the latest security features used by Open Payments.

### Call for proposals

Open, high priority call for proposal areas:
* Support for [Rust](https://github.com/microsoft/kiota/issues/4436) and [Ruby](https://github.com/microsoft/kiota#:~:text=Ruby,-%F0%9F%9B%A0%EF%B8%8F) languages in the Kiota SDK generator

October 2026 call for proposal areas:
* Software libraries for [RFC 9421](https://www.rfc-editor.org/rfc/rfc9421.html) HTTP Message Signatures that can be used in Kiota and are not already satisfied by [maintained libraries](https://httpsig.org/)
* Support for GNAP in the [Kiota SDK generator](https://github.com/microsoft/kiota) for PHP, Python, and Go
* Support for [RFC 9421 (HTTP Message Signatures) in curl](https://github.com/curl/curl/discussions/13376)

**Note: This is a _call for proposals_, not a "feature bounty" program.**

Proposal areas awarded [2026-05-25](https://interledger.org/news/sdk-grant-funds-security-features-openapi-specification-and-arazzo-workflow-support-kiota?ref=wiki):
* Support for [RFC 9635](https://www.rfc-editor.org/rfc/rfc9635) Grant Negotiation and Authorization Protocol (GNAP) as a [security scheme](https://spec.openapis.org/oas/latest.html#security-scheme-object) in the [OpenAPI Specification](https://www.openapis.org/)
* Support for GNAP in the [Kiota SDK generator](https://github.com/microsoft/kiota) for C#, TypeScript
* Support for Arazzo Specification in the Kiota SDK generator

## What you need to know

### Who is eligible to apply?

Any individual or organization not subject to [US sanctions](https://ofac.treasury.gov/sanctions-programs-and-country-information).


### What is the timeline for this program?

The call for proposals started 2026-04-01 and will remain open until the grant program budget has been fully awarded. Proposals will be evaluated on an ongoing basis.


### How do I budget my proposal?

Proposals should define a work scope with a plausible, 1–12 month timeline and proportional budget of $5,000–25,000.


### What is the Open Payments API?

[Open Payments](https://openpayments.dev/) is a universal HTTP API for initiating and authorizing a payment on any payment network. Any financial service provider can implement the Open Payments API to enable its customers to use Open Payments. Websites and apps then integrate Open Payments as API clients to facilitate payments on behalf of their customers.


### What is an OpenAPI Specification document?

The [OpenAPI Specification](https://www.openapis.org/) is a formal standard for describing HTTP APIs in a machine-readable format. It’s like documentation, but for other software to read. OpenAPI documents are used in every stage of API development, from design to implementation to testing to deployment to integration.

Open Payments has an official [OpenAPI document](https://github.com/interledger/open-payments-node/tree/main/packages/openapi).


### What is an SDK?

Software development kits (SDKs) make it easier for software developers to use web APIs like Open Payments by providing programming language-specific boilerplate code. This will reduce the effort and time necessary to integrate Open Payments into an app or website. It also reduces the likelihood of software developers introducing bugs in their software related to their use of Open Payments.


### What is Kiota?

[Kiota](https://github.com/microsoft/kiota) is a command line tool that creates well-structured, idiomatic SDKs in multiple programming languages from OpenAPI documents. It also permits language-specific additions when necessary for functionality that cannot be expressed in an OpenAPI document.

[GitHub](https://github.blog/news-insights/product-news/our-move-to-generated-sdks/) uses Kiota for its official SDKs. Microsoft uses Kiota for an API with [20,000 endpoints](https://apisyouwonthate.com/podcast/microsoft-kiota-graph-api-darrel-miller-vincent-biret/).

Kiota is available under a free and open source license ([MIT](https://github.com/microsoft/kiota/blob/main/LICENSE)).


### Do I need to be a maintainer of [FOSS project] to submit a proposal?

You do not need to be a maintainer of the software projects in the scope of this grant program to apply. Your proposal should include engaging with the maintainers to propose your scope of work, gathering their requirements, and how you plan to meet their expectations for your feature to be merged.


### Can I use generative AI/ML/LLMs to complete this work?

Use of generative AI is permitted with disclosure. All use of generative AI must be disclosed in the grant application, reports, and in the pull requests to the projects. Disclosure includes [Badge AI](https://www.badgeai.org/), the models used, and the prompts used.

**Grant applicants are expected to be able to complete all tasks without use of AI tools.** Use of AI is permitted as a tool, not as a replacement for expertise and experience.

Grantees are responsible for thoroughly reviewing 100% of AI-generated output.


### Can I vibecode support for a programming language in Kiota?

Possibly, but this grant program seeks to fund the work of human experts. 

Software developers expect an SDK to use their programming language’s conventions and implement logic similarly to how they would. SDKs generated by Kiota must be idiomatic and technically optimized for each programming language. Therefore, grant proposals must include evidence of the applicant’s expertise with the programming language of their proposal.


### Where can I get more information?

Search for existing questions and then ask in:

1. **[GitHub Discussions](https://github.com/interledger/Grants/discussions?discussions_q=label%3Asdk)**

2. [#cfp-sdk](https://interledger.slack.com/archives/C0AJYTV7B9P) channel in our [community Slack workspace](https://communityinviter.com/apps/interledger/interledger-working-groups-slack)

## [Apply Now](https://submit.interledger.org/submit/aa0c3d75-be6d-42ff-9146-a9826dfbf4f8/view)

## Info box

| Detail                            | Value                                                         |
|-----------------------------------|---------------------------------------------------------------|
| **Grant program name**            | SDK                                                           |
| **Grant program theme**           | software development, standards                               |
| **Call for proposals start date** | 2026-04-01                                                    |
| **Call for proposals close date** | 2026-12-01 or sooner                                          |
| **Application link**              | [submit.interledger.org](https://submit.interledger.org/submit/aa0c3d75-be6d-42ff-9146-a9826dfbf4f8/view) |
| **Grant amount**                  | $5,000–25,000                                                 |
| **Number of awards**              | varies                                                        |
| **Program officer**               | [@jeremiahlee](https://github.com/jeremiahlee/)               |