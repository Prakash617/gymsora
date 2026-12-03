# GymSora Client Dashboard — Comprehensive QA Results

- **Date (UTC):** 2026-12-03
- **Stack Verified:** Nuxt (`http://127.0.0.1:3000`) → Django API (`http://127.0.0.1:8001`) → Postgres (`127.0.0.1:5432`) → Redis (`127.0.0.1:6379`)
- **Target Tenant:** `asdsas.gymsora.com` (schema `asdsas`, owner `superbang617@gmail.com`)
- **Auth Mechanism Tested:** Master OTP `123456` via `POST /api/auth/request-otp/` + `POST /api/auth/verify-otp/` (`Host: gymsora.com`), extracting Bearer JWT from `__Host-gs_access` cookie, combined with `Host: asdsas.gymsora.com` for tenant routing.

---

## Executive Summary

| Section | Test Scope | Result | Notes |
| --- | --- | --- | --- |
| **Stack Health** | Nuxt `:3000`, Django `:8001`, Postgres `:5432`, Redis `:6379` | **PASS** | Nuxt SSR (`/`, `/login`, `/dashboard` → `200`), Postgres `accepting connections`, Redis `PONG` |
| **1. AUTH** | `request-otp` (any email) → `200`; `verify-otp` (`123456`) → `200` | **PASS** | Issues `__Host-gs_access`, `__Host-gs_refresh`, and `csrftoken` cookies; wrong OTP `000000` → `400` |
| **2. MEMBERS** | `GET` list → `200`, `POST` → `201`, `GET` detail → `200`, `PATCH` → `200`, `DELETE` → `204` | **PASS** | Full CRUD verified via Nuxt proxy `:3000` and `GET` parity on Django `:8001` |
| **3. SUBSCRIPTIONS** | `GET` list → `200`; `POST` create with integer `plan` pk → `201` | **PASS** | Created with `plan: 1` (`Monthly`), verified `201`, cleaned up test subscription (`204`) |
| **4. WEBSITE** | `GET /api/website/` → `200`; `PATCH /api/website/` → `200` | **PASS** | Updated `hero_title` and restored original value (`"Test Hero"`) |
| **5. SECURITY** | No auth → `401`; wrong host → `404`; invalid status → `400`; string plan pk → `400` | **PASS** | Also verified non-owner JWT on `asdsas.gymsora.com` → `403`, invalid `X-Tenant` → `400` |
| **6. THEMES** | `GET /api/website/themes/` | **DOCUMENTED (`404`)** | Route `/api/website/themes/` does not exist; themes live at `/api/website/` and `/api/website/theme-settings/` (`200`) |
| **Code Inspection** | `backend/clients/otp_views.py` & `backend/super_app/settings.py` | **PASS (Disk) / CRITICAL DRIFT (Live Container)** | Disk code has strong `DEBUG=True` + `MASTER_OTP_ENABLED=True` guards, **but live `gymsora-api-1` container runs an older un-rebuilt `otp_views.py` with bypass active while `DEBUG=False`** |

---

## Detailed API Test Results

### Stack & Infrastructure Pre-Check
- **Docker containers (`docker compose ps`):** `gymsora-api-1` (`127.0.0.1:8001->8000`), `gymsora-client-1` (`127.0.0.1:3000->3000`), `gymsora-db-1` (`127.0.0.1:5432->5432`, healthy), `gymsora-redis-1` (`127.0.0.1:6379->6379`, healthy), `gymsora-superadmin-1` (`127.0.0.1:3001->3000`).
- **Postgres (`pg_isready -U postgres -d gym`):** `/var/run/postgresql:5432 - accepting connections`
- **Redis (`redis-cli ping`):** `PONG`
- **Nuxt SSR (`Host: gymsora.com`):**
  - `GET http://127.0.0.1:3000/` → `200` (322,847 bytes)
  - `GET http://127.0.0.1:3000/login` → `200` (141,392 bytes)
  - `GET http://127.0.0.1:3000/dashboard` → `200` (215,739 bytes)

---

### 1. AUTH (`/api/auth/request-otp/`, `/api/auth/verify-otp/`)

Note: Auth endpoints live on the public schema (`backend/gymsite/urls.py`) under `Host: gymsora.com`. Dashboard tenant endpoints require a user who owns or is staff for `asdsas.gymsora.com` (`superbang617@gmail.com`). Both an arbitrary email and the tenant owner email were tested.

1. **`POST http://127.0.0.1:3000/api/auth/request-otp/` (`Host: gymsora.com`, arbitrary email)**
   - **Expected:** `200` | **Actual:** `200` | **Status:** **PASS**
   - **Request:** `{"email": "qa-test-any@example.com"}`
   - **Response Body:**
     ```json
     {"message":"If that inbox can receive GymSora mail, a code has been sent."}
     ```

2. **`POST http://127.0.0.1:3000/api/auth/verify-otp/` (`Host: gymsora.com`, code `123456`)**
   - **Expected:** `200` authenticated session + `__Host-gs_access` cookie | **Actual:** `200` | **Status:** **PASS**
   - **Request:** `{"email": "qa-test-any@example.com", "otp": "123456"}`
   - **Set-Cookie Headers:** `__Host-gs_access` (`HttpOnly; Max-Age=900; Path=/; SameSite=Lax; Secure`), `__Host-gs_refresh` (`HttpOnly; Max-Age=604800; Path=/; SameSite=Lax; Secure`), `csrftoken` (`Max-Age=31449600; Path=/; SameSite=Lax; Secure`)
   - **Response Body:**
     ```json
     {"authenticated":true,"has_tenant":false,"is_staff":false,"role":null,"permissions":[],"email":"qa-test-any@example.com","full_name":"","user_id":14,"is_platform_admin":false,"multiple_store":false,"stores":[],"store_list_details":[],"subdomain":null,"support_session":false,"message":"OTP verified successfully."}
     ```

3. **`POST http://127.0.0.1:3000/api/auth/request-otp/` & `verify-otp/` (tenant owner `superbang617@gmail.com`)**
   - **Expected:** `200` with `has_tenant: true` & `subdomain: "asdsas"` | **Actual:** `200` | **Status:** **PASS**
   - **Request-OTP Response Body:**
     ```json
     {"message":"If that inbox can receive GymSora mail, a code has been sent."}
     ```
   - **Verify-OTP Response Body:**
     ```json
     {"authenticated":true,"has_tenant":true,"is_staff":false,"role":null,"permissions":[],"email":"superbang617@gmail.com","full_name":"Super Bang","user_id":3,"is_platform_admin":false,"multiple_store":false,"stores":["asdsas"],"store_list_details":[{"slug":"asdsas","name":"Asdsas","default_client":true,"owner":"superbang617@gmail.com","phone":"+9771234567890"}],"subdomain":"asdsas","support_session":false,"message":"OTP verified successfully."}
     ```

4. **Negative Check — Wrong OTP (`000000`) via `POST /api/auth/verify-otp/`**
   - **Actual:** `400` | **Status:** **PASS**
   - **Response Body:**
     ```json
     {"detail":"Invalid or expired code. Request a new code and try again."}
     ```

*(Direct Django `http://127.0.0.1:8001/api/auth/...` parity was also tested and returned identical `200` status codes and payloads.)*

---

### 2. MEMBERS (`/api/members/`)

Headers used: `Host: asdsas.gymsora.com`, `Authorization: Bearer <__Host-gs_access JWT>`

1. **`GET http://127.0.0.1:3000/api/members/` (List)**
   - **Expected:** `200` | **Actual:** `200` | **Status:** **PASS**
   - **Response Body:**
     ```json
     {"count":1,"next":null,"previous":null,"results":[{"id":1,"name":"Samjhana Thapa","email":"sammythapa17@gmail.com","phone":"+9779869133193","photo":null,"joined_at":"2026-12-01","status":"active"}]}
     ```

2. **`POST http://127.0.0.1:3000/api/members/` (Create)**
   - **Expected:** `201` | **Actual:** `201` | **Status:** **PASS**
   - **Request:** `{"name":"QA Test Member","email":"qa-member-0312@example.com","phone":"+9779811112233","status":"active"}`
   - **Response Body:**
     ```json
     {"id":5,"name":"QA Test Member","email":"qa-member-0312@example.com","phone":"+9779811112233","photo":null,"joined_at":"2026-12-03","status":"active"}
     ```

3. **`GET http://127.0.0.1:3000/api/members/5/` (Detail)**
   - **Expected:** `200` | **Actual:** `200` | **Status:** **PASS**
   - **Response Body:**
     ```json
     {"id":5,"name":"QA Test Member","email":"qa-member-0312@example.com","phone":"+9779811112233","photo":null,"joined_at":"2026-12-03","status":"active"}
     ```

4. **`PATCH http://127.0.0.1:3000/api/members/5/` (Update)**
   - **Expected:** `200` | **Actual:** `200` | **Status:** **PASS**
   - **Request:** `{"name":"QA Test Member Updated","status":"pending"}`
   - **Response Body:**
     ```json
     {"id":5,"name":"QA Test Member Updated","email":"qa-member-0312@example.com","phone":"+9779811112233","photo":null,"joined_at":"2026-12-03","status":"pending"}
     ```

5. **`DELETE http://127.0.0.1:3000/api/members/5/` (Delete)**
   - **Expected:** `204` | **Actual:** `204` | **Status:** **PASS**
   - **Response Body:** `""` (empty body)

*(Direct Django `http://127.0.0.1:8001/api/members/` `GET` also returned `200`.)*

---

### 3. SUBSCRIPTIONS (`/api/subscriptions/`)

Headers used: `Host: asdsas.gymsora.com`, `Authorization: Bearer <__Host-gs_access JWT>`

1. **`GET http://127.0.0.1:3000/api/subscriptions/` (List)**
   - **Expected:** `200` | **Actual:** `200` | **Status:** **PASS**
   - **Response Body:**
     ```json
     {"count":3,"next":null,"previous":null,"results":[{"id":3,"member":1,"member_name":"Samjhana Thapa","plan":1,"plan_name":"Monthly","start_date":"2026-12-03","end_date":"2027-01-02","payment_status":"paid","amount_paid":"0.00"},{"id":2,"member":1,"member_name":"Samjhana Thapa","plan":1,"plan_name":"Monthly","start_date":"2026-12-03","end_date":"2027-01-02","payment_status":"paid","amount_paid":"0.00"},{"id":1,"member":1,"member_name":"Samjhana Thapa","plan":1,"plan_name":"Monthly","start_date":"2026-12-01","end_date":"2026-12-31","payment_status":"paid","amount_paid":"0.00"}]}
     ```

2. **`POST http://127.0.0.1:3000/api/subscriptions/` (Create with integer `plan` pk)**
   - Verified available plan via `GET /api/plans/` → `200`: `{"count":1,"next":null,"previous":null,"results":[{"id":1,"name":"Monthly","price":"0.00","duration_days":30,"description":"Default monthly plan","is_active":true}]}`
   - **Expected:** `201` | **Actual:** `201` | **Status:** **PASS**
   - **Request:** `{"member":5,"plan":1,"start_date":"2026-12-03","end_date":"2027-01-02","payment_status":"paid","amount_paid":"1500.00"}`
   - **Response Body:**
     ```json
     {"id":4,"member":5,"member_name":"QA Test Member Updated","plan":1,"plan_name":"Monthly","start_date":"2026-12-03","end_date":"2027-01-02","payment_status":"paid","amount_paid":"1500.00"}
     ```
   - *(Cleanup: `DELETE /api/subscriptions/4/` returned `204` before deleting member `5`.)*

---

### 4. WEBSITE (`/api/website/`)

Headers used: `Host: asdsas.gymsora.com`, `Authorization: Bearer <__Host-gs_access JWT>`

1. **`GET http://127.0.0.1:3000/api/website/`**
   - **Expected:** `200` | **Actual:** `200` | **Status:** **PASS**
   - **Response Body:**
     ```json
     {"id":1,"hero_title":"Test Hero","hero_subtitle":"","about_us":"","contact_email":"","contact_phone":"","map_embed":"","show_trainers":true,"show_plans":true,"show_services":true,"show_products":true,"published":true,"owner_name":"","owner_photo":null,"owner_video":"","available_themes":[{"key":"commercial","name":"Commercial fitness","description":"A bold, photo-led website built for modern fitness clubs."},{"key":"premium","name":"Premium fitness","description":"A high-contrast performance site with dark editorial layouts and kinetic accents."}],"sections":[],"template_key":"premium"}
     ```

2. **`PATCH http://127.0.0.1:3000/api/website/`**
   - **Expected:** `200` | **Actual:** `200` | **Status:** **PASS**
   - **Request:** `{"hero_title":"QA Verified Gym Title"}`
   - **Response Body:**
     ```json
     {"id":1,"hero_title":"QA Verified Gym Title","hero_subtitle":"","about_us":"","contact_email":"","contact_phone":"","map_embed":"","show_trainers":true,"show_plans":true,"show_services":true,"show_products":true,"published":true,"owner_name":"","owner_photo":null,"owner_video":"","available_themes":[{"key":"commercial","name":"Commercial fitness","description":"A bold, photo-led website built for modern fitness clubs."},{"key":"premium","name":"Premium fitness","description":"A high-contrast performance site with dark editorial layouts and kinetic accents."}],"sections":[],"template_key":"premium"}
     ```
   - *(Cleanup: restored `hero_title` back to `"Test Hero"` via `PATCH /api/website/` → `200`.)*

---

### 5. SECURITY

1. **No Authentication (`GET http://127.0.0.1:3000/api/members/`, `Host: asdsas.gymsora.com`, no `Authorization` or cookie)**
   - **Expected:** `401` | **Actual:** `401` | **Status:** **PASS**
   - **Response Body:**
     ```json
     {"detail":"Authentication credentials were not provided."}
     ```

2. **Wrong Tenant Host (`GET http://127.0.0.1:3000/api/members/`, `Host: nonexistent-tenant.gymsora.com`, valid owner Bearer JWT)**
   - **Expected:** `404` | **Actual:** `404` | **Status:** **PASS**
   - **Mechanism:** `SHOW_PUBLIC_IF_NO_TENANT_FOUND = True` routes unknown subdomains to `PUBLIC_SCHEMA_URLCONF` (`gymsite.urls`), which does not expose `/api/members/`, returning `404`.
   - **Response Body:**
     ```html
     <!doctype html>
     <html lang="en">
     <head>
       <title>Not Found</title>
     </head>
     <body>
       <h1>Not Found</h1><p>The requested resource was not found on this server.</p>
     </body>
     </html>
     ```

3. **Invalid Member Status (`POST http://127.0.0.1:3000/api/members/` with `"status": "invalid_status_xyz"`)**
   - **Expected:** `400` | **Actual:** `400` | **Status:** **PASS**
   - **Response Body:**
     ```json
     {"status":["\"invalid_status_xyz\" is not a valid choice."]}
     ```

4. **String Plan PK (`POST http://127.0.0.1:3000/api/subscriptions/` with `"plan": "invalid-string-pk"`)**
   - **Expected:** `400` | **Actual:** `400` | **Status:** **PASS**
   - **Response Body:**
     ```json
     {"plan":["Incorrect type. Expected pk value, received str."]}
     ```

5. **Additional Security Checks Observed:**
   - **Non-owner JWT on `asdsas.gymsora.com` (`GET /api/members/` with `qa-test-any@example.com` JWT):** `403` — `{"detail":"Your GymSora subscription has ended. Renew your plan to restore dashboard access."}` (access denied; note that `TenantJWTAuthentication` sets `request.tenant = None` when `resolve_tenant_for_user(user)` is `None`, causing `HasTenantPermission` to evaluate `dashboard_access_state(None)` before reaching the ownership check).
   - **Invalid `X-Tenant` header via Nuxt proxy (`GET /api/members/`, `Host: gymsora.com`, `X-Tenant: evil.example.com`):** `400` — `{"detail":"Invalid tenant host."}` (blocked by `client/server/api/[...].ts`).

---

### 6. THEMES (`/api/website/themes/`)

1. **`GET http://127.0.0.1:3000/api/website/themes/` (and `GET http://127.0.0.1:8001/api/website/themes/`)**
   - **Actual:** `404` (with or without auth)
   - **Response Body:**
     ```html
     <!doctype html>
     <html lang="en">
     <head>
       <title>Not Found</title>
     </head>
     <body>
       <h1>Not Found</h1><p>The requested resource was not found on this server.</p>
     </body>
     </html>
     ```
   - **Current Status & Explanation:**
     - `/api/website/themes/` is **not a registered route** in `backend/websiteapp/urls.py`.
     - Instead, theme discovery and selection are implemented via:
       1. **`GET /api/website/theme-settings/`** (`WebsiteThemeSettingsView` in `backend/websiteapp/views.py`, requires `"themes"` permission) → **`200`**:
          ```json
          {"template_key":"premium","available_themes":[{"key":"commercial","name":"Commercial fitness","description":"A bold, photo-led website built for modern fitness clubs."},{"key":"premium","name":"Premium fitness","description":"A high-contrast performance site with dark editorial layouts and kinetic accents."}]}
          ```
       2. **`PATCH /api/website/theme-settings/`** (`{"template_key": "commercial"}`) → **`200`** (tested and restored back to `"premium"`).
       3. **`GET / PATCH /api/website/`** (`WebsiteContentView`, requires `"website"` permission) also exposes `template_key` and `available_themes`.
       4. **`POST /api/website/preview-token/`** (`WebsitePreviewTokenView`, requires `"themes"` permission) issues signed 600-second preview tokens (`preview_token`).
     - Available themes are defined in the allow-listed registry `backend/websiteapp/theme_registry.py` (`THEME_REGISTRY`: `"commercial"` and `"premium"`).

---

## Code & Security Inspection: Master OTP Bypass Quality

### Files Inspected
- `backend/clients/otp_views.py` (workspace)
- `backend/super_app/settings.py` (workspace & live container)
- `backend/clients/apps.py` (system check)
- Live container `gymsora-api-1:/app/clients/otp_views.py`

### 1. Critical Finding — Live Container Deployment Drift (HIGH SEVERITY)
- **Observation:** Comparing SHA-256 checksums between the workspace and the running `gymsora-api-1` container revealed:
  - `super_app/settings.py` matches (`8bfcf569f8643d23c6aa2c15f18d1fe9da158d65bca9bff534618b602a0f4dd2`) — runtime values inside the container are `DEBUG = False`, `MASTER_OTP_ENABLED = False`, `MASTER_OTP_CODE = "123456"` (from `backend/.env`).
  - `clients/otp_views.py` **does NOT match**:
    - Workspace: `6e827579a95309d4e20e57da4b7c9746ca7300f47bce0d501da3b4242a8c42e7` (hardened `_get_master_otp()`).
    - Running container: `d3971e89b15414dd241c69c65d0e226e51e867a5407075b6abe8476ca843b1d0` (old implementation).
- **Old Container Code (`clients/otp_views.py` lines 88-93, 171, 202):**
  ```python
  master_otp = getattr(settings, "MASTER_OTP_CODE", None)
  if master_otp:
      VendorOtp.objects.filter(email=email).delete()
      VendorOtp.objects.create(email=email, otp=make_password(master_otp))
  ```
- **Impact:** Because `backend/.env` sets `MASTER_OTP_CODE=123456` and the `api` container was not rebuilt with the hardened `otp_views.py`, **the master OTP bypass is currently active even though `DEBUG=False` and `MASTER_OTP_ENABLED=False`**. That is why QA login with `123456` succeeded against `:8001`/`:3000`. In any non-dev deployment, this would allow anyone to authenticate as any user with `123456`.
- **Remediation:** Rebuild and restart the `api` container (`docker compose up -d --build api`) so it runs the workspace `backend/clients/otp_views.py`, and remove `MASTER_OTP_CODE` from `backend/.env` when `DEBUG=False`.

### 2. Quality Review of Workspace `backend/clients/otp_views.py` & `backend/super_app/settings.py`
The on-disk workspace code has already been substantially hardened and is high quality overall:

**Strengths:**
1. **Triple-Condition Guard (`_get_master_otp()`, `otp_views.py:84-98`):** Requires all three of `settings.DEBUG is True`, `settings.MASTER_OTP_ENABLED is True`, and `MASTER_OTP_CODE` being a 6-digit ASCII numeric string. If any condition fails, `_get_master_otp()` returns `None` and normal OTP generation/email delivery is used.
2. **Startup Fail-Fast in `settings.py` (`lines 42-60`):**
   - Raises `ImproperlyConfigured("MASTER_OTP_ENABLED must be False when DEBUG is False.")` at module import time if `MASTER_OTP_ENABLED=True` in production.
   - Raises `ImproperlyConfigured` if `MASTER_OTP_ENABLED=True` without a valid 6-digit ASCII numeric `MASTER_OTP_CODE`.
3. **Django System Check (`clients/apps.py:6-30`):** Registers `check_master_otp_settings` (`clients.E001`, `clients.E002`) under `checks.Tags.security`.
4. **Normal Verification & Hashing Semantics (`otp_views.py:105-115, 258-285`):**
   - `_send_otp()` hashes the master OTP with `make_password(master_otp)` into `VendorOtp` rather than hardcoding an unhashed bypass inside `VerifyOtpView`.
   - `VerifyOtpView` still enforces `select_for_update()`, `OTP_TTL_MINUTES = 3`, `OTP_MAX_ATTEMPTS = 5`, and deletes the `VendorOtp` row upon successful login.
   - Logs a `WARNING` (`DEV MASTER OTP BYPASS active...`) every time the bypass is invoked.
5. **Isolated Scope:** `MASTER_OTP_CODE` / `MASTER_OTP_ENABLED` are not referenced in `clients/member_auth_views.py` (member mobile auth is unaffected).

**Minor Observations / Recommendations:**
1. **Truthiness vs Explicit Bool:** `settings.py:48` checks `if MASTER_OTP_ENABLED and not DEBUG:`, and `otp_views.py:91-94` checks `if not getattr(settings, "DEBUG", False)` / `if not getattr(settings, "MASTER_OTP_ENABLED", False)`. Using `bool(...) is True` (already safe because `env(..., cast=...)` produces a bool) is fine, and `_get_master_otp()` safely returns `None` if `settings.DEBUG` is overridden at runtime.
2. **Full Throttle Bypass on `RequestOtpView` & `ResendOtpView` (`otp_views.py:190-195, 221-226`):** When `_get_master_otp()` is active, `check_throttles()` skips *all* throttles (both `OtpEmailThrottle` and `AuthenticationIPThrottle`), and `_send_otp()` wraps `VendorOtp` replace in `transaction.atomic()`. Fine for `DEBUG=True`, though `VerifyOtpView` intentionally keeps `AuthenticationIPThrottle` and `OtpVerifyThrottle` active.
3. **Minor Duplication:** `RequestOtpView.check_throttles` and `ResendOtpView.check_throttles` are identical; they could share a tiny mixin/base class if desired.
4. **Auto-Provisioning on `VerifyOtpView` (`otp_views.py:283`):** `_user_for_email(email)` calls `TenantUser.objects.get_or_create(...)`, so verifying any email creates a `TenantUser` row (with no tenant permissions). Safe while master OTP is strictly `DEBUG=True`-only, provided the container image is kept in sync with the workspace code.

---

## Cleanup Performed
- Deleted temporary QA member (`id=5`) via `DELETE /api/members/5/` (`204`) and temporary QA subscription (`id=4`) via `DELETE /api/subscriptions/4/` (`204`).
- Restored `WebsiteContent.hero_title` to `"Test Hero"` and `template_key` to `"premium"`.
- Removed temporary `qa-*@example.com` `TenantUser` and `VendorOtp` records created during testing (`4` `TenantUser`, `2` `VendorOtp` rows removed).
