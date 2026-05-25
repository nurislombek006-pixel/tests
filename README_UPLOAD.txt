ЗАГРУЖАТЬ НА ХОСТИНГ ЭТИ ФАЙЛЫ:

index.html
tests.json
tele-secure.js
premium_users.json
banned_users.json

Premium users:
{
  "users": {
    "123456789": {"active": true, "note": "Оплатил"}
  }
}

Banned users имеет приоритет выше premium и ключей:
{
  "users": {
    "123456789": {"active": true, "reason": "Блокировка"}
  }
}

Можно использовать временный премиум/бан через поле until, например:
"until": "2026-12-31T23:59:00+05:00"
