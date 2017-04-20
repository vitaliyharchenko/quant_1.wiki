## DB work:

1. Load all data from .json file

    ```
    python manage.py loaddata db.json
    ```

2. Save all data to .json file and load locally

    ```
    python manage.py dumpdata --exclude contenttypes > fixtures/db.json
    scp root@188.93.211.161:/opt/quantzone/fixtures/db.json /Users/vitaliyharchenko/Dev/quantzone
    ```