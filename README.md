# ELEVATE-SDE-Task-3 — CredVault Backend

REST API for the Certificate Issuing & Verification Platform.

- **Backend technology:** Node.js with Express
- **Database:** SQLite (via `better-sqlite3`), stored in a local file, no separate database server needed
- **Admin authentication:** JWT bearer token, passwords stored as bcrypt hashes

## Setup
```bash
npm install
cp .env.example .env     # on Windows: copy .env.example .env
npm start
```
The API runs at `http://localhost:5000`. The database file is created automatically in `data/`, and a default admin (`admin` / `admin`) is created on first run. Change `JWT_SECRET` in `.env`.

## Database
| Table | Columns |
|---|---|
| applications | applicationId, name, phone, gender, city, state, status, submittedAt (plus rejectionReason) |
| certificates | certificateId, applicationId, issuedOn, status |
| admins | username, password (hashed) |

Statuses: applications `Pending / Approved / Rejected`, certificates `Valid / Revoked`.
IDs: `APP-0001`, `APP-0002`, ... and `CERT-1001`, `CERT-1002`, ... (a leading `#` in the URL is ignored).

## Endpoints
| # | Method & path | Auth | Description |
|---|---|---|---|
| 1 | `POST /api/applications` | public | Submit request (name, phone, gender, city, state) |
| 2 | `GET /api/applications/track/:applicationId` | public | Track application |
| 3 | `GET /api/certificates/verify/:certificateId` | public | Verify certificate |
| 4 | `POST /api/admin/login` | public | Returns a token |
| 5 | `GET /api/admin/applications` | admin | List applications |
| 6 | `PATCH /api/admin/applications/:applicationId/approve` | admin | Approve and create certificate |
| 7 | `PATCH /api/admin/applications/:applicationId/reject` | admin | Reject (optional body `reason`) |
| 8 | `GET /api/admin/certificates` | admin | List certificates |
| 9 | `GET /api/admin/certificates/:certificateId/revoke` | admin | Revoke certificate (`PATCH` also works) |

Admin routes need the header `Authorization: Bearer <token>`.

Validation: all five fields are required, phone must be 10 digits, gender must be Male, Female or Other (`400` with an `errors` object otherwise). Approving or rejecting an application that is not Pending returns `409`. Revoking changes only the certificate; the application stays `Approved`.

## Try it (curl)
```bash
# submit
curl -X POST localhost:5000/api/applications -H "Content-Type: application/json" \
  -d '{"name":"Aarav Sharma","phone":"9876543210","gender":"Male","city":"Pune","state":"Maharashtra"}'

# track
curl localhost:5000/api/applications/track/APP-0001

# admin login (copy the token from the response)
curl -X POST localhost:5000/api/admin/login -H "Content-Type: application/json" \
  -d '{"username":"admin","password":"admin"}'

# approve
curl -X PATCH localhost:5000/api/admin/applications/APP-0001/approve -H "Authorization: Bearer TOKEN"

# verify, then revoke
curl localhost:5000/api/certificates/verify/CERT-1001
curl localhost:5000/api/admin/certificates/CERT-1001/revoke -H "Authorization: Bearer TOKEN"
```
CORS is enabled so the Task 2 frontend can call this API.
