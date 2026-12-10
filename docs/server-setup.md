# Конфигурация виртуальной машины devops-vm

## 1. Параметры машины
VirtualBox 7.2.22 на macOS ARM64. Ubuntu Server 24.04 LTS ARM64 из официального cloud image (без GUI).
2 CPU, 2048 MiB RAM, динамический VDI 25 GiB. Раздел / занимает около 24 GiB, остальное /boot и EFI.
VM зарегистрирована как devops-vm. Система обновлена apt update && apt upgrade -y.

## 2. Сетевые интерфейсы
- enp0s8: NAT, 10.0.2.15/24, шлюз 10.0.2.2, Интернет и обновления.
- enp0s9: Host-only devops-hostonly, 192.168.56.101/24, доступ с Mac.
- Сеть Host-only: 192.168.56.0/24, DHCP диапазон .100–.200. При изменении адреса обновить hosts.
- Netplan /etc/netplan/50-cloud-init.yaml: DHCP для обеих карт; use-routes:false и use-dns:false для Host-only.
- MAC NAT 08:00:27:05:00:01, Host-only 08:00:27:05:00:02.

## 3. Правило проброса портов
NAT ssh: TCP 127.0.0.1:2222 -> гость:2222 после усиления защиты.
До hardening и при восстановлении 01/02 порт гостя 22.
Команды на Mac (VM включена):
```
VBoxManage controlvm devops-vm natpf1 delete ssh
VBoxManage controlvm devops-vm natpf1 'ssh,tcp,127.0.0.1,2222,,2222'
```
Если VM выключена, использовать modifyvm --natpf1 вместо controlvm natpf1.

## 4. Учётные записи
student: исходный пользователь, sudo. devops: отдельный пользователь, группа sudo.
В итоговой конфигурации sudo требует пароль; временный cloud-init NOPASSWD удалён.
SSH принимает только devops и только отдельный ключ ed25519 devops_vm.
~/.ssh имеет права 700, authorized_keys 600, владелец devops.
Закрытые ключи и пароль не включены в Git и архив отчёта.

## 5. Служба SSH
Основной /etc/ssh/sshd_config не менялся, копия sshd_config.backup.
В /etc/ssh/sshd_config.d/50-cloud-init.conf закомментирована строка PasswordAuthentication yes.
В /etc/ssh/sshd_config.d/99-hardening.conf:
```
Port 2222
PermitRootLogin no
PasswordAuthentication no
KbdInteractiveAuthentication no
PubkeyAuthentication yes
PermitEmptyPasswords no
MaxAuthTries 3
LoginGraceTime 30
AllowUsers devops
X11Forwarding no
ClientAliveInterval 300
ClientAliveCountMax 2
```
Проверки: sudo sshd -t; sudo sshd -T; sudo ss -tlnp | grep sshd.
ssh.socket отключён; ssh.service включён. В окончательном состоянии слушается только 2222.
Старая управляющая сессия сохранялась до успешного отдельного подключения.

## 6. Правила межсетевого экрана
```
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 2222/tcp comment SSH
sudo ufw allow 80/tcp comment HTTP
sudo ufw allow 443/tcp comment HTTPS
sudo ufw --force enable
sudo ufw limit 2222/tcp comment 'SSH rate-limited'
sudo ufw logging medium
sudo ufw status verbose
```
limit обновляет правило для того же порта без промежуточного закрытия доступа.
Итог: active; deny incoming; allow outgoing; LIMIT 2222; ALLOW 80/443 (IPv4 и IPv6).
Проверка curl -m 3 http://192.168.56.101:8080 дала таймаут и запись UFW BLOCK.

## 7. Снимки состояния
Штатные снимки VirtualBox, созданы после полного выключения гостя:
1. 01-clean-install — установленная и обновлённая система, SSH 22, student.
2. 02-keys-configured — devops, ключ и права, SSH 22.
3. 03-ssh-hardened — SSH 2222, запрещены root и пароль, до настройки UFW.
VM и снимки сохраняются для следующих практических работ.
Откат: выключить VM, VBoxManage snapshot devops-vm restore 01-clean-install.
После отката на 01/02 выставить гостевой порт NAT 22.

## 10. Имя узла и клиент
/etc/hosts на Mac: 192.168.56.101 devops.local.
/etc/hosts VM: 127.0.1.1 devops-vm.devops.local devops-vm.
Команда: sudo hostnamectl set-hostname devops-vm.
Профиль Mac ~/.ssh/config:
```
Host devops devops.local
    HostName devops.local
    Port 2222
    User devops
    IdentityFile /путь/к/отдельному/devops_vm
    IdentitiesOnly yes
```
В фактическом профиле также заданы отдельный UserKnownHostsFile и HostKeyAlias
для закреплённого ключа той же VM. Отпечаток проверен по ключу сервера.
Проверки с Mac: ping devops.local; ssh devops; ssh -p 2222 devops@devops.local.

## 11. Восстановление после 01-clean-install за 10 минут
1. Подключиться student@127.0.0.1 -p 2222; оставить эту сессию открытой.
2. sudo adduser devops; sudo usermod -aG sudo devops. Задать пароль для sudo.
3. На Mac: ssh-copy-id -i /путь/devops_vm.pub -p 2222 devops@127.0.0.1.
4. Проверить новый вход по ключу и права .ssh=700, authorized_keys=600.
5. Сохранить backup, создать 99-hardening.conf из раздела 5, закомментировать
   конфликтующую PasswordAuthentication yes в 50-cloud-init.conf.
6. sudo sshd -t; sudo systemctl disable --now ssh.socket;
   sudo systemctl enable --now ssh.service; sudo systemctl restart ssh.
7. На Mac изменить NAT на гостевой порт 2222. Проверить новое соединение и отказы root/без ключа.
8. Применить UFW из раздела 6. Настроить hostname и hosts из раздела 10.
9. Удалить bootstrap NOPASSWD: sudo rm -f /etc/sudoers.d/90-cloud-init-users; sudo visudo -c.
10. sudo bash scripts/audit.sh — 6 OK, exit 0.

## 12. Аудит и туннель
Для отрицательного теста только в файле конфигурации временно выставлено MaxAuthTries 10.
Аудит вернул 1; значение возвращено на 3; sshd -t и повторный аудит прошли.
Скрипт проверяет текущую конфигурацию на диске через sshd -T, а не значения уже запущенного процесса.
Факультативно: python3 -m http.server 8080 --bind 127.0.0.1 на VM,
ssh -L 9090:127.0.0.1:8080 -N devops на Mac; curl localhost:9090 возвращает HTML.
Трафик идёт внутри SSH через 2222, на 8080 подключается сам сервер через loopback.

## Источники
Методичка практики 5; https://www.virtualbox.org/ ; https://cloud-images.ubuntu.com/noble/current/

## 8. Веб-сервер
Установлены nginx и rsync: sudo apt update && sudo apt install -y nginx rsync.
Конфигурация: /etc/nginx/sites-available/devops-site; ссылка в sites-enabled.
Ссылка sites-enabled/default удалена; исходный файл сохранён.
Каталог /var/www/devops-site принадлежит devops:devops, каталоги 755, файлы 644.
HTTP 80 перенаправляет на HTTPS 443 кодом 301. server_name devops.local.
TLSv1.2 и TLSv1.3; root /var/www/devops-site; index index.html;
location / { try_files $uri $uri/ =404; } error_page 404 /404.html;
Журналы: /var/log/nginx/devops-site.access.log и devops-site.error.log.
Сертификат /etc/ssl/certs/devops.crt, root:root 644; ключ /etc/ssl/private/devops.key, root:root 600.
Создание сертификата на 365 дней:
```
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /etc/ssl/private/devops.key -out /etc/ssl/certs/devops.crt -subj '/CN=devops.local' -addext 'subjectAltName=DNS:devops.local'
sudo chmod 600 /etc/ssl/private/devops.key
sudo nginx -t && sudo systemctl reload nginx
```
Закрытый ключ остаётся на VM. Открытый сертификат копируется через SSH для curl --cacert.
Снимок 04-nginx-https создан после настройки HTTPS.
scripts/deploy.sh синхронизирует site/ через rsync; --dry-run показывает план.
Сценарий запрещает доставку без index.html и с незафиксированными изменениями,
после доставки проверяет HTTPS. Код 0 означает успех; код 1 — ошибку.

## 9. Контейнеризация
Docker Engine 29.9.3, Compose 5.7.1 установлены из официального apt-репозитория Docker.
Пакеты: docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin.
Пользователь devops включён в docker: sudo usermod -aG docker devops; затем новый вход.
Группа docker даёт фактические права root на VM.
Проект: /home/devops/app. Запуск: cd ~/app && docker compose up -d --build --wait.
.env хранится только на VM, владелец devops, режим 600; образ и Git его исключают.
Flask работает через Gunicorn от пользователя app, порт 127.0.0.1:5000.
PostgreSQL 16 находится в сети app_backend, имя db; порт 5432 наружу не опубликован.
Том app_db_data хранит /var/lib/postgresql/data. down сохраняет том; down -v удаляет данные.
Приложение ждёт healthcheck PostgreSQL (pg_isready). Контейнеры restart: unless-stopped.
HTTPS Nginx /app/ проксирует на http://127.0.0.1:5000/; завершающий / убирает префикс /app/.
Конфигурация в HTTPS-блоке /etc/nginx/sites-available/devops-site:
```nginx
location /app/ {
    proxy_pass http://127.0.0.1:5000/;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
}
```
Применение: sudo nginx -t && sudo systemctl reload nginx.
Проверки: curl http://127.0.0.1:5000/health; docker compose ps; docker compose logs --tail=30.
На Mac: curl -4 --cacert ~/devops.crt https://devops.local/app/.
Аудит дополнен Docker, здоровьем БД, ограничением портов и правами .env: 14 проверок.
При временной публикации 0.0.0.0:5000 аудит возвращает 1; после исправления — 0.
Docker-публикация порта обходит обычные входящие правила UFW; используется привязка к loopback.
При остановке app Nginx отвечает 502; диагностика: журнал Nginx, compose ps/logs, curl backend.
Снимок итогового состояния: 05-docker-compose.


## 10. Ansible (практики 10–11)

Управляющий узел: macOS ARM64; управляемый: Ubuntu Server 24.04 ARM64, 192.168.56.101:22. Проект: `ansible/`.

Bootstrap: student по предварительно установленному открытому ключу; prod: devops по `~/.ssh/devops_vm`, sudo без пароля. Закрытый ключ хранится только на управляющем узле.

Роли: base — пакеты и официальный Docker; ssh — пользователь, ключ, sudo, hardening и UFW; nginx — reverse proxy; app — pull по SHA, контейнер и health-check. Репозиторий Docker выбирается по архитектуре VM.

Образ: `ghcr.io/icekoritowa/devops-ci-app:4fe68b8f40329658e7b106b760cd4a25d12a321c`. Пакет публичный, чтение без авторизации. SHA фиксирует проверенную версию; latest может изменяться. Контейнер 5000 опубликован только на 127.0.0.1:5000; Nginx принимает HTTP:80; health: `http://192.168.56.101/health`.

```sh
cd ~/devops-course-2026/ansible
source ~/devops-tools/ansible-venv/bin/activate
ansible-playbook -i inventory/bootstrap.ini site.yml
ansible-playbook site.yml
ansible-playbook verify.yml
```

Повторный запуск: changed=0, failed=0. Drift удалением контейнера и заменой порта Nginx восстановлен site.yml. Несуществующий тег останавливает pull до изменения рабочего контейнера. Аудит verify.yml дважды дал changed=0 и обнаружил остановленный контейнер.
