# 50 Смешанных заданий по управлению зависимостями
## Задания моделируют практические кейсы настройки зависимостей в коммерческих проектах, монорепозиториях и CI/CD пайплайнах.
## Блок 1: Версионирование, SemVer и разрешение конфликтов (1–10)
### Разрешение тупика зависимостей (Version Incompatibility): Пакет A требует intl: ^0.18.0, а пакет B требует intl: ^0.19.0. Решите проблему через dependency_overrides и оцените риски рантайм-крашей.
<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/eaf879f8-a1af-449d-89c0-40e3e5d6abf7" />

### Снятие ограничения каретки для пре-релиза: Подключите альфа-версию библиотеки flutter_bloc: 9.0.0-alpha.1 с правильной фиксацией пре-релизного тега.
<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/6fb11da9-5015-49dc-adf4-a5559d22ecc2" />

### Аудит безопасности зависимостей: Проверьте зависимости проекта на наличие известных уязвимостей с помощью сторонних сканеров или встроенного dart pub audit.
<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/48adae38-3446-49a2-a9f3-afee82e9db37" />

### Откат версии пакета: Понизьте версию сетевого клиента dio на один минорный релиз назад через файл манифеста и команду flutter pub downgrade.
<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/e31c85ad-13f8-4b6e-9617-0272b1e88066" />

### Блокировка мажорных обновлений в CI: Настройте команду запуска flutter pub get --enforce-lockfile в пайплайне сборщика для запрета неконтролируемого изменения pubspec.lock.
<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/19064b0f-54a2-47dd-9e46-ddbd905be869" />

### Выявление дублирующихся библиотек: Найдите с помощью flutter pub deps пакеты, реализующие схожий функционал (например, одновременное подключение http и dio).
<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/0d1f0b3c-cd81-440c-8577-c299550df47f" />

### Поиск устаревших не-Null-Safe библиотек: Проверьте зависимости на совместимость с современными стандартами Sound Null Safety.
<img width="1539" height="935" alt="image" src="https://github.com/user-attachments/assets/91980576-91f1-44d1-9cd4-071a1d0cfc67" />

### Ограничение платформенной совместимости: Объявите в манифесте секцию platforms: с указанием поддержки только android и ios.
<img width="1552" height="937" alt="image" src="https://github.com/user-attachments/assets/391f61cb-f1b8-4ede-9ce2-691723be9a41" />

### Контроль размера бандла (App Size Analysis): Соберите приложение с флагом --analyze-size и определите, какая библиотека занимает наибольший объем в мегабайтах.
<img width="1597" height="950" alt="image" src="https://github.com/user-attachments/assets/a3fcb0e9-0400-475a-b934-ffcb3f6511f4" />

### Миграция с устаревшего пакета: Замените заброшенный пакет сохранения настроек на актуальный shared_preferences, написав адаптер совместимости интерфейсов.
<img width="1585" height="937" alt="image" src="https://github.com/user-attachments/assets/8281a4a5-c8e8-43a6-84d1-e8b9a37e0fbc" />

## Блок 2: Мультимодульные монорепозитории и Git-пакеты (11–20)
### Проектирование монорепозитория: Создайте проект с корневым приложением app/ и тремя локальными пакетами в папке packages/: api_client, ui_kit, core_utils.
<img width="1583" height="904" alt="image" src="https://github.com/user-attachments/assets/6f3f39e4-e7bb-43a2-bd86-263c7b1739e1" />
<img width="1559" height="850" alt="image" src="https://github.com/user-attachments/assets/80c19d71-eb95-4cf5-8e2b-03db59a1b96b" />
<img width="1584" height="602" alt="image" src="https://github.com/user-attachments/assets/7f5c47db-6ffa-4481-91dd-72ad6f0c9186" />

### Сквозные относительные пути: Свяжите локальный пакет ui_kit с локальным пакетом core_utils через относительный путь path: ../core_utils.
<img width="1506" height="886" alt="image" src="https://github.com/user-attachments/assets/19c4160b-a401-47d5-9ce2-5477a2fa4102" />

### Git-пакет с авторизацией по SSH-ключу: Сконфигурируйте подключение закрытого репозитория GitLab по протоколу git@gitlab.com:....
<img width="1088" height="770" alt="image" src="https://github.com/user-attachments/assets/e67f85dd-1906-4e1a-9e64-8b7c6534e265" />

### Интеграция утилиты Melos: Подключите инструмент melos для синхронного запуска команд pub get и тестирования во всех пакетах монорепозитория.
<img width="1598" height="776" alt="image" src="https://github.com/user-attachments/assets/9cf3eee3-c87f-4507-8376-d7916d5b52d1" />

### Публикация пакета в сухом режиме (Dry Run): Проверьте готовность собственного пакета к публикации на pub.dev командой dart pub publish --dry-run.
<img width="1574" height="737" alt="image" src="https://github.com/user-attachments/assets/c837ed07-afb9-4e36-b9b1-63a4730ae1a0" />
<img width="1239" height="756" alt="image" src="https://github.com/user-attachments/assets/a4959744-16ee-4b75-8f58-c119a907bcac" />

### Исключение служебных файлов пакета: Настройте файл .pubignore в разрабатываемом пакете, чтобы исключить тестовые ассеты и локальные скрипты.
<img width="1582" height="715" alt="image" src="https://github.com/user-attachments/assets/f705c286-8759-4d6f-bfd2-c9c4bf687989" />
<img width="1579" height="791" alt="image" src="https://github.com/user-attachments/assets/5f191a2c-3ded-4a1c-8e95-d5684872fdfe" />
<img width="1393" height="765" alt="image" src="https://github.com/user-attachments/assets/5f83edd2-792d-46a1-92e5-b8603c2e46a1" />

### Спецификация README и CHANGELOG: Оформите файлы документации пакета в строгом соответствии с правилами начисления рейтинга Pub Points.
<img width="1231" height="712" alt="image" src="https://github.com/user-attachments/assets/dff228f0-d3c3-4d91-baa2-675218165140" />
<img width="1577" height="823" alt="image" src="https://github.com/user-attachments/assets/9f2413d8-2e34-4a85-8706-712376bc5145" />

### Настройка сквозного версионирования в монорепозитории: Реализуйте единый скрипт обновления версий всех взаимосвязанных локальных пакетов.
<img width="1541" height="905" alt="image" src="https://github.com/user-attachments/assets/20a86b73-c097-493e-a426-370e581ff596" />

### Тестирование локального плагина на примере: Создайте в папке плагина директорию example/ и свяжите её с родительским плагином через путь path: ../.
<img width="1539" height="854" alt="image" src="https://github.com/user-attachments/assets/88f43724-c5af-4287-89a9-e1d5a0617a93" />
<img width="1546" height="808" alt="image" src="https://github.com/user-attachments/assets/af2a7dff-4176-4ff6-9329-48f5127ace5d" />
<img width="1472" height="873" alt="image" src="https://github.com/user-attachments/assets/52476c6f-25c8-4e2c-8b63-395b0842a77e" />
<img width="992" height="433" alt="image" src="https://github.com/user-attachments/assets/dc0c2d52-50bd-43ae-a10b-0112614d150f" />

### Конфликт транзитивного Git-пакета: Разрешите конфликт, когда два локальных модуля ссылаются на разные ветки одного и того же внешнего Git-репозитория.
<img width="1509" height="837" alt="image" src="https://github.com/user-attachments/assets/57a1e9db-d652-4085-a8f9-c9d12238090b" />
<img width="1552" height="699" alt="image" src="https://github.com/user-attachments/assets/a4ae43a3-a786-43b5-967d-e0597ab6ad4b" />
<img width="1557" height="490" alt="image" src="https://github.com/user-attachments/assets/53826c0b-be37-4b69-abd0-15f997d545b7" />
<img width="1539" height="821" alt="image" src="https://github.com/user-attachments/assets/a2306d35-e4b9-4a71-88f9-3b8d7e3b83a8" />
<img width="1535" height="865" alt="image" src="https://github.com/user-attachments/assets/a66dc7fe-6d98-4bcb-bcf6-80434d1d87cc" />
<img width="1543" height="856" alt="image" src="https://github.com/user-attachments/assets/345e9a9c-1287-4734-b07c-4b0f5fe33af4" />
<img width="1223" height="496" alt="image" src="https://github.com/user-attachments/assets/d9e4ecfa-f4ba-4981-8758-a71cce508504" />
