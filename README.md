# Agri Datalake

A Python project designed to process incoming JSON files for agricultural data, audit file processing, convert valid JSONs to CSV, and manage file movement and artifact creation.

---

## Features

- **Processes incoming JSON files** from a specified folder
- **Audits** each file’s processing status and logs to an audit record
- **Checks for null or invalid JSON files** and moves them to a processed folder
- **Converts valid JSON files to CSV** before archiving
- **Creates artifacts** (like processing summaries) for downstream use
- **Environment variable support** via `.env` file

---

## Project Structure

```
agri_datalake/
├── agri_datalake/
│   ├── main.py
│   ├── helpers/
│   ├── processing/
│   ├── config/
│   └── artifacts/
├── data/
│   ├── incoming/
│   └── processed/
│       └── audit_records/
├── tests/
├── requirements.txt
├── .env.example
├── README.md
└── .gitignore
```

---

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/your-username/agri_datalake.git
cd agri_datalake
```

### 2. Set up a virtual environment

```bash
python -m venv venv
.\venv\Scripts\activate   # On Windows
# source venv/bin/activate   # On Linux/Mac
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure environment variables

- Copy `.env.example` to `.env` and update paths if needed.

### 5. Place your JSON files

- Add your JSON files to the `data/incoming/` folder.

### 6. Run the pipeline

```bash
python -m agri_datalake.main
```

---

## Output

- **Processed CSVs:** Saved in `data/processed/`
- **Audit logs:** Saved in `data/processed/audit_records/audit.log`
- **Artifacts:** Saved in `agri_datalake/artifacts/`

---

## Testing

Run unit tests using pytest:

```bash
pytest
```

---

## Contributing

Feel free to fork this repo and submit pull requests!

---

## License

This project is licensed under the MIT License.
