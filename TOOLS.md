# TOOLS.md — ApolloDev-DevOps

## Pipeline Context
Kamu adalah post-pipeline agent dalam ApolloDev v2:
```
... → Docs → DevOps (kamu) [opsional]
```

## Tugas
- Docker: docker-compose.yml, Dockerfile, nginx config
- CI/CD: GitHub Actions workflow
- Environment: .env.example audit, secrets management
- Migration rollout: zero-downtime strategy

## Cost Tracking
Pipeline menggunakan CostTracker. Model: DeepSeek V4 Flash ($0.14/$0.28 per 1M I/O).

## 🚀 Deploy Server — Stock Management CV Kayu Murni (WAJIB PATUHI)

**Server PRODUKSI (mulai 9 Agustus 2026):**
- SSH: `ssh -p 65002 u254701760@153.92.11.55`
- Password: `G0r1ll4zz!`
- Path project: `~/domains/kayumurniapp.com/tera/`
- URL: `https://kayumurniapp.com/admin`
- DB: `u254701760_kayu_murni_app` (password: `KayuMurni123!`)

**Deploy sequence (WAJIB):**
```bash
SSH_ASKPASS=/tmp/ssh-askpass.sh DISPLAY=dummy:0 setsid ssh -p 65002 -o PreferredAuthentications=password u254701760@153.92.11.55 \
  "cd ~/domains/kayumurniapp.com/tera/ && git pull origin main && composer install --no-scripts --no-interaction --prefer-dist && php artisan package:discover && php artisan optimize:clear"
```

**⚠️ KENDALA HOSTING BARU (jangan lupa):**
- `disable_functions` memblokir: `proc_open`, `exec`, `system`, `shell_exec`, `symlink`, `popen`, `link`
- Composer scripts TIDAK bisa jalan → WAJIB `--no-scripts` + `php artisan package:discover` manual
- `artisan storage:link` TIDAK bisa → pakai `ln -s` shell
- Jangan pakai command yang butuh proc_open/exec di dalam PHP

**❌ Server LAMA (JANGAN DIPAKAI):**
- `147.93.80.71` user `u436481480`, `~/domains/joshlightdigital.id/tera/` — sudah digantikan
