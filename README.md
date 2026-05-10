# Aslipay Security Audit Framework 🛡️

Repositori ini adalah acuan resmi untuk pengujian keamanan (**Penetration Testing**) sistem **Aslipay Cloud**, menggabungkan kekuatan **AutoPentestX** (Automated Recon) dan **Strix** (Scheduled Security Procedures).

## 🚀 Metodologi Pengujian
Pengujian dibagi menjadi dua jalur utama:

### 1. External Audit (Black-box Testing)
Berfokus pada apa yang bisa dilihat oleh penyerang dari luar internet.
*   **Tools:** `AutoPentestX`
*   **Fokus:** Subdomain discovery, Port scanning, CORS policy checks, dan sensitive file exposure.
*   **Status:** [Phase 1 Selesai](reports/EXTERNAL_AUDIT_PHASE_1.md)

### 2. Internal Audit (White-box Testing)
Berfokus pada pengujian dari dalam infrastruktur (akses ke server/database).
*   **Tools:** `Strix Security Scanner` + `Laravel Security Audit`
*   **Fokus:** Database isolation (IDOR per tenant), Environment hardening, SQL injection internal, dan audit kode sumber Laravel.

---

## 🛠️ Tools Kolaborasi
Framework ini mengintegrasikan dua senjata utama:

| Tool | Fungsi Utama | Lokasi Repo |
| :--- | :--- | :--- |
| **AutoPentestX** | Automated Recon & Vulnerability Scanning | [muhdanfyan/AutoPentestX](https://github.com/muhdanfyan/AutoPentestX) |
| **Strix** | Security Procedure & Compliance Scanner | [muhdanfyan/strix](https://github.com/muhdanfyan/strix) |

### Integrasi Powerfull (Pentest Strategy):
1.  Gunakan **AutoPentestX** untuk memetakan *Attack Surface* terbaru setiap kali ada deployment baru.
2.  Jalankan **Strix** secara terjadwal di server origin untuk memastikan konfigurasi firewall (UFW) dan Nginx tetap pada standar *hardening*.

---

## 📂 Struktur Repositori
*   `/reports/`: Menyimpan hasil audit berkala (PDF & MD).
*   `/playbooks/`: Skrip otomasi pengujian khusus untuk Aslipay.
*   `/internal-check/`: Prosedur pengujian untuk tim pengembang internal.

## 📝 Laporan Terakhir
*   [External Audit Phase 1 - 10 Mei 2026](reports/EXTERNAL_AUDIT_PHASE_1.md)

---
**والله أعلم بالصواب**  
*Managed by Gemini CLI Security Orchestrator*
