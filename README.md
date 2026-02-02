
# 🚀 JMeter CSV Parameterized API Load Test

This project demonstrates a professional API load testing scenario using Apache JMeter with CSV parameterization, JSON extraction (correlation), response assertions, and performance reporting.

---

## 🎯 Objective

Simulate 100 virtual users hitting APIs with dynamic input data from a CSV file, extract data from one API response, and reuse it in another API request while validating responses under load.

---

## 🧪 Test Scenario

1. CSV file provides dynamic Post IDs
2. HTTP Request 1 fetches post details using `${id}`
3. JSON Extractor captures `userId` from response and stores it as `${uid}`
4. HTTP Request 2 fetches user details using `${uid}`
5. Response Assertion validates HTTP status code `200`
6. Summary and Aggregate reports are generated for performance analysis

---

## ⚙️ Load Configuration

| Parameter        | Value        |
|------------------|-------------|
| Users            | 100         |
| Ramp-up          | 20 seconds  |
| Loop Count       | 5           |
| Parameterization | CSV Data Set Config |
| Correlation      | JSON Extractor |
| Validation       | Response Assertion |

---

## 📁 Project Structure

```

jmeter-csv-parameterized-loadtest/
│
├── test-plan/
│   └── load-test-100-users.jmx
│
├── test-data/
│   └── users.csv
│
├── results/
│   ├── aggregate-report.csv
│   ├── summary-report.csv
│   └── screenshots/
│       ├── thread-group.png
│       ├── csv-config.png
│       ├── json-extractor.png
│       └── aggregate-report.png
│
└── README.md

```

---

## 📄 Test Data (users.csv)

```

id
1
2
3
4
5

```

---

## 🔗 API Endpoints Used

- https://jsonplaceholder.typicode.com/posts/${id}
- https://jsonplaceholder.typicode.com/users/${uid}

---

## ✅ Assertions Used

Response Assertion checks:

```

Response Code = 200

```

Only successful responses are considered in report metrics.

---

## 📊 Reports Generated

After test execution, the following reports are saved inside the `results` folder:

- Aggregate Report (CSV)
- Summary Report (CSV)
- Execution screenshots for proof

---

## ▶️ How to Execute

1. Open `load-test-100-users.jmx` in Apache JMeter
2. Verify CSV path in CSV Data Set Config:

```

..\test-data\users.csv

```

3. Run the test
4. View performance metrics in Summary and Aggregate Reports

---

## 🧠 Key Concepts Demonstrated

- CSV-based data-driven testing
- Variable usage using `${id}` and `${uid}`
- JSON correlation between API calls
- Load simulation with ramp-up
- Response validation using assertions
- Performance metrics analysis using JMeter reports
```

---
