# Мониторинг VM
В каталоге monitoring на учебной VM выполните sudo docker compose config -q и sudo docker compose up -d. Для чтения системных метрик cAdvisor работает с привилегиями хоста.
На Mac откройте туннель командой ssh -i ~/.ssh/devops_vm -N -L 127.0.0.1:9090:127.0.0.1:9090 -L 127.0.0.1:3000:127.0.0.1:3000 devops@192.168.56.101
Проверьте http://127.0.0.1:9090/targets и импортируйте dashboard.json в Grafana на http://127.0.0.1:3000 после смены начального пароля. Остановите стек командой sudo docker compose down. Тома сохранятся.
