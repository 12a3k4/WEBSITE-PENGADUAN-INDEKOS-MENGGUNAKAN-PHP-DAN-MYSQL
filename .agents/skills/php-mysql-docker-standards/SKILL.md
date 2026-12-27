---
name: php-mysql-docker-standards
description: >-
  Repo-specific Stage 3 domain standards for PHP 8.2, MySQL/MariaDB 10.11, and
  Docker in Website Pengaduan Indekos. Use whenever modifying PHP scripts, SQL
  queries/schemas, file uploads, authentication/sessions, or Docker configs.
---

# PHP 8.2, MySQL/MariaDB & Docker Domain Standards

Activate this skill on every Stage 3 change touching `api/*.php`, `api/layanan_pengaduan.sql`, migrations, `Dockerfile`, `docker-compose.yml`, or `vercel.json`.

## 1. PHP 8.2 Security & Reliability
- **SQL Injection Prevention:** Always use parameterized prepared statements (`mysqli_prepare` + `mysqli_stmt_bind_param` + `mysqli_stmt_execute`). Never interpolate `$_GET`, `$_POST`, or `$_SESSION` into SQL strings.
- **XSS Prevention:** Escape every dynamic output rendered into HTML with `htmlspecialchars((string) $val, ENT_QUOTES | ENT_SUBSTITUTE, 'UTF-8')`.
- **Authentication & Session Safety:**
  - Never introduce or rely on `md5()`/`sha1()` for new password hashing; use `password_hash()` (bcrypt/Argon2) + `password_verify()` (with planned migration for legacy hashes under approved SPEC/CONTRACT).
  - Regenerate session ID on login (`session_regenerate_id(true)`), call `exit;` immediately after every `header('Location: ...')`, and set secure cookie flags (`HttpOnly`, `SameSite=Lax`, `Secure` when HTTPS).
- **Authorization (RBAC) & CSRF:**
  - Verify authenticated session AND required `$_SESSION['role']` at the top of every admin or state-mutating endpoint (`admin.php`, `halstatus.php`, `status.php`, `hapus.php`, etc.).
  - Protect state-changing actions (`POST` forms, delete/status updates) with CSRF tokens; never perform destructive mutations (`DELETE`/`UPDATE`) via unauthenticated `GET` links.
- **Safe File Uploads (`api/gambar/`):**
  - Validate upload error code, size limit, server-side MIME type via `finfo_file()`, and strict extension allowlist (`jpg`, `jpeg`, `png`, `webp`).
  - Generate random safe filenames (`bin2hex(random_bytes(16)) . '.' . $ext`) — never trust `$_FILES['...']['name']` or allow path traversal.
- **Syntax & Error Hygiene:**
  - Keep `<?php` at byte 0 (no leading whitespace before `session_start()`/`header()`).
  - Never expose raw DB credentials or stack traces to end users; log errors server-side and pass `php -l` with zero warnings.

## 2. MySQL / MariaDB 10.11 Standards
- **Charset & Collation:** Standardize new/migrated tables and connections on `utf8mb4` / `utf8mb4_unicode_ci` (`mysqli_set_charset($koneksi, 'utf8mb4')`).
- **Schema Design:** Use proper column types (`DATE`/`DATETIME` over `VARCHAR` for dates where migrated, proper indexes for filtered columns like `stat`, `no_kamar`, and unique constraints on `login.user_login`).
- **Expand-and-Contract Migrations:**
  - Database schema changes trigger **Mandatory Risk Override** (never `XS`).
  - Always make migrations backward-compatible first (Expand -> Migrate -> separate approved Contract). Never run destructive `DROP`/`TRUNCATE` without explicit Human PIC approval and backup checkpoint.

## 3. Docker & Environment Hygiene
- Never hardcode production secrets in `Dockerfile`, `docker-compose.yml`, `api/koneksi.php`, or `vercel.json`. Read runtime config from environment variables (`getenv()`) and document defaults only in `.env.example` (with `.env` in `.gitignore`).
- Keep Apache rules blocking direct web access to `.sql`, `.env`, and hidden dotfiles, and block PHP execution inside writable upload directories (`api/gambar/`).
