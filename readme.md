# Docker и Docker Compose — практическая работа


**Студент:** Валутин Даниил Евгеньевич  
**Docker Hub:** [suslik2006/custom-nginx](https://hub.docker.com/r/suslik2006/custom-nginx/)  
**Дата выполнения основной практики:** 28–29 ноября 2026 года.

## Среда выполнения

Работа выполнена на личной рабочей станции Windows с Docker Desktop и Linux-контейнерами через WSL 2. Команды хоста выполнялись в PowerShell, команды внутри контейнеров — в Bash. Это отличается от требования задания использовать Linux-рабочую станцию или VM: Linux-команды хоста `date`, `sleep` и `ss` заменены соответствующими командами PowerShell. Команды внутри Linux-контейнеров выполнялись без такой замены.

| Компонент | Версия / значение |
| --- | --- |
| Docker Desktop при установке | 4.99.0 |
| Docker Engine / CLI | 29.9.3 |
| Docker Compose | v5.7.0 |
| Контекст Docker | desktop-linux |
| Платформа сервера Docker | linux/amd64 |
| Базовый образ | nginx:1.21.1 |
| ОС внутри nginx-контейнера | Debian GNU/Linux 10 (buster) |
| Portainer | Community Edition 2.45.4 LTS |

Docker Desktop установлен с backend WSL 2. После включения необходимых компонентов Windows работоспособность проверена командами:

```powershell
docker version
docker compose version
docker run --rm hello-world
```

Контейнер вывел `Hello from Docker!`. Доступ к Docker Hub работал, поэтому настройка registry-mirrors не потребовалась.


## Задача 1. Создание и публикация образа

Создан публичный Docker Hub-репозиторий `suslik2006/custom-nginx`. Скачан базовый образ:

```powershell
docker pull nginx:1.21.1
```

Рабочий каталог проекта — `C:\Users\Даниил\custom-nginx`. Создан файл [index.html](index.html):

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

Сборка и просмотр образа:

```powershell
docker build -t custom-nginx:1.0.0 .
docker images custom-nginx
```

Сборка завершилась успешно. Затем выполнена авторизация через браузер командой `docker login` и публикация:

```powershell
docker login
docker tag custom-nginx:1.0.0 suslik2006/custom-nginx:1.0.0
docker push suslik2006/custom-nginx:1.0.0
```

Результат push:

```text
1.0.0: digest: sha256:a9e09869a96d28d7af9ac04a80510a34338b82418e8a5581226af2f9da0366a3 size: 856
```

На странице Docker Hub отображается тег `1.0.0`.

**Ответ:** [публичная страница образа custom-nginx](https://hub.docker.com/r/suslik2006/custom-nginx/general).


![Образ custom-nginx и тег 1.0.0 в Docker Hub](screenshots/task1-dockerhub.jpg)

## Задача 2. Запуск контейнера

Контейнер запущен в фоне с именем, содержащим ФИО латиницей, и публикацией только на loopback-интерфейсе хоста:

```powershell
$fio = Read-Host "Введи ФИО латиницей через дефис"
```

Введённое значение: `Valutin-Daniil-Evgenevich`.

```powershell
docker run -d --name "${fio}-custom-nginx-t2" -p 127.0.0.1:8080:80 suslik2006/custom-nginx:1.0.0
docker rename "${fio}-custom-nginx-t2" custom-nginx-t2
docker ps
```

Переименование выполнено без удаления контейнера. Его ID начинается с `0e24a2942478`, итоговое имя — `custom-nginx-t2`. В публикации портов отображается `127.0.0.1:8080->80/tcp`.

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

`Get-NetTCPConnection` показал состояние `Listen` на `127.0.0.1:8080`. Команда `base64` вывела закодированное содержимое страницы. Запрос curl вернул `HTTP/1.1 200 OK`, заголовок `Server: nginx/1.21.1` и созданную HTML-страницу.

| Команда из Linux-условия | Использованная команда Windows |
| --- | --- |
| date | Get-Date |
| sleep 0.150 | Start-Sleep -Milliseconds 150 |
| ss -tlpn с фильтром порта | Get-NetTCPConnection с фильтрами адреса, порта и состояния |
| curl | curl.exe — явный вызов программы, а не псевдонима PowerShell |


![Запуск и переименование контейнера](screenshots/task2-run-rename.jpg)

![Дата, состояние контейнера, порт, логи и Base64](screenshots/task2-checks.jpg)

![Ответ HTTP 200 и наша страница](screenshots/task2-curl.jpg)

## Задача 3. Подключение к процессу и изменение порта nginx

### Подключение и остановка

```powershell
docker attach --help
docker attach custom-nginx-t2
```

После подключения нажата комбинация **Ctrl+C**, затем выполнено:

```powershell
docker ps -a
```

Контейнер перешёл в состояние `Exited (0)`. В логах видны завершение worker-процессов с кодом 0 и выход основного процесса.

**Объяснение:** `docker attach` подключает терминал к потокам основного процесса. При стандартной передаче сигналов Ctrl+C отправляет SIGINT nginx. nginx обрабатывает этот сигнал завершением. Когда основной процесс контейнера заканчивается, контейнер останавливается. Код 0 в данном выполнении указывает на нормальное завершение.


![Завершение nginx и состояние Exited после Ctrl+C](screenshots/task3-attach.jpg)

### Перезапуск и установка редактора

На хосте:

```powershell
docker start custom-nginx-t2
docker exec -it custom-nginx-t2 bash
```

Внутри контейнера:

```bash
cat /etc/os-release
apt-get update
```

Обнаружена Debian 10 (buster). Первая попытка обновления завершилась ошибками 404: старые источники больше не содержали нужные репозитории. Источники заменены архивными, предварительно сохранена копия:

```bash
cp /etc/apt/sources.list /etc/apt/sources.list.backup
cat > /etc/apt/sources.list <<'EOF'
deb http://archive.debian.org/debian buster main
deb http://archive.debian.org/debian-security buster/updates main
EOF
apt-get update
apt-get install -y nano curl
```

Повторное обновление завершилось строкой `Reading package lists... Done`, без ошибок 404.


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

Проверка и применение:

```bash
grep -n 'listen' /etc/nginx/conf.d/default.conf
nginx -t
nginx -s reload
curl http://127.0.0.1:80 ; curl http://127.0.0.1:81
```

Проверка конфигурации завершилась сообщениями `syntax is ok` и `test is successful`. После reload запрос к порту 80 вернул `Connection refused`, а запрос к 81 — нашу HTML-страницу.


![Редактирование в nano, listen 81 и успешная проверка конфигурации](screenshots/task3-config.jpg)

![Reload и ответы портов 80 и 81 внутри контейнера](screenshots/task3-reload.jpg)

### Проверка с хоста

Выход из Bash контейнера:

```bash
exit
```

В PowerShell:

```powershell
Get-NetTCPConnection -LocalAddress 127.0.0.1 -LocalPort 8080 -State Listen
docker port custom-nginx-t2
curl.exe --max-time 5 http://127.0.0.1:8080
```

Порт хоста продолжает слушаться, а `docker port` показывает:

```text
80/tcp -> 127.0.0.1:8080
```

curl возвращает `curl: (52) Empty reply from server`.

**Объяснение:** публикация Docker осталась `8080 → 80`, тогда как nginx теперь слушает 81. Перезагрузка nginx меняет конфигурацию приложения, но не правила публикации контейнера. Поэтому внешний запрос больше не достигает работающего HTTP-сервера.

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
docker exec -it debian-t4 bash
```

Во втором контейнере:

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


![Запуск CentOS и Debian с общим bind mount](screenshots/task4-start.jpg)

![Создание файлов в CentOS и на хосте](screenshots/task4-create.jpg)

![Листинг и чтение обоих файлов из Debian](screenshots/task4-read.jpg)

## Задача 5. Compose, локальный registry и Portainer

### Два файла и выбор конфигурации

Создан каталог `C:\Users\Даниил\docker-task5`. В нём размещены исходные манифесты.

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

`docker-compose.yaml`:

```yaml
version: "3"
services:
  registry:
    image: registry:2
    ports:
      - "5000:5000"
```

Для доступа к Portainer в режиме host использована настройка Docker Desktop **Settings → Resources → Network → Enable host networking**.

```powershell
Get-Content compose.yaml
Get-Content docker-compose.yaml
docker compose up -d
docker compose ps
```

Compose сообщил о нескольких подходящих файлах и указал `Using ...\compose.yaml`. Запущен только сервис Portainer.

**Ответ:** при стандартном выборе `compose.yaml` имеет приоритет. Имя `docker-compose.yaml` поддерживается для совместимости, но второй файл не объединяется с первым автоматически. Предупреждение `version is obsolete` означает, что верхний ключ `version` устарел и игнорируется.

![Исходные Compose-файлы](screenshots/task5-01-files.jpg)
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

Параметр `--http-enabled` включил HTTP-интерфейс Portainer, а именованный том сохранил его данные. После изменения:

```powershell
Get-Content compose.yaml
docker compose up -d
docker compose ps
```

Запущены два сервиса: `docker-task5-portainer-1` и `docker-task5-registry-1`. Порт registry опубликован как `5000:5000`.

![Итоговый compose.yaml с include](screenshots/task5-03-include.jpg)
![Оба сервиса запущены](screenshots/task5-04-both-services.jpg)

### Публикация образа в локальном registry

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

Portainer открыт по адресу `http://127.0.0.1:9000`. В задании для первого открытия указан HTTPS на 9000, однако использован HTTP на 9000 с явно включённым `--http-enabled`. Для стандартного HTTPS Portainer используется другой порт — 9443.

Создан пользователь `admin`. Для первичной настройки новая версия потребовала setup token из журнала сервера. Пароль и setup token в отчёт и репозиторий не включаются. После создания администратора пропущена настройка Edge Compute, выбрано **Get Started**, затем локальное окружение `local`.

В **Stacks → Add stack → Web editor** создан стек `custom-nginx-stack` с манифестом:

```yaml
version: '3'

services:
  nginx:
    image: 127.0.0.1:5000/custom-nginx
    ports:
      - "9090:80"
```

Нажата кнопка **Deploy the stack**. После развёртывания страница `http://127.0.0.1:9090` показала `Hey, ZGU!` и `I will be IT Engineer!`.

![Имя стека и Compose в Web editor](screenshots/task5-06-stack-editor.jpg)
![Страница nginx на порту 9090](screenshots/task5-07-nginx-page.jpg)

В **Containers** выбран контейнер `custom-nginx-stack-nginx-1`, открыт **Inspect → Tree**, раскрыт **Config**. На двух снимках с перекрытием показан диапазон от `AppArmorProfile` до `Driver`. В `Config.Image` указано `127.0.0.1:5000/custom-nginx`, в `Driver` — `overlayfs`.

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

Compose выбрал оставшийся `docker-compose.yaml` и вывел:

```text
Found orphan containers (docker-task5-portainer-1) for this project.
```

**Объяснение:** Portainer создан в составе этого проекта, но после удаления основного файла в текущем манифесте описан только registry. Поэтому существующий контейнер Portainer больше не соответствует ни одному сервису текущей конфигурации. Compose предлагает удалить такие контейнеры с `--remove-orphans`.

Предложенное действие выполнено:

```powershell
docker compose up -d --remove-orphans
docker compose ps
```

Portainer удалён; в списке остался только registry. После этого проект погашен **одной командой**:

```powershell
docker compose down
```

Проверка:

```powershell
docker compose ps -a
```

Контейнер registry и сеть `docker-task5_default` удалены. Список контейнеров проекта пустой. Стек `custom-nginx-stack`, созданный через Portainer, относится к отдельному Compose-проекту и командой `down` из каталога `docker-task5` не удаляется.

![Предупреждение об orphan-контейнере](screenshots/task5-09-orphan-warning.jpg)
![Удаление orphan-контейнера Portainer](screenshots/task5-10-remove-orphans.jpg)
![Остановка проекта одной командой и пустой список](screenshots/task5-11-down.jpg)

## Документация

- [Docker attach](https://docs.docker.com/reference/cli/docker/container/attach/)
- [Host networking в Docker Desktop](https://docs.docker.com/engine/network/drivers/host/)
- [Выбор Compose-файла](https://docs.docker.com/compose/intro/compose-application-model/)
- [Compose include](https://docs.docker.com/reference/compose-file/include/)
- [Развёртывание registry](https://distribution.github.io/distribution/about/deploying/)
- [Архив старых выпусков Debian](https://www.debian.org/distrib/archive)


