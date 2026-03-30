# Task 1 — PII Classification and Handling

| Field            | Type            | Action            | Justification |
|------------------|-----------------|-------------------|--------------|
| full_name        | Direct PII      | Drop              | Directly identifies an individual; not required for analysis |
| email            | Direct PII      | Drop              | Unique identifier; high privacy risk |
| date_of_birth    | Indirect PII    | Mask              | Can enable re-identification; keep only year if needed |
| zip_code         | Indirect PII    | Mask              | Can contribute to re-identification; generalize to region |
| job_title        | Indirect PII    | Generalize        | Low risk alone but can contribute when combined |
| diagnosis_notes  | Sensitive Data  | Pseudonymize      | Contains health info; remove identifiers but retain value |

---

# Task 2 — Ethical / TOS Violations

## Violation 1 — Ignoring Rate Limits

**Problem:**  
The script sends repeated API requests without respecting rate limits, which can violate API terms.

**Fix:**
```python
import time

for page in range(1, 101):
    response = requests.get(API_URL, params={"page": page, "key": API_KEY})
    data = response.json()
    records.extend(data["results"])
    time.sleep(1)  # Respect rate limits
```

---

## Violation 2 — Storing Raw Data Permanently

**Problem:**  
Storing raw sensitive data permanently may violate API TOS and privacy best practices.

**Fix:**
```python
def clean_record(record):
    return {
        "birth_year": record.get("date_of_birth", "")[:4],
        "region": record.get("zip_code", "")[:3],
        "job_title": record.get("job_title"),
        "diagnosis_notes": record.get("diagnosis_notes")
    }

cleaned_records = [clean_record(r) for r in records]

save_to_database(cleaned_records)
```
