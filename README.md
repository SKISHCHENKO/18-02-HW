# Домашнее задание 11 «TeamCity»

## Задание

### Подготовка к выполнению

1. В Yandex Cloud создать новый инстанс `4 CPU / 4 GB RAM` на основе образа `jetbrains/teamcity-server`.
2. Дождаться запуска TeamCity и выполнить первоначальную настройку.
3. Создать ещё один инстанс `2 CPU / 4 GB RAM` на основе образа `jetbrains/teamcity-agent`.
4. Прописать агенту переменную окружения `SERVER_URL="http://<teamcity_url>:8111"`.
5. Авторизовать агент.
6. Сделать fork репозитория `https://github.com/aragastmatb/example-teamcity`.
7. Создать VM `2 CPU / 4 GB RAM` и запустить playbook из репозитория Netology:
   `https://github.com/netology-code/mnt-homeworks/tree/MNT-video/09-ci-05-teamcity/infrastructure`.

### Основная часть

1. Создать новый проект в TeamCity на основе fork.
2. Сделать autodetect конфигурации.
3. Сохранить необходимые шаги и запустить первую сборку `master`.
4. Поменять условия сборки:
   - если сборка по ветке `master`, выполняется `mvn clean deploy`;
   - иначе выполняется `mvn clean test`.
5. Для `deploy` подключить Maven `settings.xml` с credentials для Nexus.
6. В `pom.xml` поменять ссылку на Nexus repository.
7. Запустить сборку по `master` и убедиться, что артефакт появился в Nexus.
8. Мигрировать build configuration в репозиторий.
9. Создать ветку `feature/add_reply`.
10. Добавить новый метод в класс `Welcomer`, возвращающий строку со словом `hunter`.
11. Дополнить тест проверкой наличия слова `hunter`.
12. Сделать push изменений в `feature/add_reply`.
13. Убедиться, что сборка feature-ветки запустилась автоматически и тесты прошли успешно.
14. Влить `feature/add_reply` в `master`.
15. Убедиться, что до настройки TeamCity artifacts `.jar` не отображался во вкладке `Artifacts` сборки.
16. Настроить публикацию `.jar` в артефакты сборки TeamCity.
17. Провести повторную сборку `master` и убедиться, что `.jar` появился в `Artifacts`.
18. Проверить, что `.teamcity` в репозитории содержит настройки TeamCity.
19. В ответе отправить ссылку на репозиторий.

---

## Используемая схема

Работа выполнялась без Terraform. Все виртуальные машины создавались через `yc`.


Использованные ресурсы:

| Ресурс            | Назначение               | Параметры                     | ОС / образ                                     | Публичный IP    | Внутренний IP |
|-------------------|--------------------------|------------------------------:|------------------------------------------------|-----------------|---------------|
| `teamcity-server` | TeamCity Server          | 4 CPU / 4 GB RAM / 40 GB disk | `jetbrains/teamcity-server:2026.1.1`           | `89.169.138.223`| `10.50.0.9`   |
| `teamcity-agent`  | TeamCity Agent           | 2 CPU / 4 GB RAM / 30 GB disk | `jetbrains/teamcity-agent:2026.1.1-linux-sudo` | `89.169.151.59` | `10.50.0.34`  |
| `nexus-01`        | Nexus Repository Manager | 2 CPU / 4 GB RAM / 30 GB disk | `centos-7` + Ansible playbook                  | `51.250.1.230`  | `10.50.0.15`  |

Созданная сеть:

| Ресурс            | Значение               |
|-------------------|------------------------|
| Network           | `teamcity-net`         |
| Network ID        | `enps1csuf8jldigk3lc1` |
| Subnet            | `teamcity-subnet-a`    |
| Subnet ID         | `e9b7utpv81c2j9kb4cu0` |
| CIDR              | `10.50.0.0/24`         |
| Zone              | `ru-central1-a`        |
| Security Group    | `teamcity-sg`          |
| Security Group ID | `enp9i5h8brcupeis6k1v` |


## 1. Локальная подготовка

Создаём отдельную папку для задания:

```bash
mkdir -p ~/11-teamcity-HW
cd ~/11-teamcity-HW
```

Проверяем и настраиваем `yc`:

```bash
yc init
```

Создаём переменные доступа и рабочие переменные:

```bash
export YC_TOKEN=$(yc iam create-token)
export YC_CLOUD_ID=$(yc config get cloud-id)
export YC_FOLDER_ID=$(yc config get folder-id)
export YC_ZONE=ru-central1-a
export YC_CLI_INITIALIZATION_SILENCE=true
```


## 2. Создание сети и security group

Создаём сеть:

```bash
yc vpc network create \
  --name teamcity-net \
  --folder-id "$YC_FOLDER_ID"
```

Создаём подсеть:

```bash
yc vpc subnet create \
  --name teamcity-subnet-a \
  --zone "$YC_ZONE" \
  --range 10.50.0.0/24 \
  --network-name teamcity-net \
  --folder-id "$YC_FOLDER_ID"
```

Создаём security group:

```bash
yc vpc security-group create \
  --name teamcity-sg \
  --description "TeamCity homework security group" \
  --network-name teamcity-net \
  --rule "direction=ingress,port=22,protocol=tcp,v4-cidrs=[0.0.0.0/0]" \
  --rule "direction=ingress,port=8111,protocol=tcp,v4-cidrs=[0.0.0.0/0]" \
  --rule "direction=ingress,port=8081,protocol=tcp,v4-cidrs=[0.0.0.0/0]" \
  --rule "direction=egress,port=any,protocol=any,v4-cidrs=[0.0.0.0/0]" \
  --folder-id "$YC_FOLDER_ID"
```

Сохраняем ID security group:

```bash
export TEAMCITY_SG_ID=$(yc vpc security-group get teamcity-sg --format json | jq -r '.id')
echo "$TEAMCITY_SG_ID"
```

В ходе выполнения был получен ID:

```text
TEAMCITY_SG_ID=enp9i5h8brcupeis6k1v
```

Открытые порты:

| Порт   | Назначение             |
|-------:|------------------------|
| `22`   | SSH-доступ к VM        |
| `8111` | TeamCity Server Web UI |
| `8081` | Nexus Web UI           |

---

## 3. Создание TeamCity Server VM

Создаём `teamcity-server-compose.yaml`:

```bash
cd ~/11-teamcity-HW

cat > teamcity-server-compose.yaml <<'EOF'
services:
  teamcity-server:
    image: jetbrains/teamcity-server:2026.1.1
    container_name: teamcity-server
    restart: always
    ports:
      - "8111:8111"
    volumes:
      - /opt/teamcity/datadir:/data/teamcity_server/datadir
      - /opt/teamcity/logs:/opt/teamcity/logs
EOF
```

Создаём VM `teamcity-server`:

```bash
yc compute instance create-with-container teamcity-server \
  --zone "$YC_ZONE" \
  --platform standard-v3 \
  --cores 4 \
  --memory 4G \
  --core-fraction 100 \
  --create-boot-disk size=40,type=network-hdd \
  --network-interface subnet-name=teamcity-subnet-a,nat-ip-version=ipv4,security-group-ids="$TEAMCITY_SG_ID" \
  --ssh-key ~/.ssh/id_ed25519.pub \
  --docker-compose-file teamcity-server-compose.yaml \
  --folder-id "$YC_FOLDER_ID"
```

Получаем публичный и внутренний IP. В ходе выполнения использовались имена переменных:

```bash
export TEAMCITY_SERVER_IP=$(yc compute instance get teamcity-server --format json | jq -r '.network_interfaces[0].primary_v4_address.one_to_one_nat.address')
export TEAMCITY_SERVER_INTERNAL_IP=$(yc compute instance get teamcity-server --format json | jq -r '.network_interfaces[0].primary_v4_address.address')

echo "http://${TEAMCITY_SERVER_IP}:8111"
echo "$TEAMCITY_SERVER_INTERNAL_IP"
```

Полученные значения:

```text
TEAMCITY_SERVER_IP=89.169.138.223
TEAMCITY_SERVER_INTERNAL_IP=10.50.0.9
```

Проверяем VM:

```bash
yc compute instance list --folder-id "$YC_FOLDER_ID"
```

Проверяем доступность TeamCity:

```bash
curl -I "http://${TEAMCITY_SERVER_IP}:8111"
```

### Исправление прав на volume TeamCity Server

При первом запуске контейнер TeamCity Server был в состоянии `Restarting`, а в логах была ошибка:

```text
TEAMCITY_DATA_PATH '/data/teamcity_server/datadir' is not a writeable directory
TEAMCITY_LOGS '/opt/teamcity/logs' is not a writeable directory
TeamCity container is running under 'tcuser' (1000/1000) user.
```

Причина: директории host volume были созданы от `root`, а контейнер работает от пользователя `tcuser` с UID/GID `1000`.

Исправление выполнялось именно на VM `teamcity-server`, а не на управляющей машине:

```bash
ssh yc-user@${TEAMCITY_SERVER_IP}

sudo docker stop teamcity-server
sudo mkdir -p /opt/teamcity/datadir /opt/teamcity/logs
sudo chown -R 1000:1000 /opt/teamcity
sudo chmod -R u+rwX,g+rwX /opt/teamcity
sudo docker start teamcity-server
sudo docker ps
sudo docker logs --tail=100 teamcity-server
exit
```

После исправления TeamCity открылся в браузере:

```text
http://89.169.138.223:8111
```

---

## 4. Первичная настройка TeamCity Server

В браузере открываем:

```text
http://89.169.138.223:8111
```

Дальше в UI:

1. Подтверждаем Data Directory.
2. Выбираем встроенную базу данных `Internal database`, так как это учебный стенд.
3. Принимаем license agreement.
4. Создаём администратора TeamCity.

---

## 5. Создание TeamCity Agent VM

Агент должен получить переменную окружения `SERVER_URL`.

Так как TeamCity Server и Agent находятся в одной подсети, для `SERVER_URL` использовался внутренний IP сервера:

```text
SERVER_URL=http://10.50.0.9:8111
```

Создаём `teamcity-agent-compose.yaml`:

```bash
cd ~/11-teamcity-HW

cat > teamcity-agent-compose.yaml <<EOF
services:
  teamcity-agent:
    image: jetbrains/teamcity-agent:2026.1.1-linux-sudo
    container_name: teamcity-agent
    restart: always
    environment:
      SERVER_URL: "http://${TEAMCITY_SERVER_INTERNAL_IP}:8111"
    volumes:
      - /opt/teamcity-agent/conf:/data/teamcity_agent/conf
EOF
```

Создаём VM `teamcity-agent`:

```bash
yc compute instance create-with-container teamcity-agent \
  --zone "$YC_ZONE" \
  --platform standard-v3 \
  --cores 2 \
  --memory 4G \
  --core-fraction 100 \
  --create-boot-disk size=30,type=network-hdd \
  --network-interface subnet-name=teamcity-subnet-a,nat-ip-version=ipv4,security-group-ids="$TEAMCITY_SG_ID" \
  --ssh-key ~/.ssh/id_ed25519.pub \
  --docker-compose-file teamcity-agent-compose.yaml \
  --folder-id "$YC_FOLDER_ID"
```

Получаем IP агента:

```bash
export TEAMCITY_AGENT_IP=$(yc compute instance get teamcity-agent --format json | jq -r '.network_interfaces[0].primary_v4_address.one_to_one_nat.address')
echo "$TEAMCITY_AGENT_IP"
```

Полученное значение:

```text
TEAMCITY_AGENT_IP=89.169.151.59
```

## 6. Авторизация агента

В TeamCity UI:

```text
Agents -> Unauthorized
```

Дальше:

1. Находим агент.
2. Нажимаем `Authorize`.
3. Проверяем, что агент находится в состоянии `Connected`, `Authorized`, `Enabled`.

Выполненный агент:

```text
Hostname: fhmm8hpcgsie17tfpmld.auto.internal
IP: 10.50.0.34
Port: 9090
```


## 7. Создание Nexus VM на CentOS 7

По заданию нужно создать VM `2 CPU / 4 GB RAM` и запустить playbook из Netology. В ходе выполнения использовалась VM на `centos-7`.

Создаём `nexus-01`:

```bash
yc compute instance create nexus-01 \
  --zone "$YC_ZONE" \
  --platform standard-v3 \
  --cores 2 \
  --memory 4G \
  --core-fraction 100 \
  --create-boot-disk image-folder-id=standard-images,image-family=centos-7,size=30,type=network-hdd \
  --network-interface subnet-name=teamcity-subnet-a,nat-ip-version=ipv4,security-group-ids="$TEAMCITY_SG_ID" \
  --ssh-key ~/.ssh/id_ed25519.pub \
  --folder-id "$YC_FOLDER_ID"
```

Получаем IP Nexus:

```bash
export NEXUS_IP=$(yc compute instance get nexus-01 --format json | jq -r '.network_interfaces[0].primary_v4_address.one_to_one_nat.address')
echo "http://${NEXUS_IP}:8081"
```

Полученное значение:

```text
NEXUS_IP=51.250.1.230
```

## 8. Запуск Nexus playbook из Netology

Устанавливаем Ansible в virtualenv:

```bash
cd ~/11-teamcity-HW
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
pip install ansible paramiko
```

Клонируем репозиторий Netology:

```bash
cd ~/11-teamcity-HW
git clone -b MNT-video https://github.com/netology-code/mnt-homeworks.git
cd ~/11-teamcity-HW/mnt-homeworks/09-ci-05-teamcity/infrastructure
```

Проверяем структуру:

```bash
find . -maxdepth 3 -type f | sort
```

В ходе выполнения структура была такой:

```text
./.gitignore
./inventory/cicd/hosts.yml
./site.yml
./templates/nexus.properties.j2
./templates/nexus.systemd.j2
./templates/nexus.vmoptions.j2
```

Перезаписываем inventory:

```bash
cat > inventory/cicd/hosts.yml <<EOF
---
all:
  hosts:
    nexus-01:
      ansible_host: ${NEXUS_IP}

  children:
    nexus:
      hosts:
        nexus-01:

  vars:
    ansible_user: yc-user
    ansible_connection: ssh
    ansible_ssh_private_key_file: ~/.ssh/id_ed25519
EOF
```

Проверяем доступность:

```bash
ansible -i inventory/cicd/hosts.yml all -m ping
```

Результат:

```text
nexus-01 | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
```

Запускаем playbook:

```bash
ansible-playbook -i inventory/cicd/hosts.yml site.yml
```

Итог playbook:

```text
PLAY RECAP
nexus-01 : ok=17 changed=15 unreachable=0 failed=0 skipped=2 rescued=0 ignored=0
```

Проверяем Nexus:

```bash
curl -I "http://${NEXUS_IP}:8081"
```

Результат:

```text
HTTP/1.1 200 OK
Server: Nexus/3.14.0-04 (OSS)
```

В данной версии Nexus вход выполнен стандартными учебными credentials:

```text
login: admin
password: admin123
```

В Nexus проверен hosted repository:

```text
maven-releases
```

Для повторных учебных deploy одной и той же release-версии в `maven-releases` был включён режим:

```text
Deployment policy: Allow redeploy
```

Без этого повторная публикация `org/netology/plaindoll/0.0.2` падала с ошибкой:

```text
Repository does not allow updating assets: maven-releases (400)
```


## 9. Fork и clone репозитория

Сделан fork репозитория:

```text
https://github.com/aragastmatb/example-teamcity
```

Локально был склонирован fork:

```bash
cd ~/11-teamcity-HW
git clone git@github.com:SKISHCHENKO/example-teamcity.git
cd example-teamcity
```

Проверка remote:

```bash
git remote -v
```

---

## 10. `.gitignore`

В репозиторий добавлен `.gitignore`, чтобы не коммитить временные файлы, результаты сборки и секреты:

```gitignore
# Maven build results
target/
*.class

# Maven local/release files
release.properties
dependency-reduced-pom.xml
pom.xml.tag
pom.xml.releaseBackup
pom.xml.versionsBackup
pom.xml.next
*.versionsBackup

# Logs
*.log
logs/

# IDE files
.idea/
*.iml
*.iws
*.ipr
.vscode/
.project
.classpath
.settings/

# OS files
.DS_Store
Thumbs.db

# Local environment files
.env
.env.*
*.local

# Secrets and credentials
settings.xml
settings-security.xml
*.key
*.pem
*.p12
*.jks
*.keystore

# TeamCity local/temp files
.teamcity/.idea/
.teamcity/target/

# Python / Ansible local files if accidentally copied here
.venv/
venv/
__pycache__/
*.pyc

# Temporary files
tmp/
temp/
*.tmp
```


## 11. Изменение `pom.xml` под Nexus

В `pom.xml` был заменён URL Nexus repository на собственный Nexus:

```xml
<distributionManagement>
    <repository>
        <id>nexus</id>
        <url>http://51.250.1.230:8081/repository/maven-releases/</url>
    </repository>
</distributionManagement>
```

Проверка:

```bash
grep -n -A8 -B2 "distributionManagement" pom.xml
```

Важно: `<id>nexus</id>` в `pom.xml` должен совпадать с `<id>nexus</id>` в `settings.xml`.

Коммит:

```bash
git add pom.xml
git commit -m "Update Nexus repository URL"
git push origin master
```

---

## 12. Maven `settings.xml` для deploy в Nexus

На управляющей машине был создан файл:

```bash
~/11-teamcity-HW/settings.xml
```

Содержимое:

```xml
<settings xmlns="http://maven.apache.org/SETTINGS/1.0.0"
          xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
          xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0 https://maven.apache.org/xsd/settings-1.0.0.xsd">
    <servers>
        <server>
            <id>nexus</id>
            <username>admin</username>
            <password>admin123</password>
        </server>
    </servers>
</settings>
```

Изначально `mvn clean deploy` падал с ошибкой:

```text
401 Unauthorized
```

Это означало, что Maven не применил credentials. Для надёжного подключения `settings.xml` был передан внутрь контейнера TeamCity Agent:

```bash
export TEAMCITY_AGENT_IP=$(yc compute instance get teamcity-agent --format json | jq -r '.network_interfaces[0].primary_v4_address.one_to_one_nat.address')

cat ~/11-teamcity-HW/settings.xml | ssh yc-user@${TEAMCITY_AGENT_IP} \
  'sudo docker exec -i teamcity-agent sh -c "mkdir -p /opt/buildagent/conf && cat > /opt/buildagent/conf/settings.xml && chmod 600 /opt/buildagent/conf/settings.xml"'
```

Проверка внутри контейнера:

```bash
ssh yc-user@${TEAMCITY_AGENT_IP} \
  'sudo docker exec teamcity-agent sh -c "ls -la /opt/buildagent/conf/settings.xml && grep -n \"<id>\\|<username>\" /opt/buildagent/conf/settings.xml"'
```

В TeamCity в шаге `Maven clean deploy` был добавлен параметр Maven:

```text
-s /opt/buildagent/conf/settings.xml
```

После этого `mvn clean deploy` начал успешно публиковать артефакт в Nexus.

---

## 13. Создание проекта TeamCity на основе fork

В TeamCity:

```text
Projects -> Create project -> From a repository URL
```

Repository URL:

```text
https://github.com/SKISHCHENKO/example-teamcity.git
```

Для доступа к GitHub использовался `Password / Access token`, потому что позже TeamCity должен был записать `.teamcity` обратно в репозиторий.

Дальше:

1. Выполнен autodetect.
2. TeamCity нашёл Maven build step по `pom.xml`.
3. Сохранена конфигурация.
4. Запущена первая сборка `master`.

Первая сборка `master` успешно выполнила `mvn clean test`.

---

## 14. Настройка веток и VCS trigger

В VCS Root проверены настройки веток:

```text
Default branch: refs/heads/master
Branch specification: +:refs/heads/*
```

В build configuration дополнительно был разрешён branch filter:

```text
+:*
```

Для автоматического запуска сборок был добавлен `VCS Trigger`.

Это нужно для автоматической сборки ветки:

```text
feature/add_reply
```

---

## 15. Настройка Maven build steps

После autodetect был один Maven step. Он был изменён и добавлен второй step.

Итоговая схема:

| Step                 | Maven goals    | Условие                                                |
|----------------------|----------------|--------------------------------------------------------|
| `Maven clean test`   | `clean test`   | `teamcity.build.branch.is_default does not equal true` |
| `Maven clean deploy` | `clean deploy` | `teamcity.build.branch.is_default equals true`         |

Логика:

- для `master` / default branch выполняется `mvn clean deploy`;
- для feature-веток выполняется `mvn clean test`.

---

## 16. Проверка deploy из master в Nexus

После настройки Maven deploy step была запущена сборка `master`.

В Build Log видно:

```text
Step 1/2: Maven clean test
Step 2/2: Maven clean deploy
Uploading to nexus: http://51.250.1.230:8081/repository/maven-releases/org/netology/plaindoll/0.0.2/plaindoll-0.0.2.pom
Uploading to nexus: http://51.250.1.230:8081/repository/maven-releases/org/netology/plaindoll/0.0.2/plaindoll-0.0.2.jar
```

В Nexus артефакт появился по пути:

```text
maven-releases/org/netology/plaindoll/0.0.2/
```

Файлы:

```text
plaindoll-0.0.2.jar
plaindoll-0.0.2.pom
maven-metadata.xml
```

## 17. Миграция build configuration в репозиторий

В TeamCity включены Versioned Settings:

```text
Project Settings -> Versioned Settings
```

Настройки:

```text
Synchronization enabled: ON
VCS root: https://github.com/SKISHCHENKO/example-teamcity.git
Format: Kotlin DSL
Settings path: .teamcity
```

Выбран вариант сохранения текущих настроек TeamCity в VCS:

```text
Use current settings from TeamCity and write them to VCS
```

После синхронизации в репозитории появился каталог:

```text
.teamcity/
```


## 18. Создание ветки `feature/add_reply`

```bash
cd ~/11-teamcity-HW/example-teamcity

git checkout master
git pull origin master
git checkout -b feature/add_reply
```


## 19. Добавление метода `sayHunterReply()`

В класс:

```text
src/main/java/plaindoll/Welcomer.java
```

добавлен метод:

```java
public String sayHunterReply() {
    return "The hunter is ready for a new journey.";
}
```

В коде также уже была реплика со словом `hunter`:

```java
return "Farewell, good hunter. May you find your worth in waking world.";
```

## 20. Добавление теста

В файл:

```text
src/test/java/plaindoll/WelcomerTest.java
```

добавлен тест:

```java
@Test
public void welcomerSaysHunterReply() {
    assertThat(welcomer.sayHunterReply(), containsString("hunter"));
}
```

## 21. Push feature-ветки и автоматическая сборка

Изменения отправлены в ветку:

```bash
git add src/main/java/plaindoll/Welcomer.java src/test/java/plaindoll/WelcomerTest.java
git commit -m "Add hunter reply"
git push -u origin feature/add_reply
```

После push TeamCity автоматически запустил сборку ветки `feature/add_reply`.

Результат:

```text
Branch: feature/add_reply
Tests passed: 6
```

Для feature-ветки выполнился `mvn clean test`, а deploy step был пропущен по условию.


## 22. Merge `feature/add_reply` в `master`

Ветка была влита в `master` локально:

```bash
git checkout master
git pull origin master
git merge --no-ff feature/add_reply -m "Merge feature/add_reply"
git push origin master
```

После push TeamCity автоматически запустил сборку `master`.

Результат после merge:

```text
Branch: master
Tests passed: 6
Maven clean deploy: Success
```

---

## 23. TeamCity artifacts

После `mvn clean deploy` артефакт был в Nexus, но во вкладке TeamCity `Artifacts` сначала `.jar` не отображался. Это нормально, потому что Nexus artifact и TeamCity build artifact — разные вещи.

Для публикации `.jar` в TeamCity artifacts в настройках build configuration было добавлено правило:

```text
Build Configuration -> General Settings -> Artifact paths
```

Правило:

```text
target/*.jar => jars
```

После повторной сборки `master` во вкладке `Artifacts` появились файлы:

```text
jars/original-plaindoll-0.0.2.jar
jars/plaindoll-0.0.2.jar
```


## 24. Проверка `.teamcity`

После включения Versioned Settings и настройки artifacts в репозитории проверяется наличие TeamCity DSL:

```bash
git checkout master
git pull origin master
find .teamcity -maxdepth 5 -type f -print
```

Проверка важных настроек:

```bash
grep -R "clean deploy\|clean test\|artifactRules\|target/.*jar\|teamcity.build.branch.is_default\|refs/heads" .teamcity || true
```

В `.teamcity` должны быть отражены:

1. VCS Root на GitHub fork.
2. Branch specification.
3. VCS Trigger.
4. Step `Maven clean test`.
5. Step `Maven clean deploy`.
6. Execution conditions.
7. Artifact rule `target/*.jar => jars`.


## 25. Итоговый результат

В результате выполнено:

- создан TeamCity Server;
- выполнена первичная настройка TeamCity;
- создан и авторизован TeamCity Agent;
- создан Nexus на отдельной VM CentOS 7;
- запущен Ansible playbook Netology для Nexus;
- сделан fork `example-teamcity`;
- TeamCity project создан на основе fork;
- autodetect Maven-конфигурации выполнен;
- настроены разные команды для `master` и feature-веток;
- `master` выполняет `mvn clean deploy`;
- feature-ветки выполняют `mvn clean test`;
- Maven artifact опубликован в Nexus;
- build configuration мигрирована в `.teamcity`;
- создана ветка `feature/add_reply`;
- добавлен метод `sayHunterReply()` со словом `hunter`;
- добавлен тест на слово `hunter`;
- feature-сборка прошла успешно;
- изменения влиты в `master`;
- TeamCity artifacts настроены;
- повторная master-сборка собрала `.jar` в `Artifacts`.

Ссылка на репозиторий:

```text
https://github.com/SKISHCHENKO/example-teamcity
```

---

## Скриншоты выполнения задания

### 1. Сеть и подсеть в Yandex Cloud

Созданная сеть `teamcity-net` и подсеть `teamcity-subnet-a` в Yandex Cloud.

![Созданная сеть teamcity-net и подсеть teamcity-subnet-a](img/task11_1.jpg)

---

### 2. VM TeamCity Server

VM `teamcity-server`: публичный IP `89.169.138.223`, внутренний IP `10.50.0.9`.

![VM teamcity-server](img/task11_2.png)

---

### 3. Первичный запуск TeamCity Server

Первичный запуск TeamCity Server и проблема с правами Docker volume (`Restarting`).

![Проблема с правами Docker volume TeamCity Server](img/task11_3.png)

---

### 4. Авторизованный TeamCity Agent

TeamCity Agent подключён, авторизован и находится в состоянии `Connected`.

![TeamCity Agent connected and authorized](img/task11_4.png)

---

### 5. Установка Nexus через Ansible

Успешное выполнение Ansible playbook для установки Nexus.

![Ansible playbook Nexus success](img/task11_5.png)

---

### 6. Репозитории Nexus

Nexus Repository Manager: список репозиториев, включая `maven-releases`.

![Nexus repositories](img/task11_6.png)

---

### 7. Настройки `maven-releases`

Настройки репозитория `maven-releases` в Nexus.

![Nexus maven-releases settings](img/task11_7.png)

---

### 8. Первая успешная сборка `master`

Первая успешная сборка `master` после autodetect Maven-конфигурации.

![TeamCity first master build](img/task11_8.png)

---

### 9. Успешный `Maven clean deploy`

Успешная сборка `master` с шагом `Maven clean deploy`.

![TeamCity Maven clean deploy success](img/task11_9.png)

---

### 10. Артефакт в Nexus

Артефакт `plaindoll-0.0.2.jar` опубликован в Nexus `maven-releases`.

![Artifact in Nexus maven-releases](img/task11_10.png)

---

### 11. Сборка `feature/add_reply`

Сборка feature-ветки `feature/add_reply`, тесты прошли успешно.

![TeamCity feature add reply build](img/task11_11.png)

---

### 12. TeamCity artifacts

Повторная сборка `master` после настройки TeamCity artifacts, `.jar` появился во вкладке `Artifacts`.

![TeamCity artifacts jar](img/task11_12.png)

---

### 13. История сборок

История сборок TeamCity: `master`, `feature/add_reply`, успешные и исправленные сборки.

![TeamCity build history](img/task11_13.png)

---

### 14. Созданные VM в Yandex Cloud

Список созданных VM в Yandex Cloud: `teamcity-server`, `teamcity-agent`, `nexus-01`.

![Yandex Cloud virtual machines](img/task11_14.png)

## 27. Удаление ресурсов 

```bash
yc compute instance delete teamcity-agent --folder-id "$YC_FOLDER_ID"
yc compute instance delete teamcity-server --folder-id "$YC_FOLDER_ID"
yc compute instance delete nexus-01 --folder-id "$YC_FOLDER_ID"
yc vpc security-group delete teamcity-sg --folder-id "$YC_FOLDER_ID"
yc vpc subnet delete teamcity-subnet-a --folder-id "$YC_FOLDER_ID"
yc vpc network delete teamcity-net --folder-id "$YC_FOLDER_ID"
```
