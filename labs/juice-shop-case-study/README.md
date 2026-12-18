# Case Study: Web Recon & Sensitive Data Exposure (OWASP Juice Shop)

## 1. Scope & Environment
- **Target:** Isolated Docker container (`127.0.0.1:3000`) inside Multipass Ubuntu VM (`sec-lab`)
- **Tools:** Nmap 7.98, ffuf, curl
- **Objective:** Enumerate exposed endpoints, confirm sensitive data exposure, test download filter boundaries, and document remediation + detection.

## 2. Reconnaissance Findings
- **Nmap (`logs/nmap_initial.txt`):** Port `3000/tcp` open (reported as `ppp?` false positive; HTTP fingerprint confirms OWASP Juice Shop). Observed permissive CORS (`Access-Control-Allow-Origin: *`), legacy `Feature-Policy`, and `X-Recruiting: /#/jobs`.
- **ffuf (`logs/ffuf_dirs.json`):** Discovered `robots.txt` (`28` bytes), `assets` (`301`), and `ftp` (`11308` bytes). Filtered out SPA soft-200 fallbacks (`admin`, `sitemap.xml`, `login` — all `9984` bytes).
- **`robots.txt`:** Explicitly listed `Disallow: /ftp`.

## 3. Reproduction (Proof of Concept)
1. **Directory Listing:** `curl -s http://127.0.0.1:3000/ftp/` returned an open HTML directory listing (`listing directory /ftp/`) containing files such as `acquisitions.md`, `legal.md`, `package.json.bak`, `incident-support.kdbx`, and `suspicious_errors.yml`.
2. **Sensitive Document Read:** `curl -s http://127.0.0.1:3000/ftp/acquisitions.md` returned `# Planned Acquisitions` marked confidential.
3. **Filter Boundary Check:**
   - `curl -s http://127.0.0.1:3000/ftp/package.json.bak` was blocked (`Error: Only .md and .pdf files are allowed!`).
   - `curl -s http://127.0.0.1:3000/ftp/legal.md` succeeded (`# Legal Information`), confirming `.md` access is permitted without authentication.

## 4. Remediation & Detection
- **Fix:** Disable directory indexing on `/ftp/`, move confidential/backup files outside the web root, enforce authentication/authorization on sensitive routes, and replace `robots.txt` obscurity with real access controls.
- **Detection Logic:** Flag HTTP requests hitting `/ftp/`, `/robots.txt` followed quickly by disallowed paths, or repeated `200`/`403` bursts matching automated directory fuzzing.
