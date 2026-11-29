# Docker и Docker Compose — практическая работа

**Студент:** Ваулин Даниил Евгеньевич  
**Docker Hub:** [suslik2006/custom-nginx](https://hub.docker.com/r/suslik2006/custom-nginx/)  
**Дата выполнения:** 28–29 ноября 2026 года.

## Среда выполнения

Работа выполнена на личной рабочей станции Windows с Docker Desktop и Linux-контейнерами через WSL 2. Команды хоста выполнялись в PowerShell, команды внутри контейнеров — в Bash.

В отличие от указанной в задании Linux-среды, команды хоста `date`, `sleep` и `ss` заменены аналогами PowerShell. Команды внутри Linux-контейнеров выполнялись без такой замены.

| Компонент | Версия / значение |
| --- | --- |
| Docker Desktop | 4.99.0 |
| Docker Engine / CLI | 29.9.3 |
| Docker Compose | v5.7.0 |
| Контекст Docker | desktop-linux |
| Платформа сервера Docker | linux/amd64 |
| Базовый образ | nginx:1.21.1 |
| ОС внутри nginx-контейнера | Debian GNU/Linux 10 (buster) |
| Portainer | Community Edition 2.45.4 LTS |

После установки Docker Desktop работоспособность проверена командами:

```powershell
docker version
docker compose version
docker run --rm hello-world
```

Контейнер вывел `Hello from Docker!`. Доступ к Docker Hub работал, поэтому настройка registry-mirrors не потребовалась.

## Задача 1. Создание и публикация образа

Создан публичный Docker Hub-репозиторий `suslik2006/custom-nginx`.

Скачан базовый образ:

```powershell
docker pull nginx:1.21.1
```

Рабочий каталог проекта — `C:\Users\Даниил\custom-nginx`.

Создан файл [index.html](index.html):

```html
<html>
<head>
Hey, ZGU!
</head>
<body>
<p>I will be IT Engineer!</p>
</body>
</html>
```

Создан [Dockerfile](Dockerfile), заменяющий стандартную страницу nginx:

```dockerfile
FROM nginx:1.21.1
COPY index.html /usr/share/nginx/html/index.html
```

Образ собран и проверен:

```powershell
docker build -t custom-nginx:1.0.0 .
docker images custom-nginx
```

Затем выполнена авторизация через браузер и публикация:

```powershell
docker login
docker tag custom-nginx:1.0.0 suslik2006/custom-nginx:1.0.0
docker push suslik2006/custom-nginx:1.0.0
```

Результат загрузки:

```text
1.0.0: digest: sha256:a9e09869a96d28d7af9ac04a80510a34338b82418e8a5581226af2f9da0366a3 size: 856
```

На странице Docker Hub отображается тег `1.0.0`.

**Ответ:** [публичная страница образа custom-nginx](https://hub.docker.com/r/suslik2006/custom-nginx/general).

![Образ custom-nginx и тег 1.0.0 в Docker Hub](screenshots/task1-dockerhub.jpg)

## Задача 2. Запуск контейнера

Контейнер запущен в фоне с именем, содержащим ФИО латиницей:

```powershell
$fio = Read-Host "Введи ФИО латиницей через дефис"
```

Введённое значение:

```text
Vaulin-Daniil-Evgenevich
```

Запуск и переименование без удаления контейнера:

```powershell
docker run -d --name "${fio}-custom-nginx-t2" -p 127.0.0.1:8080:80 suslik2006/custom-nginx:1.0.0
docker rename "${fio}-custom-nginx-t2" custom-nginx-t2
docker ps
```

Параметр `-d` запускает контейнер в фоне. Параметр `-p 127.0.0.1:8080:80` публикует порт 80 контейнера на порту 8080 loopback-интерфейса хоста.

Контейнер получил итоговое имя `custom-nginx-t2`. В публикации портов отображается `127.0.0.1:8080->80/tcp`.

![Запуск и переименование контейнера](screenshots/task2-run-rename.jpg)

Проверочная последовательность адаптирована для PowerShell:

```powershell
Get-Date -Format "dd-MM-yyyy HH:mm:ss.fffffff K"
Start-Sleep -Milliseconds 150
docker ps
Get-NetTCPConnection -LocalAddress 127.0.0.1 -LocalPort 8080 -State Listen
docker logs custom-nginx-t2 -n 1
docker exec -it custom-nginx-t2 base64 /usr/share/nginx/html/index.html
curl.exe -i http://127.0.0.1:8080
```

| Команда из Linux-условия | Использованная команда Windows |
| --- | --- |
| date | Get-Date |
| sleep 0.150 | Start-Sleep -Milliseconds 150 |
| ss -tlpn с фильтром порта | Get-NetTCPConnection с фильтрами адреса, порта и состояния |
| curl | curl.exe |

`Get-NetTCPConnection` показал состояние `Listen` на `127.0.0.1:8080`. Команда `base64` вывела закодированное содержимое страницы.

![Дата, состояние контейнера, порт, логи и Base64](screenshots/task2-checks.jpg)

Запрос curl вернул `HTTP/1.1 200 OK`, заголовок `Server: nginx/1.21.1` и созданную HTML-страницу.

![Ответ HTTP 200 и наша страница](screenshots/task2-curl.jpg)

## Задача 3. Подключение к процессу и изменение порта nginx

### Подключение и остановка

Выполнены команды:

```powershell
docker attach --help
docker attach custom-nginx-t2
```

После подключения нажата комбинация **Ctrl+C**, затем выполнено:

```powershell
docker ps -a
```

Контейнер перешёл в состояние `Exited (0)`. В логах видны завершение worker-процессов с кодом 0 и выход основного процесса.

**Объяснение:** `docker attach` подключает терминал к потокам основного процесса контейнера. При стандартной передаче сигналов Ctrl+C отправляет SIGINT процессу nginx. nginx обрабатывает этот сигнал завершением. Когда основной процесс заканчивается, контейнер останавливается. Код 0 в данном случае указывает на нормальное завершение.

![Завершение nginx и состояние Exited после Ctrl+C](screenshots/task3-attach.jpg)

### Перезапуск и установка редактора

На хосте выполнены команды:

```powershell
docker start custom-nginx-t2
docker exec -it custom-nginx-t2 bash
```

Внутри контейнера:

```bash
cat /etc/os-release
apt-get update
```

В контейнере установлена Debian 10 (buster). Первая попытка обновления завершилась ошибками 404: старые адреса больше не содержали необходимые репозитории.

Источники заменены архивными, предварительно сохранена копия настроек:

```bash
cp /etc/apt/sources.list /etc/apt/sources.list.backup
cat > /etc/apt/sources.list <<'EOF'
deb http://archive.debian.org/debian buster main
deb http://archive.debian.org/debian-security buster/updates main
EOF
apt-get update
apt-get install -y nano curl
```

Повторное обновление завершилось без ошибок 404. Установлены редактор nano и curl.

### Изменение конфигурации и reload

Файл открыт в редакторе nano:

```bash
nano /etc/nginx/conf.d/default.conf
```

Обе активные директивы прослушивания изменены с 80 на 81:

```nginx
listen       81;
listen  [::]:81;
```

Проверка конфигурации:

```bash
grep -n 'listen' /etc/nginx/conf.d/default.conf
nginx -t
```

nginx сообщил `syntax is ok` и `test is successful`.

![Редактирование в nano, listen 81 и успешная проверка конфигурации](screenshots/task3-config.jpg)

Изменения применены командой reload, затем проверены оба порта:

```bash
nginx -s reload
curl http://127.0.0.1:80 ; curl http://127.0.0.1:81
```

Запрос к порту 80 вернул `Connection refused`, а запрос к порту 81 — нашу HTML-страницу.

![Reload и ответы портов 80 и 81 внутри контейнера](screenshots/task3-reload.jpg)

### Проверка с хоста

Выход из Bash контейнера:

```bash
exit
```

В PowerShell выполнены команды:

```powershell
Get-NetTCPConnection -LocalAddress 127.0.0.1 -LocalPort 8080 -State Listen
docker port custom-nginx-t2
curl.exe --max-time 5 http://127.0.0.1:8080
```

Порт хоста продолжает слушаться. Команда `docker port` показывает:

```text
80/tcp -> 127.0.0.1:8080
```

curl возвращает:

```text
curl: (52) Empty reply from server
```

**Объяснение:** публикация Docker осталась `8080 → 80`, тогда как nginx теперь слушает порт 81. Reload nginx меняет конфигурацию приложения, но не правила публикации портов Docker. Поэтому внешний запрос больше не достигает работающего HTTP-сервера.

**Дополнительный пункт 11 не выполнялся.**

![Публикация Docker не изменилась: ошибка запроса к 8080](screenshots/task3-host-check.jpg)

### Принудительное удаление

Работающий контейнер удалён без отдельного вызова `docker stop`:

```powershell
docker rm --help
docker rm -f custom-nginx-t2
docker ps -a
```

Флаг `-f` принудительно завершает основной процесс и удаляет контейнер. Последняя команда показала пустой список контейнеров.

![Удаление работающего контейнера с флагом -f](screenshots/task3-remove.jpg)

## Задача 4. Общий каталог двух контейнеров

В PowerShell создан рабочий каталог хоста и запущены CentOS и Debian:

```powershell
New-Item -ItemType Directory -Path "$HOME\docker-task4" -Force
Set-Location "$HOME\docker-task4"
docker run -dit --name centos-t4 -v "${PWD}:/data" centos:7 bash
docker run -dit --name debian-t4 -v "${PWD}:/data" debian:bookworm bash
docker ps
```

`${PWD}` в PowerShell передаёт текущий рабочий каталог, аналогично `$(pwd)` в Bash. В обоих контейнерах он подключён в `/data` ключом `-v`. Оба контейнера работают в фоне.

![Запуск CentOS и Debian с общим bind mount](screenshots/task4-start.jpg)

Подключение к первому контейнеру:

```powershell
docker exec -it centos-t4 bash
```

Создание файла внутри CentOS:

```bash
echo 'File created in CentOS container' > /data/from-centos.txt
cat /data/from-centos.txt
exit
```

Создание второго файла на Windows-хосте:

```powershell
'File created on Windows host' | Set-Content -Encoding ascii from-host.txt
Get-ChildItem
```

![Создание файлов в CentOS и на хосте](screenshots/task4-create.jpg)

Подключение к Debian:

```powershell
docker exec -it debian-t4 bash
```

Во втором контейнере выполнены команды:

```bash
ls -la /data
cat /data/from-centos.txt /data/from-host.txt
exit
```

Оба файла видны в листинге. Результат чтения:

```text
File created in CentOS container
File created on Windows host
```

**Объяснение:** оба контейнера используют bind mount одного каталога хоста. Файлы хранятся в общей папке Windows, поэтому файл из CentOS доступен на хосте и в Debian, а файл с хоста — в обоих контейнерах.

![Листинг и чтение обоих файлов из Debian](screenshots/task4-read.jpg)

## Задача 5. Compose, локальный registry и Portainer

### Два файла и выбор конфигурации

Создан каталог `C:\Users\Даниил\docker-task5`. В нём размещены два исходных манифеста.

Первоначальный `compose.yaml`:

```yaml
version: "3"
services:
  portainer:
    network_mode: host
    image: portainer/portainer-ce:latest
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
```

Файл `docker-compose.yaml`:

```yaml
version: "3"
services:
  registry:
    image: registry:2
    ports:
      - "5000:5000"
```

Для доступа к Portainer в режиме host включена настройка Docker Desktop:

**Settings → Resources → Network → Enable host networking**.

Выполнены команды:

```powershell
Get-Content compose.yaml
Get-Content docker-compose.yaml
docker compose up -d
docker compose ps
```

![Исходные Compose-файлы](screenshots/task5-01-files.jpg)

Compose сообщил о нескольких подходящих файлах и указал `Using ...\compose.yaml`. Запущен только сервис Portainer.

**Ответ:** при стандартном выборе `compose.yaml` имеет приоритет. Имя `docker-compose.yaml` поддерживается для совместимости, но второй файл автоматически с первым не объединяется.

Предупреждение `version is obsolete` означает, что верхний ключ `version` устарел и игнорируется.

![Первый запуск и выбор compose.yaml](screenshots/task5-02-first-start.jpg)

### Подключение второго файла через include

В `compose.yaml` добавлен `include`. Итоговый манифест сохранён в репозитории как [task5/compose.yaml](task5/compose.yaml):

```yaml
include:
  - docker-compose.yaml

services:
  portainer:
    network_mode: host
    image: portainer/portainer-ce:latest
    command: ["--http-enabled"]
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - portainer_data:/data

volumes:
  portainer_data:
```

Параметр `--http-enabled` включил HTTP-интерфейс Portainer, а именованный том сохраняет его данные.

![Итоговый compose.yaml с include](screenshots/task5-03-include.jpg)

После изменения выполнены команды:

```powershell
Get-Content compose.yaml
docker compose up -d
docker compose ps
```

Запущены два сервиса:

- `docker-task5-portainer-1`;
- `docker-task5-registry-1`.

Порт registry опубликован как `5000:5000`.

![Оба сервиса запущены](screenshots/task5-04-both-services.jpg)

### Публикация образа в локальном registry

Выполнены команды:

```powershell
docker tag suslik2006/custom-nginx:1.0.0 127.0.0.1:5000/custom-nginx:latest
docker push 127.0.0.1:5000/custom-nginx:latest
curl.exe http://127.0.0.1:5000/v2/custom-nginx/tags/list
```

Push завершился успешно. Проверка API вернула:

```json
{"name":"custom-nginx","tags":["latest"]}
```

![Загрузка образа и список тегов локального registry](screenshots/task5-05-registry-push.jpg)

### Настройка Portainer и запуск стека

Portainer открыт по адресу `http://127.0.0.1:9000`.

В задании для первого открытия указан HTTPS на порту 9000. В данной конфигурации использован HTTP на 9000 с явно включённым `--http-enabled`. Стандартный HTTPS-порт Portainer — 9443.

Создан пользователь `admin`. Для первичной настройки новая версия потребовала setup token из журнала сервера. Пароль и setup token в отчёт и репозиторий не включаются.

После создания администратора пропущена настройка Edge Compute, выбрано **Get Started**, затем локальное окружение `local`.

В **Stacks → Add stack → Web editor** создан стек `custom-nginx-stack` с манифестом:

```yaml
version: '3'

services:
  nginx:
    image: 127.0.0.1:5000/custom-nginx
    ports:
      - "9090:80"
```

![Имя стека и Compose в Web editor](screenshots/task5-06-stack-editor.jpg)

Нажата кнопка **Deploy the stack**. После развёртывания страница `http://127.0.0.1:9090` показала:

```text
Hey, ZGU!
I will be IT Engineer!
```

![Страница nginx на порту 9090](screenshots/task5-07-nginx-page.jpg)

В **Containers** выбран контейнер `custom-nginx-stack-nginx-1`, открыт **Inspect → Tree**, раскрыт **Config**.

На двух снимках с перекрытием показан диапазон от `AppArmorProfile` до `Driver`. В `Config.Image` указано `127.0.0.1:5000/custom-nginx`, в `Driver` — `overlayfs`.

![Inspect: AppArmorProfile и раскрытый Config](screenshots/task5-08-inspect-1.jpg)

![Inspect: окончание Config и Driver](screenshots/task5-08-inspect-2.jpg)

### Orphan-контейнер и завершение проекта

Итоговый манифест предварительно скопирован, затем удалён основной файл:

```powershell
Set-Location "$HOME\docker-task5"
Copy-Item compose.yaml compose.saved.yaml
Remove-Item compose.yaml
docker compose up -d
```

Compose выбрал оставшийся `docker-compose.yaml` и вывел предупреждение:

```text
Found orphan containers (docker-task5-portainer-1) for this project.
```

**Объяснение:** Portainer создан в составе этого проекта, но после удаления основного файла в текущем манифесте описан только registry. Поэтому существующий контейнер Portainer больше не соответствует ни одному сервису текущей конфигурации. Compose предлагает удалить такие контейнеры с флагом `--remove-orphans`.

![Предупреждение об orphan-контейнере](screenshots/task5-09-orphan-warning.jpg)

Предложенное действие выполнено:

```powershell
docker compose up -d --remove-orphans
docker compose ps
```

Portainer удалён, в списке остался только registry.

![Удаление orphan-контейнера Portainer](screenshots/task5-10-remove-orphans.jpg)

После этого проект погашен **одной командой**:

```powershell
docker compose down
```

Проверка:

```powershell
docker compose ps -a
```

Контейнер registry и сеть `docker-task5_default` удалены. Список контейнеров проекта пустой.

Стек `custom-nginx-stack`, созданный через Portainer, относится к отдельному Compose-проекту и командой `down` из каталога `docker-task5` не удаляется.

![Остановка проекта одной командой и пустой список](screenshots/task5-11-down.jpg)
