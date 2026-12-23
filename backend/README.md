# NeuroFleetX Backend (Spring Boot)

## Tech Stack
- Java 17
- Spring Boot
- Spring Data JPA
- Spring Security + JWT
- MySQL
- Maven
- Lombok

## Run
1. Make sure MySQL is running.
2. Set the two required environment variables. The app will not start without them.
   ```powershell
   $env:DB_PASSWORD = "<your MySQL password>"
   $env:JWT_SECRET = "<random Base64 value, 32+ bytes>"
   ```
   To generate a value for `JWT_SECRET`:
   ```bash
   python -c "import base64, secrets; print(base64.b64encode(secrets.token_bytes(48)).decode())"
   ```
   The MySQL user is `root` unless you also set `DB_USERNAME`. Never commit these values.
3. From this folder, run:
   ```bash
   mvn spring-boot:run
   ```

## API Endpoints
- `POST /api/auth/register`
- `POST /api/auth/login`
- `GET /api/auth/me` (requires `Authorization: Bearer <JWT>`)

Sample request bodies are available in `POSTMAN_SAMPLES.md`.
