# 03. Пошук процесів, відкритих портів та завершення роботи (ss, ps, kill)

Шпаргалка для перевірки відкритих TCP-портів, визначення PID та закриття сервісу.

## 1. Перевірка відкритих портів (`ss`)

ss -tlnp
-t: TCP | -l: LISTEN | -n: номери портів | -p: процес і PID

## 2. Пошук порту 8000 та PID

ss -tlnp | grep 8000
ps aux | grep -E "8000|python|http"

Приклад: LISTEN ... 127.0.0.1:8000 ... users:(("python3",pid=565,fd=3))

## 3. Завершення процесу (kill) та перевірка

kill 565
ss -tlnp | grep 8000

Примітка: kill -9 <PID> — лише як крайній варіант.

## 4. Тестовий запуск

nohup python3 -m http.server 8000 --bind 127.0.0.1 >/tmp/lab-http8000.log 2>&1 &
rm -f /tmp/lab-http8000.log
