#### Markdown doc file

https://github.com/pombase/website/blob/master/src/docs/status/gene-characterisation-statistics-history.PomBase.md

##### Chado query

```sql
SELECT count(DISTINCT f.feature_id), t.name
FROM feature f
JOIN feature_relationship rel ON rel.object_id = f.feature_id
JOIN feature transcript ON transcript.feature_id = rel.subject_id
JOIN cvterm transcript_type ON transcript.type_id = transcript_type.cvterm_id
JOIN cvterm ft ON ft.cvterm_id = f.type_id
JOIN feature_cvterm fc ON f.feature_id = fc.feature_id
JOIN cvterm t ON t.cvterm_id = fc.cvterm_id
JOIN cv tcv ON tcv.cv_id = t.cv_id
WHERE tcv.name = 'PomBase gene characterisation status'
  AND ft.name = 'gene'
  AND transcript_type.name = 'mRNA'
GROUP BY t.name
ORDER BY count(DISTINCT f.feature_id) DESC;
```