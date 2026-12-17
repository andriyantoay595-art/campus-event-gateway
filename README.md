# Laporan Praktikum Modul 6 (Pertemuan 12): Lab 7 DevSecOps

## 1. Identitas Praktikan & Repositori
- Nama & NIM: Arefcy Theneven Saban, 42430002
- Repositori: https://github.com/andriyantoay595-art/campus-event-gateway
- Security Gate: Gitleaks v8, Trivy FS/Image, Semgrep SAST

## 2. Analisis Konseptual & Troubleshooting

### 2.1 Shift-Left Security
Celah dan token bocor yang ditemukan pada Pull Request diperbaiki sebelum masuk main dan sebelum image dirilis. Biayanya lebih rendah dan tidak perlu rollback. Di produksi, celah sudah bisa dieksploitasi dan token bocor harus dicabut.

### 2.2 HIGH vs. CRITICAL
Pada CVSS v3.1, HIGH bernilai 7,0-8,9 dan CRITICAL 9,0-10,0.

Hasil pada python:3.8.5-buster (hanya CVE yang sudah ada perbaikannya):

| Lapisan | HIGH | CRITICAL | Total |
|---|---|---|---|
| Paket OS (Debian 10.5) | 1160 | 147 | 1307 |
| Pustaka Python | 7 | 1 | 8 |

Contoh: CVE-2022-32221 (curl, CRITICAL), CVE-2026-63374 (anyio, CRITICAL), CVE-2022-40897 (setuptools, HIGH).

Migrasi ke python:3.12-slim mengurangi temuan karena paket OS jauh lebih sedikit dan versi Debian serta Python masih mendapat patch. Sisa CVE-2025-47273 (setuptools) diatasi dengan menghapus pip dari image runtime.

### 2.3 Troubleshooting
1. **fetch-depth: 0**: checkout bawaan hanya mengambil 1 commit, sehingga rahasia di commit sebelumnya bisa terlewat.
2. **if: always()**: tanpa ini, langkah laporan dilewati setelah gate gagal, sehingga bukti audit hilang.
3. **Branch Protection**: wajibkan Pull Request dan status check ketiga gate, serta aktifkan "Do not allow bypassing the above settings".

## 3. Logbook Pengujian

| Kode | Skenario | Hasil | Status |
|---|---|---|---|
| SEC-01 | Scan lokal | 0 secret, 0 HIGH/CRITICAL | PASS |
| SEC-02 | Mock AWS key | Gate 1 gagal (exit code 2) | PASS |
| SEC-03 | Base image rentan | Gate 3 gagal (exit code 1) | PASS |
| SEC-04 | Remediasi | 3 gate hijau, artefak terunggah | PASS |
| SEC-05 | Custom rule & Semgrep | Gate 1 dan 2 gagal | PASS |

## 4. Penyesuaian terhadap Modul
- trivy-action 0.28.0 diganti v0.35.0 (insiden CVE-2026-33634).
- gitleaks-action v2 diganti v3 (Node 20 tidak didukung).
- Versi FastAPI diperbarui karena Starlette lama memiliki CVE.
- Kunci contoh modul diabaikan Gitleaks, sehingga dipakai kunci tiruan lain.

## 5. Bukti Screenshot

### sc01-tahap1-local-trivy-gitleaks

![sc01-tahap1-local-trivy-gitleaks](docs/screenshots/sc01-tahap1-local-trivy-gitleaks.png)

### sc02-tahap3-gitleaks-blocked

![sc02-tahap3-gitleaks-blocked](docs/screenshots/sc02-tahap3-gitleaks-blocked.png)

### sc02b-gitleaks-remediated

![sc02b-gitleaks-remediated](docs/screenshots/sc02b-gitleaks-remediated.png)

### sc03-tahap3-trivy-cve-aborted

![sc03-tahap3-trivy-cve-aborted](docs/screenshots/sc03-tahap3-trivy-cve-aborted.png)

### sc04-tahap3-remediated-passed

![sc04-tahap3-remediated-passed](docs/screenshots/sc04-tahap3-remediated-passed.png)

### sc05-tahap5-mandiri-custom-rules

![sc05-tahap5-mandiri-custom-rules](docs/screenshots/sc05-tahap5-mandiri-custom-rules.png)

### sc05b-semgrep-shell-injection

![sc05b-semgrep-shell-injection](docs/screenshots/sc05b-semgrep-shell-injection.png)

### sc05c-pr-blocked

![sc05c-pr-blocked](docs/screenshots/sc05c-pr-blocked.png)
