# Механизм резервного сохранения и восстановления Exocortex

Документ описывает фактически реализованный поток recovery-архивов между
Settings проекта, локальным Servitor Backup и Saturn, а также обратный поток
восстановления проекта из сохранённого ZIP.

Поток архива и политика описаны по серверному контракту. После переноса
Linux-воркер запускается как `servitor-backupd` в `servitor-backup.service`.
Переход сохраняет ранее выданные credentials и identity проекта в Saturn.
Совместимые пути, HTTP-заголовки и имена на диске сохраняют исходное написание.
Нормативные
требования к составу архива, безопасности ZIP и restore находятся в
[Part 03. Backup And Recovery](./PART_03_BACKUP_AND_RECOVERY.md).

## 1. Что изменилось относительно старой схемы

- Расписание редактируется в Settings самого проекта, но его authoritative
  revision хранится в Saturn. Servitor Backup является аутентифицированным relay и
  исполнителем политики.
- Актуальные локальные маршруты — `/policy` и `/policy/runs`. Старые mutation
  routes `/schedule` и `/runs` возвращают HTTP 426.
- Запись policy использует `requestId` и `expectedRevision`, поэтому повтор
  запроса идемпотентен, а конкурентное изменение возвращает conflict.
- Кнопки ручной отправки в Saturn удалены. Сервисные маршруты ручного
  запуска отклоняют новые команды; уже принятые запуски могут завершиться.
- В текущих сервисах базовый профиль содержит recovery ZIP. Volt и Mastermind
  дополнительно имеют независимый по исполнению mirror pipeline. Один
  переключатель и часовой интервал в Settings этих сервисов атомарно меняют
  расписания обеих линий; состояние и результаты показаны отдельно.
- Saturn хранит authoritative policy, а экран Saturn Synchronization показывает
  её состояние без редактирования расписания. Servitor TUI также не задаёт
  частоту бэкапов.
- Общий выпуск Servitor и состояние локального воркера проверяют через
  `sudo servitor tui`. Канонический подписанный пакет включает воркер.
- Registry Servitor Backup расположен в `/var/lib/neptune/projects.json`, а не в
  `/etc/neptune/projects.json`.
- Файлы credentials проекта находятся в `/etc/neptune/clients/`.
- Текущая реализация Servitor Backup передаёт Saturn chunks размером не более 1 МиБ,
  даже если локальный default и capabilities допускают больше.
- Финальный путь Saturn включает namespace и, для не-default установки,
  `deploymentId`.
- Committed backup публикуется в каталоге Saturn Files. Оператор скачивает его
  оттуда и восстанавливает через собственный restore workflow проекта.
- Restore сохраняет backup policy как pending intent. Автоматические запуски
  возобновляются только после проверки source, destination, enrollment и
  применения новой revision.

## 2. Предварительное подключение проекта

Отдельный host recovery Window создаётся в Saturn Synchronization как
`Window recovery` и управляется из полной root TUI Servitor. В независимо
зашифрованный scope `window` входит только публичная forced-command привязка
ПК, включая явно пустую привязку. Восстановление заменяет её, проверяет
fingerprint и запускает Window с закрытым доступом. Временные grants, live
вывод, операторские SSH credentials и журналы в архив не входят. Установка
доверенных binary/unit/accounts выполняется до restore. Ограниченная консоль
`windowops` не получает импорт архива или экспорт recovery-ключа. Расписание
для Window не добавляется: точка восстановления — последний успешно
сохранённый ручной архив. Реализация проверена локально; публикация и prod
qualification остаются отдельными этапами.

До настройки расписания проект должен быть enrolled в Saturn и зарегистрирован
в единственном Servitor Backup daemon данного Linux-хоста.

Отвязка выполняется из карточки Backup самого сервиса. Backend передаёт в
локальный Servitor только свой зарегистрированный `project_id`; Servitor создаёт
наблюдаемую задачу и запрещает одновременную операцию жизненного цикла Servitor Backup.
Servitor Backup атомарно выключает оба расписания и прекращает принимать новые задания,
ожидает завершения уже принятых archive и mirror передач, удаляет только
незавершённые локальные spool-файлы проекта и помечает их задачи как abandoned,
затем через свой
scoped Saturn producer token отключает удалённую identity. Saturn выключает
desired policy, завершает ожидающие команды и старые setup codes, инвалидирует producer token и
mirror/reader device credentials. Запись service identity и уже сохранённые
архивы остаются для повторного подключения с новым setup code. После
подтверждения Saturn Servitor Backup удаляет только регистрацию этого проекта; Servitor
заменяет локальные файлы credentials недействующими значениями и удаляет его
`/etc/neptune/projects/<project>.env`. Общий daemon и другие проекты не
затрагиваются. При недоступности Saturn задача завершается ошибкой, проект
остаётся с выключенными расписаниями и может повторить отвязку.
Saturn хранит только хеш отозванного producer token для повторного подтверждения
уже выполненной отвязки после потери ответа. Он не даёт доступ к архивам и
удаляется при следующем enrollment.

```text
Saturn → Backup/Synchronization enrollment
 │
 │ оператор создаёт одноразовый setup code
 │ срок действия: 15 минут
 ▼
Settings проекта → Connect backup worker / Repair
 │
 │ передаёт setup code локальному Servitor
 ▼
Servitor Linux
 │
 ├─ устанавливает или повторно использует общий servitor-backupd
 ├─ redeem-ит setup code в Saturn
 ├─ получает scoped producer identity:
 │    serviceId
 │    slug
 │    namespaceSlug
 │    deploymentId
 │    Saturn producer token
 │
 ├─ создаёт отдельные credentials проекта:
 │    /etc/neptune/clients/<project>.control.token
 │    /etc/neptune/clients/<project>.export.token
 │    /etc/neptune/clients/<project>.saturn.token
 │
 ├─ создаёт registration env:
 │    /etc/neptune/projects/<project>.env
 │
 └─ выполняет:
      servitor-backupd register-project <project-id> <project-env-file>
 ▼
Servitor Backup project registry
 │
 │ /var/lib/neptune/projects.json
 │
 │ хранит для каждого deployment:
 │ project ID
 │ loopback export URL
 │ пути к control/export/Saturn token files
 │ Saturn slug или Register key для него
 │ enabled/interval/NextRunAt
 │ applied policy revision и paused flag
 │ optional mirror/reader registration
 ▼
Проект
 │
 │ получает bind-mounted control/export tokens
 │ и после enrollment пересоздаётся только его Compose service,
 │ чтобы новый credential inode гарантированно попал в контейнер
```

Один `servitor-backupd` обслуживает несколько проектов на хосте. Проекты имеют разные
control, export и Saturn producer credentials и не могут управлять чужой
политикой или записывать архивы в чужой namespace.

## 3. Настройка автоматического расписания

```text
Settings проекта
 │
 │ пользователь:
 │
 ├─ включает Enable automatic backups
 └─ задаёт interval в целых часах (для двух пайплайнов: 1–168)
 ▼
Frontend проекта
 │
 ├─ GET <project-policy-api>
 └─ PUT <project-policy-api>
 │
 │ сохраняет requestId только как hint для безопасного retry
 │ и каждые 5 секунд обновляет policy status
 ▼
Backend проекта
 │
 │ проверяет operator session и mutation/CSRF authorization
 │
 │ обращается к локальному Servitor Backup через Unix socket:
 │ /run/neptune/neptuned.sock
 │
 │ Host: neptune.local
 │ X-Neptune-Token: <PROJECT_CONTROL_TOKEN>
 │
 ├─ GET /v1/projects/<deployment-id>/policy
 │
 ├─ PUT /v1/projects/<deployment-id>/policy
 │    {
 │      "kind":"schedule",
 │      "pipeline":"archive",
 │      "enabled":true,
 │      "intervalHours":24,
 │      "expectedRevision":17,
 │      "requestId":"<uuid>"
 │    }
 │
 ├─ GET /v1/projects/<deployment-id>/policy/runs
 │
 └─ GET /v1/projects/<deployment-id>/status
 ▼
Servitor Backup
 │
 ├─ находит точную registration по deployment-id
 ├─ читает соответствующий control token file
 ├─ сравнивает X-Neptune-Token в constant time
 ├─ не принимает service ID, destination или credential из request body
 └─ передаёт policy operation в Saturn от имени enrolled producer
 ▼
Kernel Register
 │
 │ Authorization: Bearer <KERNEL_SERVICE_TOKEN>
 │
 │ Servitor Backup разрешает только нужные координаты Saturn:
 │ services.saturn.sni
 │ services.saturn.port
 │
 │ исходный Register snapshot содержит только volt:// references
 │ snapshot с checksum сохраняется как:
 │ /var/lib/neptune/register-lkg.json
 │
 │ resolved значения возвращаются Kernel и живут только в памяти
 ▼
Saturn service-owned policy API
 │
 │ Authorization: Bearer <PROJECT_SATURN_PRODUCER_TOKEN>
 │
 ├─ GET  /api/v1/neptune/agent/policy
 ├─ PUT  /api/v1/neptune/agent/policy
 └─ GET  /api/v1/neptune/agent/policy/runs
 ▼
Saturn policy database
 │
 ├─ producer identity выбирает service/deployment scope
 ├─ expectedRevision защищает от lost update
 ├─ requestId обеспечивает idempotency
 ├─ schedule mutation увеличивает desired revision
 └─ изменение interval не создаёт немедленный run
```

Ответ policy имеет форму:

```json
{
  "schema": "exocortex.backup.policy.v1",
  "owner": "service",
  "scope": {
    "serviceId": "...",
    "service": "chronos",
    "deploymentId": "vps-a",
    "mirrorRoot": null
  },
  "revision": 18,
  "appliedRevision": 17,
  "paused": false,
  "archive": {
    "enabled": true,
    "intervalHours": 24
  },
  "mirror": null,
  "observed": {
    "online": true,
    "lastSeenAt": "...",
    "version": "...",
    "archive": {
      "state": "complete",
      "lastSuccessAt": "...",
      "nextRunAt": "..."
    }
  }
}
```

`revision` означает authoritative desired state в Saturn. `appliedRevision`
означает revision, которую уже подтвердил Servitor Backup. Сохранённое расписание не
равно доказанному backup: UI отдельно показывает last seen, last success,
NextRunAt, active state и latest error.

### 3.1 Базовый и расширенный профили

| Профиль | Текущие сервисы | Данные и управление |
| --- | --- | --- |
| Базовый | Kernel, Chronos, Saturn, Laboratory | Один recovery ZIP (`archive`). Settings меняет его `enabled` и целочисленный интервал 1–8760 часов через mutation `kind: "schedule", pipeline: "archive"`. |
| Расширенный | Volt, Mastermind | Recovery ZIP (`archive`) и отдельное зеркало (`mirror`): `personal.volt` у Volt, дерево Vault у Mastermind. Одна пара контролов в Settings отправляет `kind: "schedule-all"` с `enabled`, целым `intervalHours` 1–168, `expectedRevision` и `requestId`; Saturn в одной транзакции записывает обе политики и одну новую revision. |

У каждого расширенного пайплайна свои экспорт, состояние, `nextRunAt`,
`lastSuccessAt` и ошибки. Успешный ZIP не скрывает сбой зеркала. При чтении
ранее созданного профиля разные значения archive и mirror сохраняются и
показываются как расхождение; чтение страницы само их не выравнивает.
Следующее явное изменение общего переключателя или интервала согласует оба.
Неизменённый импортированный mirror-интервал в минутах не округляется до
часов. Restore сохраняет исходное намерение каждой линии и возобновляет
исполнение только после проверки новой applied revision.

Ручное `Create and download snapshot` сохраняет ZIP на компьютере оператора.
Оно не запускает Servitor Backup и не заменяет автоматическую отправку в Saturn.
Сервисные `POST .../policy/runs` отклоняют новые ручные отправки; `GET` history
остаётся доступным для наблюдения. Браузер удаляет сохранённые подсказки
повтора старых `POST .../runs`, чтобы не отправить их после обновления UI.

## 4. Доставка policy и команд в Servitor Backup

```text
Servitor Backup RemoteControlWorker
 │
 │ каждые 15 секунд выполняет outbound check-in
 │ входящий порт на VPS не нужен
 ▼
POST /api/v1/neptune/agent/check-in
Authorization: Bearer <PROJECT_SATURN_PRODUCER_TOKEN>
 │
 │ {
 │   "clientInstanceId":"<stable-client-id>",
 │   "projectId":"<deployment-id>",
 │   "version":"<neptune-version>",
 │   "appliedRevision":17,
 │   "archive":{
 │     "active":false,
 │     "state":"complete",
 │     "lastAttemptAt":"...",
 │     "lastSuccessAt":"...",
 │     "nextRunAt":"...",
 │     "error":null
 │   },
 │   "commandResults":[...]
 │ }
 ▼
Saturn
 │
 ├─ записывает observed state и lastSeenAt
 ├─ подтверждает завершённые command results
 ├─ возвращает desired policy revision
 └─ возвращает до 20 pending commands с expiresAt
 ▼
Servitor Backup
 │
 ├─ атомарно применяет более новую revision к projects.json
 ├─ сохраняет applied revision
 ├─ сохраняет remote command journal в SQLite
 └─ ранее принятые archive.run/mirror.run выполняет только один раз для command ID
```

Если Saturn временно недоступен, последнее уже применённое локальное расписание
остаётся активным. Новая policy считается применённой только после check-in или
успешного синхронного relay и записи той же revision в registry.

## 5. Создание recovery ZIP

```text
Servitor Backup BackupWorker
 │
 ├─ каждые 30 секунд проверяет локальный NextRunAt
 ├─ либо завершает ранее принятый archive.run command
 ├─ не запускает работу при policy_paused = true
 ├─ допускает только один активный archive run одного проекта
 └─ ограничивает общую параллельность значением MaxParallelProjects
      default: 4
 ▼
Внутренний endpoint проекта
 │
 │ зарегистрированный loopback URL, обычно:
 │ POST http://127.0.0.1:<port>/api/.../internal/neptune/backup
 │
 │ Authorization: Bearer <PROJECT_EXPORT_TOKEN>
 │ Accept-Encoding: identity
 │
 │ endpoint недоступен через публичный reverse proxy
 ▼
Общий backup builder проекта
 │
 ├─ создаёт тот же полный logical ZIP,
 │    который используется ручным backup и restore
 ├─ Content-Type: application/zip
 ├─ Content-Length: точный размер
 ├─ не использует content encoding
 ├─ включает non-secret backup policy intent
 └─ не включает bearer tokens, setup codes, .env и plaintext secrets
 ▼
Servitor Backup ProjectBackupExporter
 │
 ├─ принимает только loopback HTTP(S)
 ├─ ограничивает архив максимумом 8 ГиБ
 ├─ ограничивает полный export одним часом
 ├─ требует progress не реже одного раза в 60 секунд
 └─ потоково записывает ответ без преобразования ZIP
 ▼
Servitor Backup spool
 │
 ├─ создаёт файл mode 0600:
 │    /var/lib/neptune/spool/<project-id>-<run-id>.zip
 ├─ записывает точные bytes проекта
 ├─ Flush(flushToDisk: true)
 ├─ вычисляет SHA-256 во время записи
 ├─ сверяет Content-Length
 └─ сохраняет run metadata в SQLite WAL:
      /var/lib/neptune/neptune.db
```

Servitor Backup не открывает ZIP, не добавляет и не удаляет members, не перепаковывает,
не сжимает повторно и не меняет его формат. Saturn получает ровно те bytes,
которые принимает ручной restore проекта.

Локальные состояния archive run:

```text
exporting
  → spooled
  → uploading
  → complete

ошибка после создания spool:
  → retry-wait

неполный export:
  → export-failed
```

## 6. Разрешение destination

```text
Servitor Backup
 │
 │ читает /etc/neptune/kernel.token
 │
 └─ GET /api/v1/register/snapshot
      Authorization: Bearer <KERNEL_SERVICE_TOKEN>
 ▼
Kernel Register
 │
 │ Servitor Backup запрашивает только:
 │ services.saturn.sni
 │ services.saturn.port
 │ services.saturn.paths.backup_ingest
 │ и, если slug не закреплён registration:
 │ services.<project>.backup.saturn_slug
 │
 │ POST /api/v1/register/resolve разрешает volt:// references
 │ реальные значения остаются в памяти Servitor Backup
 ▼
Servitor Backup
 │
 │ отдельно читает локальный producer token:
 │ /etc/neptune/clients/<project-id>.saturn.token
 │
 └─ строит HTTPS base URL Saturn Backup API
```

Изменение Register применяется только к новой работе и не перенаправляет уже
идущую upload-сессию. В рамках процесса Servitor Backup может продолжить с последним
успешно разрешённым Saturn target; после полного рестарта resolved secrets
должны быть снова получены через Kernel.

## 7. Resumable upload в Saturn

```text
Saturn Backup API
 │
 ├─ GET /api/v1/backups/capabilities
 │    └─ Servitor Backup требует:
 │       schema = saturn.backup-ingest.capabilities.v1
 │       protocolVersion = 1
 │       resumable = true
 │       checksum = sha256
 │       maxChunkBytes >= 1
 │
 ├─ POST /api/v1/backups/<service-slug>/runs
 │    Authorization: Bearer <PROJECT_SATURN_PRODUCER_TOKEN>
 │    Idempotency-Key: neptune-<sha256(client+project+run)>
 │
 │    {
 │      "filename":"<project>-<yyyyMMddTHHmmssZ>.zip",
 │      "createdAt":"<UTC ISO timestamp>",
 │      "backupType":"full",
 │      "expectedSize":...,
 │      "sha256":"...",
 │      "sourceVersion":"<neptune-version>",
 │      "encrypted":false
 │    }
 │
 ├─ HEAD /api/v1/backups/<service-slug>/runs/<saturn-run-id>/upload
 │    Authorization: Bearer <PROJECT_SATURN_PRODUCER_TOKEN>
 │    └─ Saturn возвращает текущий Upload-Offset
 │
 ├─ PATCH /api/v1/backups/<service-slug>/runs/<saturn-run-id>/upload
 │    Authorization: Bearer <PROJECT_SATURN_PRODUCER_TOKEN>
 │    Upload-Offset: <exact-offset>
 │    Content-Length: <exact-chunk-size>
 │    Content-Type: application/offset+octet-stream
 │    └─ текущий Servitor Backup отправляет chunks не более 1 МиБ
 │
 └─ POST /api/v1/backups/<service-slug>/runs/<saturn-run-id>/complete
      Authorization: Bearer <PROJECT_SATURN_PRODUCER_TOKEN>
      └─ server-side verification может выполняться до 15 минут
```

Saturn авторизует namespace не по одному path slug, а по producer identity.
Path slug должен совпасть с этой identity. Producer может создавать, продолжать,
завершать и читать статус только собственных runs; он не может перечислять,
скачивать или удалять committed backups и менять retention.

## 8. Commit и receipt в Saturn

```text
Saturn Backup Ingest
 │
 ├─ резервирует per-service quotas транзакционно
 ├─ проверяет maxBackupBytes
 ├─ проверяет dailyQuotaBytes и storedQuotaBytes
 ├─ проверяет maxConcurrentRuns
 ├─ сохраняет partial object под:
 │    _system/incoming/backups/<service-id>/<run-id>.part
 ├─ принимает только exact Upload-Offset
 └─ после complete повторно вычисляет полный size и SHA-256
 ▼
Проверка результата
 │
 ├─ size или SHA-256 не совпали
 │    ├─ partial object удаляется или помечается failed
 │    ├─ final object не публикуется
 │    └─ receipt не создаётся
 │
 └─ size и SHA-256 совпали
      ├─ partial object атомарно переносится в final path
      ├─ previous backup не перезаписывается
      ├─ run становится complete
      └─ создаётся immutable receipt
 ▼
Финальное хранение
 │
 │ # sync inner services/<namespace-slug>/<deployment-id?>/<YYYY>/<MM>/<DD>/
 │   <ISO-stamp>_full_<saturn-run-id>_<filename>.zip
 │
 │ deployment-id отсутствует только для legacy/default identity
 │
 │ пример:
 │ # sync inner services/chronos/vps-a/2026/09/20/
 │   2026-09-20T12-00-00-000Z_full_<run-id>_chronos-20260920T120000Z.zip
 ▼
Saturn receipt
 │
 │ {
 │   "schema":"vault.service-backup-receipt.v1",
 │   "runId":"<saturn-run-id>",
 │   "serviceId":"<producer-service-id>",
 │   "serviceSlug":"<service-slug>",
 │   "logicalPath":"/backups/chronos/vps-a/...zip",
 │   "sizeBytes":...,
 │   "sha256":"...",
 │   "committedAt":"..."
 │ }
 ▼
Saturn Files catalog
 │
 ├─ принимает уже существующий verified object
 ├─ создаёт folder/resource metadata под системным Backups root
 ├─ сохраняет тот же size, SHA-256 и MIME type
 └─ делает архив доступным owner через обычный Files UI
```

Retention выбирается Saturn по policy producer identity. Reference defaults:
7 daily, 4 weekly, 12 monthly и 3 yearly. Servitor Backup не имеет права удалять
удалённые архивы.

## 9. Завершение и retry в Servitor Backup

```text
Servitor Backup
 │
 │ сравнивает Saturn receipt с локальным spool:
 │ receipt.sizeBytes == local size
 │ receipt.sha256 == local SHA-256
 │
 ├─ совпадает
 │    ├─ сохраняет state = complete в SQLite
 │    ├─ очищает SpoolPath в run metadata
 │    ├─ удаляет локальный ZIP
 │    ├─ для scheduled run ставит следующий NextRunAt через N часов
 │    ├─ ранее принятый manual run не сдвигает независимое расписание
 │    └─ передаёт success в следующем Saturn check-in
 │
 └─ network/restart/server/receipt error
      ├─ оставляет ZIP в spool
      ├─ сохраняет metadata и error в SQLite
      ├─ переводит run в retry-wait
      ├─ повторяет попытку через 15 минут
      ├─ повторно использует idempotency key
      └─ продолжает с Upload-Offset, подтверждённого Saturn
```

При старте Servitor Backup читает SQLite и возобновляет recoverable runs, если их spool
существует. Disabling schedule запрещает новые scheduled runs, но не уничтожает
уже принятый upload. Orphan spool очищается только по journal state и bounded
startup cleanup.

## 10. Ручной backup проекта

Ручной download не проходит через Servitor Backup и Saturn:

```text
Settings проекта → Create and download snapshot
 │
 ▼
Backend проекта → общий backup builder
 │
 ▼
тот же logical ZIP
 │
 ▼
браузер пользователя
```

Manual, automatic и pre-update backup используют один формат и один набор
authoritative данных. Отличается только transport destination:

```text
Manual:    builder → browser
Automatic: builder → Servitor Backup spool → Saturn
Update:    builder → browser ZIP download → Servitor RAM/tmpfs
Restore:   любой совместимый ZIP → project inspect/restore workflow
```

## 11. Восстановление проекта из Saturn backup

Servitor Backup и Saturn не интерпретируют доменные records проекта. Restore выполняет
сам проект, потому что только его версия знает schema, migrations, write barrier
и порядок восстановления.

```text
Saturn owner UI → Files → Backups
 │
 │ оператор выбирает архив конкретного service/deployment/date
 ▼
Saturn Files API
 │
 └─ GET /api/v1/files/<resource-id>/content
      Cookie/session owner authorization
      recent reauthentication для защищённого ресурса
      Range поддерживается
      ETag: "sha256-<artifact-sha256>"
 ▼
Компьютер оператора
 │
 │ сохраняет точный ZIP
 │ для encrypted profile отдельно сохраняется recovery key/identity
 ▼
Settings проекта → Restore snapshot
 │
 │ пользователь выбирает локальный ZIP через native file picker
 ▼
Project preflight / inspect
 │
 ├─ проверяет compressed-size limit
 ├─ проверяет ZIP central directory
 ├─ отклоняет absolute paths, .., links и duplicate names
 ├─ проверяет member count, member sizes и expansion ratio
 ├─ проверяет manifest schema и source compatibility
 ├─ проверяет allow-listed members
 ├─ проверяет SHA-256 каждого declared member
 ├─ парсит и валидирует records до mutation
 └─ показывает оператору filename, createdAt, schema, scope и replace mode
 ▼
Явное подтверждение restore
 │
 │ пользователь подтверждает замену текущего состояния
 ▼
Project restore engine
 │
 ├─ создаёт transaction rollback или verified pre-restore snapshot
 ├─ включает maintenance/write barrier
 ├─ восстанавливает settings и identities
 ├─ восстанавливает основные records и relations
 ├─ атомарно переключает file state, если он есть
 ├─ перестраивает derived indexes
 ├─ завершает старые operator sessions
 ├─ выполняет invariants и health checks
 │
 ├─ success
 │    ├─ commit
 │    ├─ audit с archive digest и result
 │    └─ повторная авторизация оператора
 │
 └─ failure
      ├─ rollback database transaction
      ├─ либо возврат verified pre-restore snapshot
      └─ сервис не сообщает healthy partial restore
```

### Application restore routes

| Проект | Inspect/preflight | Apply restore |
| --- | --- | --- |
| Kernel | `POST /api/backup/inspect` | `POST /api/backup/restore` |
| Volt | `POST /api/v1/backup/inspect` | `POST /api/v1/backup/restore` |
| Chronos | `POST /api/backup/inspect` | `POST /api/backup/restore` |
| Laboratory | `POST /api/admin/restore/inspect` | `POST /api/admin/restore` |
| Perimetr | `POST /v1/backups/preflight` | `POST /v1/backups/import` |
| Mastermind | owner operation `kind=restore`, затем inspect | apply внутри durable restore operation |
| Saturn | `/api/v1/operator/recovery/restores/*` | validate, затем explicit apply |

Имена маршрутов различаются, но boundary один: полная проверка архива должна
завершиться до первого изменения live state.

## 12. Восстановление backup policy

Backup ZIP содержит non-secret intent расписания, но восстановление данных не
должно автоматически запускать старое расписание или повторять старые manual
commands.

```text
Project restore engine
 │
 ├─ извлекает из ZIP:
 │    schema = exocortex.backup.intent.v1
 │    archive.enabled
 │    archive.intervalHours
 │    optional mirror.enabled/intervalMinutes
 │    sourceRevision
 │
 ├─ сохраняет intent как local pending restore journal
 └─ показывает:
      Restored policy · pending verification
      Execution is paused
 ▼
Settings → Verify and resume restored policy
 │
 ▼
Backend проекта → Servitor Backup
 │
 ├─ GET /v1/projects/<deployment>/policy
 │
 └─ PUT /v1/projects/<deployment>/policy
      {
        "kind":"restore",
        "requestId":"<stable-uuid>",
        "expectedRevision":<current-revision>,
        "archive":{
          "enabled":true,
          "intervalHours":24
        },
        "mirror":null
      }
 ▼
Saturn
 │
 ├─ проверяет expectedRevision
 ├─ сохраняет восстановленный desired intent
 ├─ устанавливает policy_paused = true
 ├─ увеличивает revision
 └─ завершает старые pending archive.run/mirror.run как
      policy_restored_pending_verification
 ▼
Servitor Backup verification
 │
 ├─ HEAD <registered-project-export-url>
 │    Authorization: Bearer <PROJECT_EXPORT_TOKEN>
 │    требует X-Neptune-Ready: 1
 │
 ├─ для mirror также проверяет source endpoint
 ├─ проверяет enrolled Saturn destination
 └─ при любой ошибке оставляет policy paused и journal сохранённым
 ▼
Backend проекта → Servitor Backup → Saturn
 │
 └─ PUT policy
      {
        "kind":"resume",
        "requestId":"<stable-uuid>",
        "expectedRevision":<restored-revision>
      }
 ▼
Saturn + Servitor Backup
 │
 ├─ снимают paused
 ├─ создают следующую revision
 ├─ Servitor Backup атомарно применяет её локально
 ├─ NextRunAt рассчитывается заново по восстановленному interval
 └─ pending journal удаляется только когда
      revision == appliedRevision и paused == false
```

Недоступный Kernel, Saturn, export endpoint или mirror destination не приводит
к подмене интервала на default и не включает расписание частично.

## 13. Особая ветка Mastermind

Mastermind создаёт зашифрованный полный archive и связывает его с generation
writer barrier.

```text
Servitor Backup → Mastermind Core
 │
 │ POST /api/internal/neptune/backup
 │ Authorization: Bearer <PROJECT_EXPORT_TOKEN>
 │ X-Neptune-Purpose: archive
 ▼
Mastermind Core
 │
 ├─ проверяет, что restored backup policy не pending
 ├─ останавливает/координирует writers
 ├─ создаёт consistent generation snapshot
 ├─ шифрует recovery ZIP
 └─ возвращает:
      Content-Type: application/zip
      Content-Length: <size>
      X-Mastermind-Generation: <generation>
      X-Content-SHA256: <sha256>
 ▼
Servitor Backup
 │
 ├─ сверяет generation receipt с фактически записанным spool
 ├─ отправляет Saturn run с encrypted = true
 └─ требует capability archiveEncryptionDeclaredPerRun = true
 ▼
Saturn commit
 │
 │ size/SHA-256 verified, receipt создан
 ▼
Servitor Backup → Mastermind Core
 │
 └─ POST <export-url>/receipt
      Authorization: Bearer <PROJECT_EXPORT_TOKEN>
      X-Neptune-Purpose: archive
      {"generation":...,"size":...,"sha256":"..."}
 ▼
Mastermind Core
 │
 └─ подтверждает exact remote commitment этой generation
```

Восстановление Mastermind требует зашифрованный ZIP и отдельно сохранённую
recovery identity/key. Архив проверяется до mutation, затем данные и обязательное
состояние переключаются как согласованная generation; при ошибке используется
pre-restore safety backup.

## 14. Границы хранения и доверия

```text
/etc/neptune/clients/<project>.control.token
  └─ Backend проекта → локальный Servitor Backup control API

/etc/neptune/clients/<project>.export.token
  └─ Servitor Backup → loopback export endpoint проекта

/etc/neptune/clients/<project>.saturn.token
  └─ Servitor Backup → Saturn policy/check-in/backup API

/var/lib/neptune/projects.json
  └─ registrations, applied policy revision, NextRunAt

/var/lib/neptune/neptune.db
  └─ backup run journal, remote commands, retry/upload metadata

/var/lib/neptune/spool/<project>-<run>.zip
  └─ временный exact-byte ZIP до verified Saturn receipt

/var/lib/neptune/register-lkg.json
  └─ checksummed Register references; resolved values не сохраняются

Saturn _system/incoming/backups/...
  └─ незавершённые resumable uploads

Saturn # sync inner services/<namespace>/<deployment>/...
  └─ immutable committed recovery archives

Компьютер оператора
  └─ скачанная recovery copy и, если требуется, отдельный recovery key
```

Основные trust boundaries:

- project control token не является export или Saturn producer token;
- каждый producer token ограничен одной service/deployment identity;
- Kernel service token разрешает только Register values, а не backup upload;
- Servitor Backup транспортирует opaque ZIP и не отвечает за доменную корректность
  restore;
- Saturn проверяет transport integrity и quotas, но не выполняет application
  restore;
- только backend проекта валидирует schema и изменяет своё live state.

## 15. Реализация в исходниках

Основные точки входа:

- `neptune/docs/service-owned-policy.md` — актуальный policy contract;
- `neptune/docs/PROJECT_INTEGRATION.md` — регистрация проекта;
- `neptune/src/Neptune.Linux/Program.cs` — Unix-socket API Servitor Backup;
- `neptune/src/Neptune.Linux/ServicePolicyClient.cs` — relay policy в Saturn;
- `neptune/src/Neptune.Linux/RemoteControlWorker.cs` — check-in и command queue;
- `neptune/src/Neptune.Linux/BackupWorker.cs` — scheduler, retry и upload flow;
- `neptune/src/Neptune.Core/ProjectBackupExporter.cs` — exact-byte export;
- `neptune/src/Neptune.Core/BackupCoordinator.cs` — spool и idempotency key;
- `neptune/src/Neptune.Core/SaturnBackupClient.cs` — resumable Saturn upload;
- `neptune/src/Neptune.Core/NeptuneStateStore.cs` — SQLite journal;
- `saturn/apps/api/src/service-backup-policy.ts` — authoritative policy;
- `saturn/apps/api/src/neptune-fleet.service.ts` — desired/observed state;
- `saturn/apps/api/src/backup.controller.ts` — producer and owner API;
- `saturn/packages/backup-ingest/src/backup.service.ts` — quotas, commit, receipt,
  catalog publication and retention;
- `saturn/packages/file-core/src/file.service.ts` — публикация и скачивание
  committed backup через Files;
- `kernel/src/backup-policy.js` — общий Settings policy UI;
- `kernel/server/backup-policy.js` — restore-aware policy adapter;
- `volt/server/backup-policy.js` — интеграция Volt;
- `chronos/app/backup_policy.py` — интеграция Chronos;
- `laboratory/services/api/src/backup-policy.js` — интеграция Laboratory;
- `mastermind/src/mastermind/backup_policy.py` — интеграция Mastermind.
