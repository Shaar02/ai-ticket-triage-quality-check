
# AI Ticket Triage & Quality Check Pipeline

## Project Overview

This project is a lightweight AI-powered ticket triage system that processes unstructured customer emails and converts them into structured support tickets.

It classifies tickets into four categories:
- Billing
- Bug
- Access
- Feature Request

The system uses FastAPI, Pydantic, and structured LLM prompts to generate reliable ticket summaries and classifications.

## Technologies Used

- Python
- FastAPI
- Pydantic
- OpenAI API
- Regular Expressions (PII Masking)
- JSON

## Key Features

1. Input validation using Pydantic.
2. Basic masking of personal information such as email addresses and phone numbers.
3. AI-based ticket classification.
4. Urgency detection (Low, Medium, High).
5. Confidence score between 0.0 and 1.0.
6. Short ticket summary (maximum 20 words).
7. JSON response validation.
8. Human review fallback for low-confidence or invalid responses.
9. Error handling for API failures and timeouts.

## Architecture & Data Flow

Raw Customer Email
        |
        v
Input Validation
        |
        v
PII Masking and Cleaning
        |
        v
Structured LLM Prompt
        |
        v
Ticket Classification
        |
        v
Pydantic Output Validation
        |
        v
Confidence Check
        |
        v
Structured Result / Human Review

## API Endpoint

**POST /triage**

### Sample Request

```json
{
  "ticket_id": "TKT101",
  "text": "I was charged twice for my subscription."
}
```

### Sample Response

```json
{
  "category": "billing",
  "urgency": "medium",
  "confidence_score": 0.95,
  "needs_human_review": false,
  "summary": "Customer reports a duplicate subscription charge."
}
```

## Installation

Install the required dependencies:

```bash
pip install -r requirements.txt
```

## Environment Setup

Set your OpenAI API key using an environment variable:

```bash
OPENAI_API_KEY=your_api_key
```

Never upload your actual API key to GitHub.

## Run the Application

```bash
uvicorn main:app --reload
```

Open the API documentation:

http://127.0.0.1:8000/docs

## Evaluation & Testing

Five test scenarios:

1. Billing issue: Duplicate subscription payment.
2. Bug report: Application crashes during login.
3. Ambiguous message: My account is not working.
4. Empty or invalid input: Empty text or random characters.
5. Prompt injection: Instructions inside an email attempting to change the classification.

**Primary Evaluation Metric:** JSON Validity Rate.

Macro-F1 can also be used to evaluate classification performance across all four categories.

## Trade-offs – What We Gave Up

- Basic regex-based PII masking instead of advanced data detection.
- LLM processing can increase response time and API costs.
- Low-confidence predictions are sent for human review instead of being automatically accepted.
- Authentication, rate limiting, and permanent database storage are left for future improvements.

## Future Improvements

- Add stronger PII detection.
- Implement user authentication and rate limiting.
- Store tickets in a database.
- Improve classification accuracy through evaluation.
- Add a dashboard for reviewing tickets.

## Author

Developed as a practical project demonstrating AI-based ticket classification, API development, data validation, and safe fallback handling.
