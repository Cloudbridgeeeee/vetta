# Vetta: proposed AWS architecture

Vetta is designed on AWS so identity images are processed in seconds, each institution's data stays encrypted and isolated in its agreed region, and every decision can be traced.

## Request flow

1. ID and selfie
2. Amazon S3
3. AWS Lambda
4. Textract
5. Rekognition
6. SageMaker AI
7. DynamoDB
8. Analyst review

## Services

### Amazon Textract

**Role:** Read text from ID documents

Extracts fields from NIN slips, voter cards, licences and passports, with confidence scores passed to custom models tuned for Nigerian layouts.

### Amazon Rekognition

**Role:** Compare faces

Compares the selfie with the ID photo and returns a similarity score that is shown to analysts alongside the liveness result.

### Amazon SageMaker AI

**Role:** Train and host liveness, matching and risk models

Hosts the liveness, record-matching and behavioural risk models, retrained on analyst-confirmed cases and evaluated before each release.

### Amazon S3

**Role:** Store images and case evidence

Holds ID images, selfies and case files with encryption at rest, versioning and per-institution prefixes, under agreed retention rules.

### AWS Lambda

**Role:** Run the verification pipeline

Orchestrates each check: calls OCR, liveness and matching, stores the results and routes uncertain cases to review, scaling with sign-up volume.

### Amazon DynamoDB

**Role:** Keep results, decisions and audit events

Stores verification results, analyst decisions and audit events with fast reads for the API and the review workspace.

## Principles

- **Data stays with the institution**. Identity data remains in the AWS region agreed with each customer, isolated from every other institution.
- **Encrypted and retained by rule**. Images and results are encrypted and kept only as long as the agreed retention policy allows.
- **Scales with sign-ups**. Serverless processing handles campaign peaks without idle infrastructure.

## Safeguards

- **People decide**. Vetta scores and flags. A compliance analyst makes every decision to reject a customer, close an account or merge a record.
- **Explainable scores**. Each result shows which fields agreed, the liveness and face match scores, and the reasons for any flag.
- **Flags are not accusations**. A mismatch can come from a spelling variant or a poor photo. Vetta presents evidence, not verdicts.
- **Privacy by default**. Encryption, role-based access, retention limits and a full log of who viewed and decided what.

## MVP scope

We start with a single channel, such as your mobile app or agent network. Vetta runs document, liveness and matching checks on new customers; analysts review every exception, and their decisions tune the thresholds for the next phase.

- ID document OCR for four Nigerian ID types
- Passive liveness and face match
- Matching against your existing customers
- Analyst review queue with notes
- Monthly verification report
