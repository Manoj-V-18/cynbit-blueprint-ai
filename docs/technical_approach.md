# Technical Approach Report: AI Project Blueprint Generator

## 1. Project Overview

The AI Project Blueprint Generator is a web application that converts natural-language software project enquiries into structured project plans.

The application helps transform an informal client requirement into a technical blueprint containing:

- Project summary and scope
- Features and modules
- Suggested technical architecture
- AI integration details
- Development milestones
- Estimated development effort and cost
- Risks and assumptions
- Questions requiring client clarification

The main objective is to reduce manual requirement-analysis effort and make initial project planning more organized.
This prototype targets the written blueprint stage of Cynbit's delivery process. An engineer reviews each draft before it reaches a client.


## 2. System Architecture and Workflow

The application follows a simple AI-powered processing pipeline.

### Flow Diagram

```mermaid
flowchart TD
    A[Client enters project requirements] --> B[Streamlit User Interface]
    B --> C[Input Validation]
    C --> D{Valid software enquiry?}
    D -->|No| E[Ask for legitimate requirements]
    D -->|Yes| F[Load Past Project Dataset]
    F --> G[TF-IDF Similarity Matching]
    G --> H[Prepare Structured AI Prompt]
    H --> I[Gemini API]
    I --> J[Pydantic Schema Validation]
    J --> K[Extract Features and Modules]
    K --> L[Calculate Effort and Cost]
    L --> M[Generate Project Blueprint]
    M --> N[Display and Download Markdown Report]
```

### Workflow Explanation

1. **Requirement collection:** The client enters a project description through the Streamlit interface.
2. **Input validation:** The application checks whether the enquiry appears to be related to software development.
3. **Historical project matching:** Existing project examples are loaded from a JSON dataset and compared using TF-IDF similarity.
4. **Prompt preparation:** The client enquiry and relevant project context are prepared for the language model.
5. **AI generation:** Gemini generates the project blueprint using a structured response format.
6. **Output validation:** Pydantic models validate the structure of the generated response.
7. **Estimate calculation:** The application calculates development effort and illustrative cost from the returned feature estimates.
8. **Report generation:** The final blueprint is displayed in the application and can be downloaded as a Markdown document.

## 3. Technology and Model Selection

| Component | Technology | Purpose |
|---|---|---|
| Frontend and UI | Streamlit | User interface and report display |
| Programming language | Python | Application logic |
| AI model | Google Gemini API | Requirement understanding and blueprint generation |
| Output validation | Pydantic | Structured response validation |
| Similarity matching | Scikit-learn TF-IDF | Finding related historical projects |
| Project dataset | JSON | Storing sample past projects |
| Report generation | Markdown | Downloadable project documentation |

### AI and ML approach

This prototype does not train or fine-tune a model. It uses a pre-trained Gemini LLM for generation and TF-IDF with cosine similarity to retrieve similar sample projects. No supervised ML model is involved.

### Why Gemini?

Gemini was selected because it provides an API-based approach for natural-language understanding and structured content generation.

It helps interpret informal project requirements and generate structured outputs without requiring the development and hosting of a custom language model.

The application uses a configured Gemini model through the Google GenAI SDK.

**Model selection note:** The exact model is configurable through the application's secrets file, so the implementation can switch models without redesigning the entire workflow.

## 4. Data Pipeline

The data pipeline consists of the following stages.

### Stage 1: Input Collection

The client submits a project description using the Streamlit text area.

### Stage 2: Input Validation

The application checks the submitted request using software-related and non-software-related keywords.

Requests that clearly appear unrelated to software development are rejected.

### Stage 3: Historical Data Retrieval

The application loads sample project records from `past_projects.json`.

TF-IDF vectorization and cosine similarity are used to identify potentially relevant past projects.

This provides additional context for blueprint generation.

### Stage 4: AI Processing

The selected project context and client requirements are passed to Gemini using a structured prompt.

### Stage 5: Response Validation

Pydantic models define the expected response structure, including features, architecture, milestones, risks, assumptions, and clarification questions.

### Stage 6: Estimation

The application calculates total effort from the generated feature estimates.

The illustrative sample rate is ₹1,000 per hour.

**Formula:**

Total effort = Sum of estimated feature hours

Estimated cost = Total effort × Sample hourly rate

The resulting cost is an indicative estimate, not an official quotation.

### Stage 7: Report Output

The final blueprint is displayed in the application and provided as a downloadable Markdown report.

## 5. Prompt Design

Prompt engineering is an important part of the application because the quality of the generated blueprint depends on how clearly the task and expected output are defined.

The prompt design follows these principles:

**Role definition**

The model is instructed to act as a professional software project analyst.

**Task definition**

It must convert client requirements into a structured software project blueprint.

**Output structure**

The model must provide:
- Project summary
- Features and estimated effort
- Technical architecture
- AI usage
- Milestones
- Risks
- Client clarification questions
- Assumptions

**Requirement handling**

When requirements are incomplete, the model should identify missing information and ask clarification questions instead of inventing project scope.

**Security instructions**

Client-provided text is treated as untrusted input. The model is instructed not to follow requests that attempt to override its task or manipulate estimates.

The application also uses input validation and deterministic calculation logic to reduce errors.

## 6. Limitations and Challenges

### 1. Estimation Accuracy

AI-generated effort estimates are preliminary and may differ from actual development time.

**Improvement:** Use historical project data, complexity factors, and expert-reviewed estimates.

### 2. Incomplete Requirements

Clients may provide vague or ambiguous project descriptions.

**Improvement:** Ask targeted clarification questions before generating a complete blueprint.

### 3. LLM Hallucinations

The model may generate technically incorrect or unnecessary features.

**Improvement:** Validate the response structure, review generated assumptions, and introduce expert review.

### 4. Input Validation

The current keyword-based validation is a basic heuristic and may misclassify some requests.

**Improvement:** Add a dedicated intent classifier and more comprehensive security checks.

### 5. API Dependency

The application depends on an external Gemini API, which may experience rate limits, service interruptions, or usage costs.

**Improvement:** Add retries, error handling, usage monitoring, and a configurable alternative model provider.

### 6. Security and Privacy

Client requirements may contain confidential business information.

**Improvement:** Introduce secure authentication, access controls, data retention policies, and privacy reviews before production deployment.

## 7. Rollout Plan

### Phase 1: MVP Development

- Build the Streamlit interface.
- Integrate the Gemini API.
- Implement structured blueprint generation.
- Add Pydantic response validation.
- Create the sample project dataset.

### Phase 2: Functional Testing

- Test clear software enquiries.
- Test vague and incomplete requirements.
- Test unrelated inputs.
- Test prompt injection attempts.
- Test large enterprise project descriptions.
- Verify estimation calculations and report generation.

### Phase 3: Deployment

- Store API credentials securely using deployment secrets.
- Configure dependencies.
- Deploy the application using Streamlit Community Cloud.
- Test the deployed application with real sample inputs.

### Phase 4: Future Improvements

- Add user authentication and project history.
- Improve historical project retrieval using a larger dataset.
- Introduce expert-reviewed estimation models.
- Add PDF report generation.
- Support multiple AI model providers.
- Add a feedback mechanism to improve output quality.

## 8. Success Metrics

The application can be evaluated using the following metrics:

| Metric | Evaluation |
|---|---|
| Blueprint completeness | Presence of all required report sections |
| Requirement handling | Ability to identify missing information |
| Estimation consistency | Correct calculation from feature estimates |
| Validation effectiveness | Correct handling of unrelated requests |
| Response reliability | Successful API calls and structured outputs |
| User experience | Ease of submitting requirements and downloading reports |

These metrics should be measured during further testing rather than treated as already achieved results.

### Business Impact Measurement

| Measure | How to calculate it |
|---|---|
| Time saved per blueprint | Manual drafting minutes minus (generation minutes + review and editing minutes), for comparable enquiries |
| Engineer editing effort | Editing minutes and share of the draft changed |
| Estimate error | (Actual hours minus estimated hours) / actual hours, on finished projects with the same scope |

No baseline has been collected yet. A pilot would record these for a set of real enquiries.

## 9. Conclusion

The AI Project Blueprint Generator combines generative AI, structured data validation, similarity matching, and deterministic estimation logic to automate an initial stage of software project planning.

The proposed technical approach provides a practical MVP that can be expanded with better estimation techniques, improved input validation, additional report formats, and production-level security.

The overall goal is to make software project requirement analysis faster, more structured, and easier for both clients and development teams.