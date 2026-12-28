# Machine Learning Backend Testing Report

**Project:** Fake Job Posting & Recruitment Fraud Detector  
**Component:** Machine Learning Backend (`backend_ml`)  
**Testing Date:** 28 December 2026  
**Environment:** Windows, Python 3.11.9, pytest 9.2.0  
**API URL:** `http://127.0.0.1:8001`  
**Testing Method:** Manual testing using FastAPI Swagger UI

---

## 1. Introduction

This report covers the testing of the machine learning backend. The main goal was to check whether the API runs properly, loads the required ML models, analyzes job postings, detects suspicious jobs, and handles incorrect inputs.

## 2. Components Tested

- FastAPI application
- EMSCAD fraud detection model
- TF-IDF vectorizer
- Salary benchmark data
- Job analysis API
- Input validation and error handling

## 3. Testing Environment

| Component | Details |
|---|---|
| Operating System | Windows |
| Python | 3.11.9 |
| pytest | 9.2.0 |
| Framework | FastAPI |
| Server | Uvicorn |
| Port | 8001 |
| ML Model | EMSCAD |
| Vectorizer | TF-IDF |
| Testing Tool | FastAPI Swagger UI |

## 4. Test Cases and Results

### ML-HEALTH-001: API Health Check

**Endpoint:** `GET /api/health`

**Purpose:** Check whether the ML API is running and both required model files are loaded.

**Actual Response:**

```json
{
  "success": true,
  "status": "running",
  "emscad_loaded": true,
  "salary_benchmark_loaded": true,
  "artifact_error": null
}
```

**Result: PASS**

The API was running successfully, and both the EMSCAD model and salary benchmark data were loaded.

### ML-PRED-001: Testing a Genuine Job Posting

**Endpoint:** `POST /api/job-analysis`

**Input Details:**
- Job Title: Software Engineer
- Company Profile: Established technology company
- Description: Software development and maintenance
- Requirements: Computer Science degree and programming knowledge
- Salary: 900000
- Experience: 2 years
- Recruitment Fee: No

**Actual Result:**
- HTTP Status: 200
- Prediction: LIKELY_GENUINE
- Overall Status: REVIEW REQUIRED
- Risk Score: 20
- Fraudulent: false
- Salary Status: OUTSIDE_BENCHMARK_RANGE
- Salary Warning: Yes
- Recruitment Fee Flag: false

**Observation:** The model identified the job as likely genuine. However, the salary was outside the expected range, so the system marked it for further review.

**Result: PASS**

### ML-PRED-002: Testing a Fraudulent Job Posting

**Endpoint:** `POST /api/job-analysis`

**Input Details:**
- Job Title: Work From Home - Guaranteed High Income
- Company Profile: Confidential recruitment agency
- Description: High income, no experience required, and a registration fee to get the job.
- Salary: 6000000
- Experience: 0 years
- Recruitment Fee: Yes
- Fee Amount: ₹5,000

**Actual Result:**
- HTTP Status: 200
- Prediction: FRAUDULENT
- Overall Status: HIGH RISK
- Risk Score: 100
- Fraudulent: true
- Salary Status: OUTSIDE_BENCHMARK_RANGE
- Salary Warning: Yes
- Recruitment Fee Flag: true

**Observation:** The model detected the posting as fraudulent. The high salary and registration fee also triggered additional risk warnings.

**Result: PASS**

### ML-VAL-001: Negative Salary Validation

**Endpoint:** `POST /api/job-analysis`

**Input:** Salary = -1000

**Expected Result:** The API should reject a negative salary.

**Actual Result:**
- HTTP Status: 422
- Error: Input should be greater than or equal to 0.

**Observation:** The API correctly rejected the negative salary value.

**Result: PASS**

### ML-VAL-002: Experience Limit Validation

**Endpoint:** `POST /api/job-analysis`

**Input:** Experience = 65 years

**Expected Result:** The API should reject experience values above 60 years.

**Actual Result:**
- HTTP Status: 422
- Error: Input should be less than or equal to 60.

**Observation:** The API correctly rejected the invalid experience value.

**Result: PASS**

### ML-VAL-003: Empty Job Posting Validation

**Endpoint:** `POST /api/job-analysis`

**Input:** All job text fields were left empty.

**Expected Result:** The API should reject an empty job posting.

**Actual Result:**
- HTTP Status: 422
- Error: `Enter at least one job posting text field.`

**Observation:** The API correctly detected that no job information was provided.

**Result: PASS**

## 5. Test Summary

| Test ID | Test Description | HTTP Status | Result |
|---|---|---:|---|
| ML-HEALTH-001 | API Health Check | 200 | PASS |
| ML-PRED-001 | Genuine Job Analysis | 200 | PASS |
| ML-PRED-002 | Fraudulent Job Analysis | 200 | PASS |
| ML-VAL-001 | Negative Salary Validation | 422 | PASS |
| ML-VAL-002 | Experience Limit Validation | 422 | PASS |
| ML-VAL-003 | Empty Posting Validation | 422 | PASS |
| **Total** | **6 Tests** | | **6 PASS** |

## 6. Additional Notes

### Model Compatibility Warning

While starting the ML server, a warning related to scikit-learn version compatibility appeared. The model files were created using scikit-learn 1.7.2, and the installed version may be different.

Even though both models loaded successfully, this warning should be checked to avoid possible compatibility issues in the future.

### Automated Testing

We also ran the following command:

```bash
python -m pytest -v
```

The output showed:

```text
collected 0 items
no tests ran
```

This means there were no automated pytest test cases available in the project. The six tests mentioned in this report were performed manually using Swagger UI.

## 7. Areas for Further Testing

The following areas still need testing:

- Model accuracy and other performance metrics.
- Handling of multiple requests at the same time.
- API performance under heavy traffic.
- Long-running server stability.
- Automated testing using pytest.

The current test results confirm that the sample requests worked as expected, but they do not prove the model's overall accuracy.

## 8. Conclusion

The machine learning backend is running properly. It successfully loaded the required models, analyzed both genuine and fraudulent job examples, and rejected invalid inputs.

All six manual test cases passed successfully.

**Overall Result: 6/6 Tests Passed**

The main things to look into are the scikit-learn compatibility warning and adding automated tests in the future.

---

**Report Status:** Completed  
**Component:** `backend_ml`  
**Project:** Fake Job Posting & Recruitment Fraud Detector