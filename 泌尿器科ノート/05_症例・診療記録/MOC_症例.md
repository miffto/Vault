
### MOC_症例.md の例
```markdown
# 症例MOC

```dataview
TABLE facility_code, patient_id, patient_name
FROM "05_症例・診療記録/Patients"
WHERE type = "longitudinal_summary"
