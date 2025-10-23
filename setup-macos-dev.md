# Guide: Setup Dev Environment for MacOS

## Requirements
- uv (for python)
- docker
- fnm (for node versions)

## Setup backend

```bash
# run from workspace root

# Use python 3.9 because it's specified in mypy.ini and CI
uv python pin 3.9
uv venv

# Activate venv, example is nushell activation
overlay use ./.venv/bin/activate.nu

# Install backend dependencies
uv pip install -r MPCAutofill/requirements.txt

# Setup .env overrides
touch MPCAutofill/MPCAutofill/.env
# add these entries:
DJANGO_DEBUG=True
GAME=MTG
```

Run supporting services (postgres and elasticsearch) in a separate terminal
```bash
docker compose -f docker/docker-compose.yml up
```

Setup Google Drive:
- go to https://console.developers.google.com/ and create a new project
- navigate to **Service Accounts**, create a new one (project name, product name, and Application type don't matter for running locally)
- go to **Manage Keys** and add a new key with the JSON format
- copy the downloaded key to `MPCAutofill/client_secrets.json`
- enable the Google Drive API

Use the example cards drive
```bash
cp MPCAutofill/drives.example.csv MPCAutofill/drives.csv
```

Initialize and run the django backend
```bash
# run from workspace/MPCAutofill

# Apply migrations
python manage.py migrate

# Synchronize dfcs with Scryfall
python manage.py update_dfcs

# Run the dev server
# note: drives.txt path is hardcoded so you have to be in the MPCAutofill
#       dir when you run this command
python manage.py import_sources

# Update the Elasticsearch database
python manage.py update_database

# Start backend server
python manage.py runserver
```

## Setup frontend
```json
// add this to the frontend/package.json
  "engines": {
    "node": ">=20.6.0"
  },
```
```bash
# run from workspace/frontend

fnm use
npm run dev
```

## Open client
- navigate to http://localhost:3000/
- click **Configure Server** and input http://localhost:8000/
