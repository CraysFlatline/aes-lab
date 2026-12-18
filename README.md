# ЛР №4-5. Реалізація симетричного шифрування з використанням AES

Навчальний Python-проєкт із двома режимами шифрування: **AES-256-CBC + HMAC-SHA256** та **AES-256-GCM**. У `crypto_aes.py` прибрано дублювання запису `iv` перед шифртекстом у CBC-режимі, створено каталог `logs/` для журналу.

## Запуск
```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
python aes_cli.py key new --label default --password <PASS>
python aes_cli.py enc --in data/sample.txt --out outputs/sample_gcm.enc --mode gcm --label default --password <PASS>
python aes_cli.py dec --in outputs/sample_gcm.enc --out outputs/sample_gcm.dec --mode gcm --label default --password <PASS>
python tamper_demo.py --file outputs/sample_gcm.enc
python aes_cli.py bench --sizes 1MB 10MB --modes cbc gcm --repeat 3 --label default --password <PASS>
python aes_cli.py shell
```

## Результати
- Сирі вимірювання: `outputs/bench.csv`
- Зведена таблиця: `outputs/bench.md`
- Логи операцій: локальний файл `logs/aes.jsonl` (ігнорується Git)

## Базові рекомендації з безпеки
- Використовувати AES-GCM або Encrypt-then-MAC для перевірки цілісності.
- Не повторювати nonce/IV з тим самим ключем і не зберігати відкриті ключі у репозиторії.
- Для подальшого використання варто перенести пароль із CLI-аргументів у прихований ввід, захистити сховище ключів та розширити журналювання.
