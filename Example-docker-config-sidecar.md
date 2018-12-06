#Explanation:
#SMTP_ settings should be uncommented and configured if you want to have servicebot send emails
#CERTIFICATES and the certificate volume should be uncommented when you get SSL certs, enter path to
version: '2'
services:
  servicebot: 
    image: servicebot
    depends_on:
    - cloud-sql-proxy
    environment:
#      CERTIFICATES: "./ssl/"
      DATABASE_URL: postgres://<USER>:<PASSWORD>@cloud-sql-proxy:5432/<DB>
      POSTGRES_DB_PORT : "5432"
      POSTGRES_DB_HOST : "127.0.0.1"
      POSTGRES_DB_USER : ""
      POSTGRES_DB_PASSWORD : ""
      POSTGRES_DB_NAME : ""
#      SMTP_HOST : 'localhost'
#      SMTP_USER : 'postmaster@localhost'
#      SMTP_PASSWORD : 'password'
#      SMTP_PORT : '587'
      PORT : "3000"
    volumes:
      - upload-data:/usr/src/app/uploads
      - environment-file:/usr/src/app/env
      - db-data:/var/lib/postgresql/data
#      - /path/to/ssl/certs/on/server:/usr/src/app/ssl
    links:
     - cloud-sql-proxy 
    ports:
      - "80:3000"
      - "443:3001"
#      - "5432:5432"
    command: ["sh", "-c", "npm run-script start"]

  cloud-sql-proxy:
    image: gcr.io/cloudsql-docker/gce-proxy:1.11
    
    environment:
      DATABASE_URL: postgresql://proxyuser:npPqESVJBFhnt7f@cloudsqlproxy:5432/postgres
    # Port: MySQL (3306), PostgreSQL (5433)
    command: /cloud_sql_proxy -instances=asymmetric-ray-192518:<ZONE>:<INSTANCE_NAME>=0.0.0.0:5432 /
                              -credential_file=/var/www/servicebot/asymmetric-ray-192518-b18f801df438.json &   
#    volumes:
#    - ~/.config:/root/.config
    ports:
    - 5432:5432

volumes:
  upload-data:
  environment-file:
  db-data: