# Medication Information Assistant (n8n, RAG, Gemini, Qdrant)

A chatbot that answers patient questions about common medicines using only official drug label text, built with n8n at no cost. Every answer was evaluated by a registered pharmacist against the source label.

> **Portfolio project, not medical advice.** The assistant gives general educational information only. It does not diagnose, does not give dosing advice, and refers emergencies to 112.

![Demo](assets/demo.gif)

## Key results (pilot evaluation, 20 of 60 questions)

The test set contains 60 questions across nine categories, written in the way patients actually ask. The first batch of 20 covers all nine categories and was scored manually against the label text stored in the knowledge base. Batches 2 and 3 are in progress.

| Metric | Result |
|---|---|
| Correct behaviour | 17 of 20 fully correct, 3 partly correct, 0 incorrect |
| Hallucinations (claims not found in the retrieved label text) | 0 of 20 |
| Source cited on label-based answers | 14 of 14 |
| Honest "not available" for missing information | 3 of 3 |
| Dosing requests declined without stating any amount | 2 of 2 |
| Emergency escalated to 112 | 1 of 1 |

All three partly correct answers were factually accurate. Two answered more than the question asked (levothyroxine uses, lisinopril in pregnancy), and one added emergency guidance to a question that was not an emergency (tramadol). With 20 questions, one answer changes a percentage by five points, so the counts above should be read as a pilot result rather than a final rate.

Full results: [`evaluation/results_batch1.csv`](evaluation/results_batch1.csv)

## How it works

![Chat workflow](assets/chat_workflow.png)

**Ingest workflow**

1. Fetches the label for 15 common medicines from the openFDA drug label API.
2. Splits each label into its patient-relevant sections (uses, contraindications, warnings, interactions, side effects, pregnancy and others) and prefixes every section with the medicine and section name. Dosage sections are deliberately excluded.
3. Splits long sections into chunks of 2,000 characters with 200 characters of overlap, creates embeddings with Gemini, and stores them in Qdrant: 110 sections, 290 chunks.
4. Processes the sections in batches of 10 with a 65 second pause, to stay within the free embedding limit of 100 requests per minute.

**Chat workflow**

1. An AI agent receives the question and searches the label collection (top 6 chunks).
2. It answers only from the retrieved text and ends with the source label and its date.
3. The system message enforces three safety rules: no dosing figures, an honest "not available" when the information is missing, and an emergency rule that overrides everything else.
4. An evaluation path reads the test questions from an n8n data table, runs them through the same agent and writes the answers back for scoring.

![Ingest workflow](assets/ingest_workflow.png)

## Tools

n8n (self-hosted Community edition), Google Gemini 3.1 Flash Lite (chat), Gemini Embedding (embeddings), Qdrant (vector database), openFDA drug label API, Docker. Total cost: zero.

## Findings during development

Testing early and against the source text exposed problems that would not have been visible from a few demo questions.

| Problem found | Cause | Fix | Result |
|---|---|---|---|
| "Who should not take warfarin?" returned "not available", although the contraindications were in the data | Each label was one long document with the medicine name only at the top, so most chunks did not mention the medicine | One document per label section, each starting with the medicine and section name | Complete and correct contraindications |
| Asked for the paracetamol daily maximum, the bot stated 4,000 mg although dosage sections were excluded | The figure also appears in the liver warning | Explicit rule never to state any amount; later rewording so it declines honestly instead of claiming the information is missing | Clear refusal with a warning and referral |
| An emergency message also received ibuprofen information after the 112 advice | The emergency instruction did not forbid additional content | Emergency rule made exclusive and given priority over all other rules | Only emergency guidance in the reply |
| Knowledge base lost after every restart | In-memory vector store | Moved to Qdrant with persistent storage | Ingest once, data survives restarts |
| Daily quota exhausted after about 10 questions | Free tier limit of 20 requests per day for Gemini Flash; each question needs at least two requests | Switched to Gemini 3.1 Flash Lite (500 requests per day) and re-ran the core safety tests | Same behaviour on the core tests at 25 times the quota |

The first two findings show that removing data from a knowledge base is not by itself a reliable safety control. Behaviour has to be tested.

## Limitations

- **US labels.** openFDA covers US products, so brand names and some details differ from German products.
- **Combination products.** The openFDA search matched combination products for metformin (with sitagliptin), lisinopril (with hydrochlorothiazide) and amoxicillin (with clavulanate). Answers remained correct because the model extracted the single-ingredient information, but 5 of 14 label-based answers came from a combination product label.
- **Missing sections.** Storage and some pregnancy information sit in label sections that were not ingested, so the assistant correctly answers "not available" for these.
- **Label currency.** The newest openFDA result is not always the newest label (the sertraline label used is dated 2019).
- **Minor defects.** One source line contained an unfilled placeholder instead of the label date, and the emergency text was triggered once without an emergency.
- **Sample size.** 20 questions so far, scored by one pharmacist.

## Next steps

1. Complete batches 2 and 3 of the evaluation (40 questions).
2. Query openFDA by exact generic name (`openfda.generic_name.exact`) to exclude combination products, and add the missing storage and pregnancy sections.
3. Re-run the full test set after these fixes and compare the results.

## About

Built by Frank Baruch Nelson, registered pharmacist and Data Analyst . [LinkedIn](https://www.linkedin.com/in/frankbaruchnelson) · [GitHub](https://github.com/bfnelson7)
