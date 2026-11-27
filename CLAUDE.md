# CLAUDE.md - antongitrepo-antaris

Aturan lengkap: repo `antongitrepo-home` (CLAUDE.md). Inti:

- Panggil **Anton**. Bahasa Indonesia, technical terms English. Ringkas, hemat token.
- **Jangan tulis kode sebelum "gas coding" / "GAS".** Konsultasi + review bug/konflik dulu. Setelah gas: output diff saja.
- **Jangan commit `.env`, secret, key, dump DB, data tenant.** Pakai `.env.example`. Cek `git diff --staged` sebelum commit.
- Dilarang username `developer` / `programmer` di app; log developer tidak ditampilkan di log app.
- Cek: bug, memory leak, input minus / anti-curang, FIFO data (hati-hati data sensitif).
- Download ke `D:/aidownloads`. File `.md` wajib versi (`nama-v1.md`). Kalau harus di-upload: sertakan perintah `scp`.
- Sebelum ubah crontab/systemd/firewall/tunnel/stack lain: skill `aman-ubah-sistem-bersama`.
