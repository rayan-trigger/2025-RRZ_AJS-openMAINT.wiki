# ⚙️ Configuration (Dockerfile & DockerCompose.yml not up to date)

### 1. Dockerfile (Tomcat + OpenMAINT)

```dockerfile
FROM tomcat:9-jdk11

# Variables JVM
ENV CATALINA_OPTS="-Xms512m -Xmx2048m -Dfile.encoding=UTF-8"

# Copier le WAR dans Tomcat
COPY openmaint.war /usr/local/tomcat/webapps/openmaint.war

EXPOSE 8080

CMD ["catalina.sh", "run"]
```

### 2. docker-compose.yml (Base + Application)

```yaml
version: "3.8"

services:
  db:
    image: postgis/postgis:13-3.1
    container_name: openmaint-db
    environment:
      POSTGRES_USER: openmaint
      POSTGRES_PASSWORD: openmaint
      POSTGRES_DB: openmaint
    volumes:
      - db_data:/var/lib/postgresql/data
      - ./sql:/docker-entrypoint-initdb.d
    ports:
      - "5432:5432"

  openmaint:
    build: .
    container_name: openmaint-app
    depends_on:
      - db
    ports:
      - "8080:8080"
    environment:
      DB_HOST: db
      DB_PORT: 5432
      DB_NAME: openmaint
      DB_USER: openmaint
      DB_PASS: openmaint

volumes:
  db_data:
```

---

## ▶️ Lancement

1. Placez-vous dans le dossier du projet :  
   ```powershell
   cd C:\openmaint
   ```

2. Lancez la stack avec :  
   ```powershell
   docker-compose up -d --build
   ```

3. Vérifiez que les conteneurs tournent :  
   ```powershell
   docker ps
   ```

## 🌐 Accès à l’application

- Ouvrez votre navigateur sur :  
  👉 [http://localhost:8080/openmaint](http://localhost:8080/openmaint)  

- Identifiants par défaut (si dataset démo chargé) :  
  - **Utilisateur :** `admin`  
  - **Mot de passe :** `admin`  

---