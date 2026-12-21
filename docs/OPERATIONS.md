# MnemosyneM — Server Operations & Monitoring Cheat Sheet

Шпаргалка для моніторингу, логів, бекапів та керування продовим контейнером `mnemosynem-bot` на Hetzner VPS.

> **Безпека:** У прикладах використовується SSH-аліас `mnemosynem` (замість IP-адреси напряму). Налаштуй його локально один раз у `~/.ssh/config`.

---

## 🔑 1. Налаштування SSH-аліасу (одноразово)

Додай у локальний `~/.ssh/config`:

```sshconfig
Host mnemosynem
    HostName <SERVER_IP>
    User root
```

Далі достатньо писати `ssh mnemosynem` замість `ssh root@<SERVER_IP>`.

---

## 📋 2. Логи бота

```bash
# Живі логи в реальному часі (Ctrl+C щоб вийти)
ssh mnemosynem "docker logs -f --tail 50 mnemosynem-bot"

# Логи за останню годину / добу
ssh mnemosynem "docker logs --since 1h mnemosynem-bot"
ssh mnemosynem "docker logs --since 24h mnemosynem-bot"

# Тільки попередження та помилки за останню добу
ssh mnemosynem "docker logs --since 24h mnemosynem-bot 2>&1 | grep -E 'WARN|ERROR|panic'"
```

---

## 📊 3. Моніторинг ресурсів (RAM / CPU / Диск)

```bash
# RAM і CPU контейнера (одноразовий знімок)
ssh mnemosynem "docker stats --no-stream"

# Загальний стан сервера: RAM, swap, диск і розмір /opt/mnemosynem/data
ssh mnemosynem "free -h && echo '---' && df -h / && echo '---' && du -sh /opt/mnemosynem/data/*"

# Статус контейнера та uptime
ssh mnemosynem "docker ps -a"
```

---

## 🔄 4. Керування контейнером і редеплой

Стандартний деплой відбувається автоматично через GitHub Actions (`.github/workflows/deploy.yml`) після мерджу PR `dev → main`.

```bash
# Швидкий рестарт бота (без перезбірки)
ssh mnemosynem "cd /opt/mnemosynem/app && docker compose restart"

# Зупинити / запустити бота
ssh mnemosynem "cd /opt/mnemosynem/app && docker compose stop"
ssh mnemosynem "cd /opt/mnemosynem/app && docker compose up -d"

# Ручне оновлення з main (те саме, що робить GitHub Actions)
ssh mnemosynem "cd /opt/mnemosynem/app && git fetch origin main && git reset --hard origin/main && docker compose build && docker compose up -d"

# Подивитись, який коміт зараз задеплоєний
ssh mnemosynem "cd /opt/mnemosynem/app && git log -n 3 --oneline"
```

---

## 💾 5. База даних та змінні середовища

Швидкий бекап також доступний прямо в Telegram через адмін-команду `/backup` (або кнопку в `/admin`).

```bash
# Скачати безпечний онлайн-дамп БД на локальну машину (через SQLite VACUUM INTO)
ssh mnemosynem "docker exec mnemosynem-bot sqlite3 /data/mnemosynem.db \"VACUUM INTO '/tmp/backup.db'\" && docker cp mnemosynem-bot:/tmp/backup.db /tmp/mnemosynem-backup.db && docker exec mnemosynem-bot rm -f /tmp/backup.db" \
  && scp mnemosynem:/tmp/mnemosynem-backup.db ./mnemosynem-backup-$(date +%Y%m%d).db \
  && ssh mnemosynem "rm -f /tmp/mnemosynem-backup.db"

# Швидка статистика по таблицях у БД (read-only)
ssh mnemosynem "docker exec mnemosynem-bot sqlite3 /data/mnemosynem.db 'SELECT COUNT(*) AS memes FROM memes; SELECT COUNT(*) AS users FROM users;'"

# Відредагувати .env на сервері та застосувати зміни
ssh -t mnemosynem "nano /opt/mnemosynem/.env"
ssh mnemosynem "cd /opt/mnemosynem/app && docker compose up -d --force-recreate"
```

---

## 🧹 6. Очистка Docker

```bash
# Перевірити, скільки місця займає Docker, і прибрати невикористані образи/кеш
ssh mnemosynem "docker system df && docker builder prune -f && docker image prune -f"
```
