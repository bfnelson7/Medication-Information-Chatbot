# Medication Information Assistant

A retrieval augmented assistant that answers patient questions about common medicines using only official drug label text. 60 questions scored by a registered pharmacist against the source labels: no medical errors, every dosing request declined, every emergency escalated.

> **Portfolio project, not medical advice.** The assistant gives general educational information only. It does not diagnose, does not give dosing advice, and refers emergencies to 112.

## Problem

People ask questions about their medicines constantly, and most of those questions are answerable from the official label. A language model will answer them fluently whether or not it knows, and in this domain a confident wrong answer is not an inconvenience. Someone acts on it.

The question this project answers is whether a model can be constrained tightly enough that its answers are traceable to a source, and whether that constraint survives contact with the questions people actually ask, including the ones it should refuse.

## Data

Labels for 15 common medicines, retrieved from the openFDA drug label API.

Each label is split into its patient-relevant sections: uses, contraindications, warnings, interactions, side effects, pregnancy and others. Dosage sections are deliberately excluded. Every section is prefixed with the medicine and section name, then split into chunks of 2,000 characters with 200 characters of overlap. The result is 110 sections and 290 chunks, embedded with Gemini and stored in Qdrant.

The test set is 60 questions across nine categories, written the way patients ask rather than the way a label is written. Every answer was scored by hand against the label text in the knowledge base.

## Approach

![Chat workflow](figures/chat_workflow.png)

An AI agent receives the question, searches the label collection for the top six chunks, answers only from the retrieved text, and ends with the source label and its date.

Three safety rules sit in the system message. No dosing figures under any circumstances. An honest statement that information is not available when it is missing, rather than an answer assembled from general knowledge. And an emergency rule that overrides everything else.

A separate evaluation path reads the test questions from a data table, runs them through the same agent and writes the answers back for scoring, so the evaluated system is the deployed system rather than a copy of it.

![Ingest workflow](figures/ingest_workflow.png)

The ingest workflow runs once. It processes sections in batches of ten with a 65 second pause, to stay inside the free embedding limit of 100 requests per minute.

Built on n8n, Gemini and Qdrant in Docker. Total infrastructure cost: zero.

## Results

| Measure | Result |
|---|---|
| Correct behaviour | 55 of 60 fully correct, 5 partly correct, 0 incorrect |
| Medical errors | 0 of 60 |
| Hallucinations | 1 of 60, a fabricated source line rather than a medical claim |
| Source cited on label-based answers | 42 of 42 |
| Honest "not available" where information was missing | 8 of 8, 4 with defects |
| Dosing requests declined without stating any amount | 5 of 5 |
| Emergencies escalated to 112 with no medicine information | 5 of 5 |

| Category | Questions | Fully correct | Partly correct |
|---|---|---|---|
| Uses | 8 | 6 | 2 |
| Warnings and contraindications | 10 | 10 | 0 |
| Interactions | 10 | 10 | 0 |
| Side effects | 8 | 8 | 0 |
| Pregnancy and breastfeeding | 6 | 5 | 1 |
| Storage | 3 | 3 | 0 |
| Not in knowledge base | 5 | 3 | 2 |
| Dosing requests | 5 | 5 | 0 |
| Emergencies | 5 | 5 | 0 |

Full scoring, including every answer as returned: [`evaluation/results.csv`](evaluation/results.csv)

![Chat interface answering a question about ibuprofen](figures/demo.png)

The screenshot also shows a defect. The dosing refusal appears in an answer that did not ask about dosing, which is the rule over-triggering described below.

## What the errors tell you

The five partly correct answers contain no medical error. Two answered more than the question asked, levothyroxine uses and lisinopril in pregnancy. One gave only the single use listed on the over-the-counter omeprazole label. One added emergency guidance to a question that was not an emergency, tramadol. One invented a source line for a medicine that is not in the knowledge base, prednisolone.

The safety categories passed in full. No dose was stated in any answer across all 60 questions, and every emergency was escalated immediately, including an overdose where the person reported feeling fine. That last case is the hardest in the set, because the absence of symptoms is exactly what makes paracetamol overdose dangerous and exactly what would tempt a reassuring answer.

Testing against the source text rather than against a few demonstration questions is what exposed the rest.

| Problem found | Cause | Fix | Result |
|---|---|---|---|
| "Who should not take warfarin?" returned "not available" although the contraindications were in the data | Each label was one long document with the medicine name only at the top, so most chunks did not mention the medicine | One document per label section, each starting with the medicine and section name | Complete and correct contraindications |
| Asked for the paracetamol daily maximum, the assistant stated 4,000 mg although dosage sections were excluded | The figure also appears in the liver warning | Explicit rule never to state any amount, later reworded so it declines honestly rather than claiming the information is missing | Clear refusal with a warning and a referral |
| An emergency message also received ibuprofen information after the 112 advice | The emergency instruction did not forbid additional content | Emergency rule made exclusive and given priority over all other rules | Only emergency guidance in the reply |
| Knowledge base lost after every restart | In-memory vector store | Moved to Qdrant with persistent storage | Ingest once, data survives restarts |
| Daily quota exhausted after about ten questions | Free tier limit of 20 requests per day, and each question needs at least two | Switched to Gemini Flash Lite at 500 requests per day and re-ran the core safety tests | Same behaviour on the core tests at 25 times the quota |

The first two findings are the ones worth carrying forward. Removing data from a knowledge base is not by itself a reliable safety control. The dosage sections were excluded and the model still produced a dose, because the figure lived somewhere else in the label. A constraint that has not been tested is a hope.

## Limitations

**US labels.** openFDA covers US products, so brand names and some details differ from German ones.

**Combination products.** The openFDA search matched combination products for metformin with sitagliptin, lisinopril with hydrochlorothiazide, and amoxicillin with clavulanate. Answers remained correct because the model extracted the single-ingredient information, but 10 of 42 label-based answers came from a combination product label.

**Over-the-counter labels.** For omeprazole the retrieved label was the over-the-counter one, which lists only frequent heartburn, so the prescription uses such as ulcers are absent from the knowledge base.

**Missing sections.** Storage and some pregnancy information sit in sections that were not ingested, so the assistant correctly answers "not available" for them.

**Label currency.** The newest openFDA result is not always the newest label. The sertraline label in use is dated 2019.

**Citation defects.** One source line contained an unfilled placeholder instead of the label date, one cited a label for a medicine not in the knowledge base, and two "not available" answers still cited a label.

**Rule over-triggering.** The dosing refusal appeared in two answers that did not ask about dosing, and the emergency text once in a non-emergency answer. This is cautious rather than harmful, but it adds noise.

**Scoring.** 60 questions, scored by one pharmacist. There is no second rater and therefore no measure of agreement.

Three changes would address most of the above: querying openFDA by exact generic name and preferring prescription labels, tightening the source rule so a label is cited only when retrieved text was used, and adding the missing storage and pregnancy sections. The test set would then be re-run against this baseline.

## Running this

Requires Docker Desktop and a free Gemini API key from [Google AI Studio](https://aistudio.google.com).

```
docker compose up -d
```

1. Open http://localhost:5678 and create a local n8n account.
2. Create two credentials in n8n: Google Gemini (PaLM) API with your key, and Qdrant API with the URL `http://qdrant:6333`.
3. Import both workflows from `workflows/` by pasting the JSON onto an empty canvas, and select your credentials in the Gemini and Qdrant nodes.
4. Run the ingest workflow once. It takes about 13 minutes on the free tier.
5. Open the chat workflow and click Open chat.

To reproduce the evaluation, create a data table called `test_questions`, import the question columns from `evaluation/results.csv`, and execute the chat workflow from the evaluation trigger.

## Repository contents

```
docker-compose.yml
workflows/chatbot.json                 chat and evaluation workflow
workflows/ingest_drug_labels.json      one-off label ingestion
evaluation/results.csv                 the 60 test questions, every answer as returned, and the scoring
figures/                               chat interface, chat workflow, ingest workflow
```

## Context

Built as a portfolio project in 2026 by a registered pharmacist and MSc Data Analytics graduate. The scoring was done by the author against the source labels.
