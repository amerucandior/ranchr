# Ranchr

Full-stack livestock marketplace and veterinary dispatch platform pairing a Java 25 Spring Modulith backend with an Angular 22.2.0 web client. Supports JWT access/refresh rotation, KYC with OTP verification, KVB vet license uploads, real-time STOMP/SockJS presence, and Africa's Talking SMS alerts.

## Architecture

- **Backend** (`src/main/java/com/ranchr`): Java 25, Spring Boot 4.1.0, Spring Modulith 2.1.0, Spring Security, JPA, WebSocket (STOMP/SockJS), OpenAPI (`springdoc-openapi 3.2.0`).
- **Frontend** (`frontend/`): Angular 22.2.0 standalone app, RxJS, `@stomp/stompjs`, `sockjs-client`, Vitest 5.
- **Infrastructure** (`compose.yaml`): PostgreSQL 16 (plus optional Redis/RabbitMQ services left in Compose) and a non-root Eclipse Temurin 25 JRE container (`Dockerfile`).

### Backend Modules & Route Prefixes
- `authentication`: registration, login, OTP, and JWT rotation (`/auth`, STOMP endpoint `/ws`).
- `ranchr/kyc`: farmer and vet KYC submissions (`/kyc`).
- `ranchr/listing`: livestock marketplace listings (`/api/listings`).
- `ranchr/connection`: buyer/seller connection requests (`/connections`).
- `ranchr/reproduction`: herd reproductive cycle tracking (`/api/reproduction`).
- `ranchr/vet`: veterinary profiles and dispatch requests (`/vet`, `/api/services`).
- `africastalking`: two-way SMS webhook integration (`/api/webhooks/africastalking`).
- `cloudinary` and `emails`: media/document uploads and transactional email notifications.

### Frontend Feature Areas (`frontend/src/app/features`)
- `auth`, `kyc`, `marketplace`, `reproduction`, and `vet-dispatch`.

## Local Development

### Backend
```bash
# Run tests (no external services required)
./mvnw -B test

# Package JAR for Docker or run locally
./mvnw -B -DskipTests package
./mvnw spring-boot:run
```

### Full Stack with Docker Compose
```bash
./mvnw -B -DskipTests package
docker compose up --build
```

Configure these environment variables for non-default deployments (do not commit real secrets):
- `JWT_SECRET_KEY`
- `AFRICASTALKING_USERNAME`, `AFRICASTALKING_API_KEY`, `AFRICASTALKING_SENDER_ID`
- `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET`

### Frontend
```bash
cd frontend
npm ci
npm start        # Dev server with proxy.conf.json
npm test -- --watch=false
npm run build
```

## Quality Checks
- Backend: 10 JUnit test classes covering SMS, auth, KYC, listings, connections, reproduction cycles, vet profiles, and service requests.
- Frontend: 8 Vitest `.spec.ts` suites across auth, KYC, marketplace, reproduction, and vet dispatch components.
- Static analysis config: `qodana.yaml`.
