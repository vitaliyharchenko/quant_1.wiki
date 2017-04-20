## Deployment:

1. Git clone

    ```
    ssh root@188.127.249.128
    oGWRAKrle8so
    git clone -b dev https://github.com/vitaliyharchenko/quantzone.git
    ```

2. [Install Docker on Ubuntu 16.04 x64](https://docs.docker.com/engine/installation/linux/ubuntu/)

3. [Install Docker Compose](https://docs.docker.com/compose/install/)

4. Build and run containers

   ```
   docker-compose build
   docker-compose up -d
   ```

4. Create data structure for django

    ```
    docker-compose run web python3 manage.py makemigrations
    docker-compose run web python3 manage.py migrate
    ```