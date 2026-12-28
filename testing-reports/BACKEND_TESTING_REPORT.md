# Backend Testing Report

## 1. Overview

The backend of the Fake Job Posting and Recruitment Fraud Detector was tested to verify API functionality, authentication, database operations, ML integration, input validation, and dashboard features.

**Technology used:**
- Node.js
- Express.js
- MongoDB Atlas
- Mongoose
- JWT Authentication
- FastAPI ML Service

## 2. Testing Results

| Test | Description | Result |
|---|---|---|
| BT-01 | User login | PASS |
| BT-02 | JWT authentication | PASS |
| BT-03 | Genuine job analysis | PASS |
| BT-04 | Fraudulent job analysis | PASS |
| BT-05 | Recruitment fee detection | PASS |
| BT-06 | ML API integration | PASS |
| BT-07 | Save analysis in MongoDB | PASS |
| BT-08 | Retrieve saved analysis | PASS |
| BT-09 | Unauthorized access protection | PASS |
| BT-10 | Missing job title validation | PASS |
| BT-11 | Negative salary validation | PASS |
| BT-12 | Invalid experience validation | PASS |
| BT-13 | Missing recruitment fee information | PASS |
| BT-14 | Invalid recruitment fee amount | PASS |
| BT-15 | Dashboard statistics | PASS |
| BT-16 | Analysis history | PASS |
| BT-17 | Pagination page 1 | PASS |
| BT-18 | Pagination page 2 | PASS |
| BT-19 | Negative page handling | PASS |
| BT-20 | Maximum pagination limit | PASS |
| BT-21 | Invalid analysis ID | PASS |
| BT-22 | Dashboard authentication | PASS |
| BT-23 | Backend health check | PASS |
| BT-24 | ML service health check | PASS |

## 3. ML Integration Results

**Genuine job sample**
- Prediction: LIKELY_GENUINE
- Risk score: 20
- Recruitment fee flag: False
- Overall status: REVIEW REQUIRED

**Suspicious job sample**
- Prediction: FRAUDULENT
- Risk score: 100
- Recruitment fee flag: True
- Recruitment fee: ₹5,000
- Overall status: HIGH RISK

Both analysis results were successfully stored in MongoDB.

## 4. Dashboard Testing

The dashboard successfully returned:
- Total jobs analyzed: 2
- Genuine postings: 1
- Potentially fraudulent: 1
- Saved reports: 0

Analysis history and pagination also worked correctly.

## 5. Observations

1. The ML models loaded successfully despite a scikit-learn version compatibility warning.
2. The Express rate-limit package displayed a deprecation warning.
3. The genuine-job test used ₹9,00,000 as a monthly salary, which triggered a salary warning. The API currently interprets salary as monthly INR.
4. No automated backend test suite was executed. These results are based on manual API testing using PowerShell and Swagger.

## 6. Conclusion

The tested backend APIs worked as expected. Authentication, job analysis, fraud detection, database storage, report retrieval, dashboard statistics, pagination, and input validation were successfully verified.

Further automated testing, security testing, and performance testing can be performed in future testing cycles.