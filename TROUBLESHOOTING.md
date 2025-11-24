````markdown
# Troubleshooting Guide
**Project:** Smart Energy Canarias  
**Version:** 1.0.0

This guide outlines common issues developers and integrators may encounter when working with the Smart Energy Canarias platform, along with their solutions.

---

## 1. Installation & Setup Issues

### `Error: No module named 'tensorflow'`
**Symptom:** The application fails to start immediately after cloning the repo.  
**Possible Cause:** Python dependencies have not been installed in the current environment.  
**Solution:**
1. Ensure your virtual environment is active: `source venv/bin/activate` (Mac/Linux) or `venv\Scripts\activate` (Windows).
2. Install requirements:
   ```bash
   pip install -r requirements.txt
````

### `PostgreSQL Connection Refused`

**Symptom:** The API starts but crashes when trying to fetch user data.  
**Possible Cause:** The database service is not running or credentials in `.env` are incorrect.  
**Solution:**

1.  Check if the service is active: `sudo service postgresql status`.
2.  Verify the `DB_HOST`, `DB_USER`, and `DB_PASSWORD` variables in your `.env` file match your local configuration.

-----

## 2\. API & Runtime Errors

### `401 Unauthorized`

**Symptom:** You receive a 401 response when making requests to `/v1/forecast`.  
**Possible Cause:** Missing or invalid API Key header.  
**Solution:**
Ensure you are sending the header correctly:
`Authorization: Bearer YOUR_SECRET_API_KEY`

### `503 Service Unavailable` (AI Engine)

**Symptom:** The API returns 503 when requesting a new prediction.  
**Possible Cause:** The TensorFlow model is currently retraining or loading into memory (cold start).  
**Solution:**
Wait 30-60 seconds and retry the request. The model loads lazily on the first request to save resources.

-----

## 3\. AI Model & Forecasting Issues

### `OSError: SavedModel file does not exist`

**Symptom:** The application crashes with an error referencing `.h5` or `.pb` files.  
**Possible Cause:** The pre-trained model weights are not included in the git repository (due to file size limits).  
**Solution:**
Run the download script to fetch the latest weights from the external storage:

```bash
python scripts/download_weights.py
```

### Inaccurate Predictions (Negative Values)

**Symptom:** The forecast shows negative energy consumption.  
**Possible Cause:** Data normalization failed, or the input sensor data contains `NaN` (null) values.  
**Solution:**

1.  Check the input data quality in the database.
2.  Run the data cleaner utility:
    ```bash
    python src/ai/preprocessing/clean_data.py --user_id=ALL
    ```

-----

## 4\. IoT & Sensor Connectivity

### Sensor Data Not Updating

**Symptom:** The dashboard shows "Last updated: 3 days ago".  
**Possible Cause:** The MQTT Broker is down or the sensor has lost Wi-Fi connectivity.  
**Solution:**

1.  Check if the MQTT broker is reachable at `mqtt.smartenergycanarias.com`.
2.  Restart the physical sensor bridge.

-----

## 5\. How to Get Help

If your issue is not listed here, please collect the application logs before contacting support.

**Log Location:** `./logs/app.log`  
**Contact:** dev-support@smartenergycanarias.com

```

### ¿Qué hago con esto?
Simplemente guarda este contenido en un archivo llamado **`TROUBLESHOOTING.md`** en la raíz de tu carpeta de proyecto, junto al `README.md`. Así cumplirás con los estándares de documentación técnica.
```