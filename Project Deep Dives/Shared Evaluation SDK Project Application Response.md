# Shared Evaluation SDK Project Application Response

[Evaluation Platform project deep dive](Expedia%20AI%20Evaluation%20Platform.md) · [Details to verify](Expedia%20AI%20Evaluation%20Platform.md#details-filled-in)

### Contents

- [Shared Evaluation SDK Project Application Response](#shared-evaluation-sdk-project-application-response)
  - [Project response](#project-response)
  - [Optional wording for a links field](#optional-wording-for-a-links-field)
  - [Public product references](#public-product-references)

Reusable project-ownership response · November 3, 2026

## Project response

I had primary design and substantial implementation ownership of a shared evaluation platform for Expedia’s production AI agents. I initially chose Kubernetes jobs and Spark because it was an established company pattern, but as more squads worked in parallel, setup friction and local debugging showed that we needed a different developer experience. I redesigned the approach around a Python-native pipeline and SDK that teams could integrate into their own agent repositories. My work included reusable evaluator and runner contracts, candidate-versus-baseline comparisons, provenance and feedback integration, plus adoption in a production itinerary-planning agent. Teams retained ownership of their datasets and domain-specific criteria. Another team got its entire evaluation suite running from the documentation without help from my team, providing concrete qualitative evidence of self-service adoption. The implementation lived in private repositories; I would discuss my design and integration decisions without claiming unverified productivity or business metrics.

## Optional wording for a links field

Implementation code is proprietary. The links below provide public Expedia product context; neither demonstrates the evaluation SDK or establishes my personal authorship.

## Public product references

- [Expedia trip planning — public product context](https://www.expedia.com/why/trip-planning). Related product context for the itinerary-planning story; not proof of the agent backend or evaluation SDK.
- [Expedia Ask Filter — related Expedia product context](https://www.expedia.com/product/ask-filter/). AI Filters and Property Q&A; no claim of personal ownership or contribution.

These pages provide public product context. They do not establish personal authorship, evaluation SDK implementation, backend architecture or performance results. The shared evaluation SDK was built in private repositories; direct contribution evidence remains separate.
