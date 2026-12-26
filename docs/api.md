# Arogya AI API reference

[Setup and screenshots](../README.md) · [Interactive scan API](http://127.0.0.1:8001/docs)

## Patient records

The Express service runs at `http://127.0.0.1:3001`. Send JSON for writes. The [patient](../server/models/Patient.js) and [report](../server/models/DoneReport.js) schemas define the accepted fields.

| Method | Path | Purpose |
| --- | --- | --- |
| GET | `/health` | Check the service. A `db` value of `1` means Mongoose is connected. |
| GET, POST | `/api/patients` | List patients or create a scan order. |
| GET, PATCH | `/api/patients/:id` | Read or update a case. |
| GET, POST | `/api/patients/:id/labs` | List lab records or append a JSON object containing a `records` array. |
| GET, POST | `/api/done-reports` | List archived reports or save a verdict and remove its case from the active worklist. |
| GET | `/api/done-reports/:patientId` | Retrieve a report for a patient. |

## Scan analysis

FastAPI runs at `http://127.0.0.1:8001`. Each POST requires `multipart/form-data` with `patient_name`, `lab_notes` and one JPEG or PNG file. Use the file field that matches the route.

| Route | File field | Hugging Face model |
| --- | --- | --- |
| `/api/pneumonia-xray` | `xray_file` | `nickmuchi/vit-finetuned-chest-xray-pneumonia` |
| `/api/ct-scan` | `ct_file` | `oohtmeel/swin-tiny-patch4-finetuned-lung-cancer-ct-scans` |
| `/api/brain-mri` | `mri_file` | `DunnBC22/vit-base-patch16-224-in21k_brain_tumor_diagnosis` |

For example, replace `sample.png` with a local test image.

```sh
curl -F "patient_name=Demo" -F "lab_notes=Example" -F "xray_file=@sample.png" http://127.0.0.1:8001/api/pneumonia-xray
```

Each route returns the patient name, scan type, image score, severity, flags, priority and status. The following values illustrate the JSON format.

```json
{
  "patient": "Demo",
  "scan_type": "X-Ray",
  "image_anomaly_confidence": 50.0,
  "lab_severity": 4,
  "critical_flags": ["patchy opacity, mild consolidation, early pneumonia"],
  "final_priority_score": 0.46,
  "status": "Ready for Radiologist"
}
```

The [upload tool](http://127.0.0.1:8001/tools/) calls FastAPI directly. Only the React workflow sends the result to the patient API. [GET /api/metrics](http://127.0.0.1:8001/api/metrics) returns per-route counts, errors, average latency, recent requests and MongoDB connectivity. Counters reset when FastAPI restarts.

## Scoring limitations

The [AI engine](../backend/ai_engine.py) uses `google/medsiglip-448` to compare the image with ten prompts for the selected scan type. The field named `lab_severity` is an image-derived score from 1 to 10. The API requires `lab_notes`, but the scoring functions do not use that text. The flags also come from the image prompts.

```text
priority = 0.6 × (image_anomaly_confidence / 100) + 0.4 × (lab_severity / 10)
```

The technologist view labels scores of at least 0.70 as critical and scores of at least 0.45 but below 0.70 as high. Lower scores appear as normal.

**Known MRI limitation.** The cached MRI classifier returns `yes` and `no`. The current aggregation excludes labels containing `notumor` or `normal`, so it adds both scores and can report near 100% for any input. Treat the output as a software demonstration only.
