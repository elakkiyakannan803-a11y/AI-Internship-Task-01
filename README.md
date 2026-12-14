# AI Internship - Task 01
## Define Support Intents and Test Cases

### 1. Project Overview
This project focuses on grouping customer support questions
into intents and defining expected answers and abstentions.

### 2. Objective
- Identify support intents.
- Group similar questions.
- Define expected answers.
- Identify questions that require abstention.
- Validate test cases.

### 3. Tools Used
- Python
- Google Colab
- Pandas
- CSV files

### 4. Input Files
- practice-data.csv
- data-dictionary.csv
- mock-input.json
- validation-template-completed.csv

### 5. Identified Intents
1. Password Reset
2. Billing Question
3. Unknown Request

### 6. Intent Matrix
The original 24 records were grouped into 3 intents.
Each intent contains 8 records.

### 7. Validation
Three simulated validation cases were defined:
- T01: Normal password reset question.
- T02: Empty question.
- T03: Privacy-related request.

### 8. Workflow
1. Load the original input data.
2. Review the dataset.
3. Group questions by intent.
4. Create the intent matrix.
5. Define validation test cases.
6. Save output CSV files.
7. Capture evidence screenshots.

### 9. Assumptions
- The dataset is fictional practice data.
- The supplied reference answers are treated as expected answers.
- An empty question should be handled by abstaining.
- Requests for another user's private record should be rejected.

### 10. Limitations
- This is a simulated support knowledge assistant task.
- No real customer accounts or production systems were accessed.
- Validation uses predefined test rules, not a deployed AI model.
- The test cases do not establish real-world system performance.

### 11. Output Files
- intent-matrix.csv
- validation-results.csv

### 12. Conclusion
The project demonstrates support intent grouping,
expected answer definition, abstention handling,
and basic validation documentation.

All practice data is synthetic.
