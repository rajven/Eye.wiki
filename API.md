# API

Система предоставляет программный интерфейс (`/api.php`) для интеграции с внешними системами:
billing, DHCP-серверами, DNS, мониторингом, скриптами. Ответы всегда JSON в кодировке
UTF-8.

Две группы методов:

* **методы сущностей** — полный набор для единиц абонентов (`group`), абонентов (`user`), их
  ip-записей (`address`), сетевых фильтров и их групп с правилами (`filter`, `filtergroup`,
  `filtergrouprule`), шэйперов (`queue`) и сетевых устройств (`device`): поиск, создание, правка, удаление;
* **специальные методы** — старые методы (`get=user_auth`, `get=user`, `send=dhcp`, `send=user_ip`)
  и универсальное чтение любой разрешённой таблицы (`get=table_record`, `get=table_list`), плюс
  сервисные методы для DHCP-сервера и статистики подсетей.

Список разделов: 
* [[#auth]] авторизация
* [[#rights]] права
* [[#format]] формат запросов
* [[#entities]] методы сущностей
* [[#fields]] поля сущностей
* [[#delete]] удаление и `force`
* [[#monitoring]] устройство как хост мониторинга
* [[#special]] специальные методы
* [[#tables]] чтение таблиц
* [[#security]] безопасность
* [[#examples]] примеры

---

<a name="auth"></a>
## Авторизация

Каждый запрос должен содержать ключ клиента:

* `api_key` — ключ клиента (не короче 20 символов). Он выдаётся **один раз** при создании или
  перевыпуске в форме клиента, в базе от него хранится только хеш, и обратно его не покажет ни интерфейс,
  ни API; утраченный ключ заменяется новым.

Именем клиента считается **тот, чей ключ совпал**. `login` и `api_login` на авторизацию больше не влияют: старый интеграционный код может продолжать их слать, но права запроса определяются исключительно по ключу.

```bash
curl -s "http://eye.example.com/api.php?api_key=СЕКРЕТ&get=users&search=User1"
```

---

<a name="rights"></a>
## Права клиента

Права общие для интерфейса и API (`customers.rights`):

| право | кто | что умеет в API |
|---|---|---|
| `1` | администратор | читает и меняет всё |
| `2` | оператор | читает всё; меняет только те поля, которые разрешены ему и в интерфейсе (`user_list`: `login`, `description`; `user_auth`: `description`, `dns_name`, `dns_ptr_only`, `firmware`), остальное отвечает `403` с именем поля |
| `3` | только чтение | читает, на `send=add_*`, `send=update_*`, `send=del_*` получает `403` |

Ошибка прав выглядит так:

```json
{"error":"Not enough rights to change a record of user for this customer","entity":"user"}
```

---

<a name="format"></a>
## Формат запросов

* Действие — параметр `get=` или `send=`; имя сущности работает в единственном числе, множественном
  числе и по alias (см. таблицу ниже).
* Поля записи передаются тремя способами, которые можно комбинировать:
  * обычными параметрами запроса: `send=add_device&device_name=SW-1&ip=10.0.0.1`;
  * json-строкой в параметре `data`: `send=update_user&id=42&data={"enabled":0,"blocked":1}`;
  * телом запроса с заголовком `Content-Type: application/json` — тогда в json лежат только поля,
    а `api_key`, `send`, `id` остаются в строке запроса:

    ```bash
    curl -s -H 'Content-Type: application/json' \
         -d '{"login":"sidor","ou_id":12,"description":"новый абонент"}' \
         "http://eye/api.php?api_key=СЕКРЕТ&send=add_user"
    ```

Коды ответа:

| код | когда |
|---|---|
| `200` | чтение, правка, удаление |
| `201` | запись создана (`send=add_*`, `send=dhcp`, `send=user_ip`) |
| `400` | нет обязательных полей, поле не проходит проверку, запись занята (см. [[#delete]]), `Unknown action` |
| `403` | клиент без права на изменение (см. [[#rights]]) |
| `404` | записи нет по `id` или по уникальному ключу |
| `500` | база не приняла запись |

Ошибки валидации всегда называют поле и причину:

```json
{"error":"Invalid parameters","fields":{"ip":"the address belongs to no subnet of the installation"}}
{"error":"Invalid parameters","fields":{"monitoring":"the field belongs to the device now, edit that record instead"}}
{"error":"Invalid parameters","fields":{"dstport":"ports must look like 80 or 80-90 or 80:25"}}
```

Неизвестное поле — тоже `400` (`"unknown field of a device"`), ни одно поле не отбрасывается молча.
Отсутствующие обязательные поля называются все сразу:

```json
{"error":"Invalid parameters","fields":{"login":"required field","ou_id":"required field"}}
```
`id` записи берётся из параметра запроса, но `id` внутри `data` тоже принимается; самим полем
`id` он не является.

---

<a name="entities"></a>
## Методы сущностей

Для сущности `<e>` (имя, множественное число и alias — в таблице ниже):

| метод | назначение | параметры |
|---|---|---|
| `get=<plural>` | поиск списка | `search` (или `q`) — подстрока по полям поиска; точные значения колонок (`ou_id`, `user_id`, `monitoring`, `enabled`, `...`); `limit` (по умолчанию 100, не больше 1000), `offset`; `with_deleted=1` — вместе с удалёнными |
| `get=<plural>&id=<id>` | одна запись по id | `with=addresses,devices` или `with=all` — связанные записи; они есть у `user` (`addresses`, `devices`) и у `address` (`user`) |
| `get=<plural>&<уникальный ключ>=<значение>` | одна запись по уникальному ключу: `ou_name`, `login`, `ip`, `name`, `group_name`, `queue_name`, `device_name`, а для правила — пара `group_id`+`filter_id` | тот же `with=` |
| `send=add_<e>` | создать | поля записи; ответ `{"entity":...,"status":"created","id":...}` |
| `send=update_<e>&id=<id>` | править | только изменённые поля; если ни одно не изменился — `400 {"fields":{"data":"nothing to update"}}` |
| `send=del_<e>&id=<id>` | удалить | `force=1` — сначала освободить ссылки, см. [[#delete]] |

Сущности:

| `<e>` | таблица базы | имена в запросе | обязательно | ищется подстрокой |
|---|---|---|---|---|
| `group` | `ou` | `group`, `groups`, `ou`, `ous`, `ou_group` | `ou_name` | `ou_name`, `description` |
| `user` | `user_list` | `user`, `users`, `subscriber` | `login`, `ou_id` | `login`, `description` |
| `address` | `user_auth` | `address`, `addresses`, `user_auth`, `ip`, `ips` | `user_id`, `ip` | `ip`, `mac`, `dns_name`, `description`, `dhcp_hostname` |
| `filter` | `filter_list` | `filter`, `filters`, `net_filter` | `name` | `name`, `description`, `dst` |
| `filtergroup` | `group_list` | `filtergroup`, `filtergroups`, `groups_filter`, `filters_group`, `filter_group` | `group_name` | `group_name`, `description` |
| `filtergrouprule` | `group_filters` | `filtergrouprule`, `filtergrouprules`, `group_filter`, `filters_group_rule`, `rule` | `group_id`, `filter_id` | — |
| `queue` | `queue_list` | `queue`, `queues`, `shaper`, `shapers` | `queue_name` | `queue_name` |
| `device` | `devices` | `device`, `devices`, `netdevice` | `device_name` | `device_name`, `ip`, `description`, `sn`, `wikiname`, `login` |

Особенности поиска:

* `deleted = 0` добавляется автоматически для сущностей с мягким удалением; `with_deleted=1`
  показывает и удалённые строки;
* абонента можно искать по его адресу и маку: `get=users&ip=10.10.20.150`, `get=users&mac=aa:bb:...`;
* mac приводится к виду `aa:bb:cc:dd:ee:ff`, ip — только валидный IPv4, адреса и сети фильтров —
  `ip` или `ip/mask`;
* у каждой сущности есть уникальный ключ, поэтому запись можно получить и по нему
  (`get=users&login=petya`, `get=devices&device_name=SW-C`); попытка создать дубликат отвечает `400`
  с id занятой записи (`... already exists with id 123`).

Побочные эффекты создания (те же, что в интерфейсе):

* новый абонент получает `enabled`, `queue_id`, `filter_group_id` от своей единицы, если они не
  названы в запросе;
* устройство берёт производителя из своей модели, а `port_count` создаёт порты (`device_ports`);
 уменьшение числа портов уже созданного устройства снимает лишние порты вместе с соединениями.

---

<a name="fields"></a>
## Поля сущностей

Все перечисленные поля можно передавать и при создании, и при правке, если не указано другое.

**`group` — единица (организационная группа) пользователей**

`ou_name`, `description`, `enabled`, `default_users`, `default_hotspot`, `dynamic`,
`life_duration`, `parent_id`, `filter_group_id`, `queue_id`, `nagios_dir`, `nagios_host_use`,
`nagios_ping`.

**`user` — абонент**

`login`, `description`, `ou_id`, `enabled`, `blocked`, `permanent`, `filter_group_id`, `queue_id`,
`day_quota`, `month_quota`.

**`address` — ip-запись абонента**

`user_id`, `ip`, `mac`, `description`, `dns_name`, `dns_ptr_only`, `ou_id`, `enabled`, `dhcp`,
`dynamic`, `blocked`, `save_traf`, `filter_group_id`, `queue_id`, `day_quota`, `month_quota`,
`dhcp_option_set`, `firmware`; только правка: `dhcp_hostname`, `client_id`.

**`filter` — сетевой фильтр (правило)**

`name`, `description`, `proto` (один из `''` — любой, `tcp`, `udp`, `icmp`, `all`), `dst` — адрес
или сеть с маской, `srcport` и `dstport` — один порт либо диапазон `80-90` (не больше 20 символов,
двоеточие понимается и приводится к дефису: `80:90` станет `80-90`), `ipset_id` — ссылка на
`ipset_list`, `filter_type` — `0` или `1`.

**`filtergroup` — группа фильтров**

`group_name`, `description`, `instance_id`.

**`filtergrouprule` — правило группы фильтров**

`group_id`, `filter_id`, `action` (`1` — разрешающее правило, `0` — запрещающее: в скриптах это
превращается в `ACCEPT` и `REJECT`), `rule_order` — порядок правила в группе.

**`queue` — шэйпер**

`queue_name`, `download`, `upload` — скорости в Кбит/с, целые числа.

**`device` — сетевое устройство**

`device_name`, `description`, `ip`, `device_type`, `device_model_id`, `building_id`, `user_id`,
`port_count`, `firmware`, `sn`, `login`, `protocol`, `control_port`, `snmp_version`, `community`,
`rw_community`, `discovery`, `dhcp`, `netflow_save`, `user_acl`, `queue_enabled`, `active`,
а также параметры хоста мониторинга: `monitoring`, `link_check`, `nagios_handler`, `wikiname`
([[#monitoring]]).

Секреты удалённого доступа (`password`, `snmp3_user_ro_password`, `snmp3_user_rw_password`) в ответ
не попадают; их можно только записать.

---

<a name="delete"></a>
## Удаление и `force`

`send=del_<e>&id=<id>` удаляет запись, если она никому не нужна. Занятая запись отвечает `400` и
называет тех, кто её держит:

```json
{"error":"The record is in use, repeat with force=1 to release the references and remove it",
 "entity":"user","id":9,"in_use_by":{"ip records":1}}
```

`force=1` освобождает ссылки и удаляет:

* у шэйпера и группы фильтров снимаются ссылки с абонентов, единиц и правил;
* у удалённого абонента уходят его ip-записи, его устройство и его правила авторизации;
* при удалении группы (`group`) её абоненты переходят в группу по умолчанию — ответ назовёт их
  число и id группы-получателя (`"subscribers":1,"subscribers_moved_to":12`);
* **удаление устройства сначала выключает его хост в системе мониторинга** (см. [[#monitoring]]).

Как именно удаляется запись, зависит от сущности:

| сущность | удаление |
|---|---|
| `user`, `address`, `device` | строка остаётся в базе с `deleted = 1`, её видно только с `with_deleted=1` |
| `group`, `filter`, `filtergroup`, `filtergrouprule`, `queue` | строка уходит из таблицы сразу |

Ответ об удалении:

```json
{"entity":"group","status":"removed","id":7,"subscribers":1,"subscribers_moved_to":12}
```

Не всё удаляется даже с `force`:

* группа по умолчанию (`default_users` или `default_hotspot`) API не удаляет никогда —
  `400 {"error":"A default organizational unit can not be removed"}`;
* у устройства каскадом уходят его порты, соединения, l3-интерфейсы, экземпляры фильтров и
  подсети шлюзов — это каскад, а не освобождение ссылок, поэтому удаление устройства нужно делать
  осознанно;
* у абонента с `force=1` каскадом уходят его ip-записи, его устройство и его правила
  авторизации.

То, на что запись ссылается сама (шэпер, группа фильтров, единица), `force=1` не удаляет, а только
снимает ссылку с удаляемой записи.

---

<a name="monitoring"></a>
## Устройство как хост мониторинга

С версии 3.2.5 хостом Nagios или Zabbix является **устройство**, а не ip-запись абонента. Через API
это выражено так:

* `send=add_device` / `send=update_device` принимают `monitoring` (`0|1` — заводить ли хост),
  `link_check` (наследование состояния от родительского коммутатора), `nagios_handler` (реакция на
  событие, например `restart-port`) и `wikiname` (страница вики устройства);
* у `address` эти поля больше не существуют — попытка правки отвечает `400` с текстом
  `"the field belongs to the device now, edit that record instead"`, а в `get=addresses` этих колонок
  нет;
* имя хоста в Zabbix — `netdev_<id устройства>`, в Nagios — имя устройства; API именем хоста не
  управляет;
* `send=del_device` перед удалением записи выключает хост в мониторинге (правило то же, что у
  `utils/zabbix/sync_zabbix.pl`: хосты не удаляются, а переводятся в выключенное состояние);
* состояние хоста (`monitoring_status`) API не пишет — его приносит `hmonitor.pl`.

Шаблоны Zabbix привязаны к модели устройства, макросы и теги — к конкретному устройству, группы
хостов — к единице абонента; всё это API не трогает. Подробно — страница [[Мониторинг]].

Пример: включить устройство 12 под мониторинг и назначить ему реакцию на событие.

```bash
curl -s -X POST -d 'api_key=СЕКРЕТ' \
     -d 'send=update_device' -d 'id=12' \
     -d 'data={"monitoring":1,"link_check":1,"nagios_handler":"restart-port","wikiname":"SwitchC"}' \
     "http://eye/api.php"
```

---

<a name="special"></a>
## Специальные методы

Эти старые методы и сохраняют свою историческую форму ответа.

### `get=user_auth`

Одна ip-запись целиком. Поиск идёт по приоритету `id` → `ip`+`mac` → `ip` → `mac`:

```bash
wget -qO- "http://eye/api.php?api_key=СЕКРЕТ&get=user_auth&mac=be:26:81:f5:db:35"
```

### `get=user`

Абонент по `id` вместе со своими активными адресами в поле `auth` (не больше 100 записей).

### `send=dhcp`

Событие от DHCP-сервера: выдача (`action=1`, по умолчанию) или освобождение (`action=0`) адреса.
Обязательны `ip` и `mac`, полезен `hostname`. Адрес должен принадлежать сети из базы eye, иначе
`400 {"error":"IP not in allowed network"}`. Метод не правит базу сразу — он ставит задание в
очередь `dhcp_queue`, которую разбирает `stat-sync.pl`:

```json
{"status":"queued","id":1,"ip":"10.10.20.177","mac":"aa:bb:cc:11:22:33","action":"add"}
```

Так метод используется из MikroTik (примеры в `INSTALL.ru.md`, раздел про DHCP):

```
/tool fetch mode=http keep-result=no \
  url="http://<EYE_IP>/api.php?api_key=<КЛЮЧ>&send=dhcp&mac=$leaseActMAC&ip=$leaseActIP&action=$leaseBound&hostname=$lease-hostname"
```

Интеграция возможна с любым DHCP-сервером — достаточно слать события выдачи и освобождения адреса.

### `send=user_ip`

Прямая заявка на добавление (`action=1`) или удаление (`action=0`) ip-записи абонента: те же
обязательные `ip` (нужен адрес из сети eye) и `mac`, плюс `description` и `hostname`. В отличие от
`send=dhcp` запись заводится сразу, ответ — `201 {"status":"queued","id":<id адресной записи>,...}`.

### `get=dhcp_all`, `get=dhcp_subnet`

Списки dhcp-записей (все или в пределах одной подсети `subnet=<CIDR>`) для синхронизации внешних
DHCP-серверов: `id`, `ip`, `ip_int`, `mac`, `description`, `dns_name`, `dhcp_option_set`, `dhcp_acl`,
`ou_id`, `subnet_base`. Поддерживают `limit`/`offset`.

### `get=user_subnet`

Адреса абонентов внутри подсети `subnet=<CIDR>`: `id`, `ip`, `ip_int`, `mac`, `description`,
`dns_name`, `dhcp_hostname`, `ou_id`.

### `get=subnet_stats`

Статистика по офисным подсетям — полезна мониторингу и отчётам. Параметры: `zombi_days` (порог
«зомби» в днях, по умолчанию 30) и `subnet` (одна подсеть). Ответ — массив с полями `subnet`,
`description`, `all_ips`, `used_all`, `free_all`, `percent_all`, `status_all`, `dhcp_pool`,
`used_dhcp`, `free_dhcp`, `percent_dhcp`, `status_dhcp`, `free_static`, `zombi_all`, `zombi_dhcp`,
`zombi_days_threshold`.

---

<a name="tables"></a>
## Универсальное чтение таблиц

* `get=table_record&table=<имя>&id=<id>` — одна запись;
* `get=table_record&table=<имя>&filter={"колонка":"значение"}` — первая подходящая запись;
* `get=table_list&table=<имя>&filter=<json>&limit=&offset=` — список.

`filter` — json-объект из равенств вида `{"колонка":"значение"}`, несколько условий объединяются
через `AND`. Невалидный json или имя поля с недопустимыми символами молча отбрасывается — фильтра не
будет, и вернётся сколько записей, сколько влезет в `limit`: проверяйте ответ, а не код.

Разрешённые таблицы: `building`, `devices`, `device_models`, `device_ports`, `connections`, `ou`,
`queue_list`, `group_list`, `subnets`, `config`, `user_auth`, `user_list`, `vendors`, `filter_list`,
`group_filters`, `filter_instances`, `ipset_list`. Другое имя — `400 {"error":"Invalid table name"}`.

Секреты из ответов вырезаются: у `customers` — `password` и `api_key`, у `devices` — `password` и
пароли SNMPv3. `limit` не бывает больше 1000 (защита от выгрузки всей базы).

---

<a name="security"></a>
## Безопасность

* Ключи и пароли из ответов внешнему миру не показываются: у `customers` вырезаются `password`,
  `api_key` и `api_key_hash`, у `devices` — `password` и пароли SNMPv3. Всё остальное (логины
  доступа к устройствам, SNMP community, адреса и описания абонентов) отдаётся как есть — не
  выставляйте ответы API наружу.
* В базе ключ лежит **хешем** (`customers.api_key_hash`), а не шифрованным значением. Хеш
  зашифрован ключом конфигурации (`ENCRYPTION_KEY`), поэтому снятая база данных не даёт ни ключей,
  ни возможности подставить в запрос сам хеш.
* Сменой `ENCRYPTION_KEY` вы сбрасываете все ключи API сразу — их придётся выпустить заново каждому
  клиенту.
* Практические следствия для сети:
  * закрывайте `/api.php` на веб-сервере по IP (см. `docs/apache/000-default.conf`, `docs/nginx/Eye`)
    или держайте eye в сети, куда снаружи не ходят — ключ всё равно попадает в логи веб-сервера,
    когда его шлют в строке запроса;
  * не светите ключ в таск-дескрипторах и в общих конфигурациях, а для внешних систем заведите
  отдельных клиентов с минимальными правами вместо администратора: права запроса = права владельца
  ключа.

---

<a name="examples"></a>
## Примеры

Поиск абонента по подстроке и чтение одной записи вместе с её адресами и устройствами:

```bash
curl -s "http://eye/api.php?api_key=СЕКРЕТ&get=users&search=петя"
curl -s "http://eye/api.php?api_key=СЕКРЕТ&get=users&id=42&with=addresses,devices"
```

Новый абонент в единице 12 — поля в `data`, иначе `login` собьёт авторизацию:

```bash
curl -s -X POST -d 'api_key=СЕКРЕТ' -d 'send=add_user' \
     -d 'data={"login":"sidor","ou_id":12,"description":"новый абонент"}' \
     "http://eye/api.php"
```

Блокировка абонента и обратная разблокировка:

```bash
curl -s -X POST -d 'api_key=СЕКРЕТ' -d 'send=update_user' -d 'id=42' \
     -d 'data={"blocked":1}' "http://eye/api.php"
curl -s -X POST -d 'api_key=СЕКРЕТ' -d 'send=update_user' -d 'id=42' \
     -d 'data={"blocked":0}' "http://eye/api.php"
```

Устройство под мониторинг, затем удалёние занятой единицы:

```bash
curl -s -X POST -d 'api_key=СЕКРЕТ' -d 'send=update_device' -d 'id=12' \
     -d 'data={"monitoring":1,"link_check":1,"nagios_handler":"restart-port"}' "http://eye/api.php"
curl -s "http://eye/api.php?api_key=СЕКРЕТ&send=del_group&id=7"          # 400 + in_use_by
curl -s "http://eye/api.php?api_key=СЕКРЕТ&send=del_group&id=7&force=1"   # удалено
```

Событие DHCP от MikroTik (`$leaseBound` — 1 при выдаче адреса, 0 при освобождении):

```
/tool fetch mode=http keep-result=no url="http://<EYE_IP>/api.php?api_key=<КЛЮЧ>&send=dhcp&mac=$leaseActMAC&ip=$leaseActIP&action=$leaseBound&hostname=$lease-hostname"
```

Быстрая проверка ответа:

```bash
curl -s "http://eye/api.php?api_key=СЕКРЕТ&get=devices" | jq '.total, .records[].device_name'
```

---

<a name="moved"></a>
## Что изменилось по сравнению с прежним API

| было | стало |
|---|---|
| один ключ, который администратор придумывал сам и хранил в настройках | ключ у каждого клиента интерфейса (`customers`), показывается один раз при создании, утраченный перевыпускается в форме клиента |
| править можно было почти только абонента (`send=update_user`) | полный набор методов для единиц, абонентов, адресов, сетевых фильтров, групп фильтров, их правил, шэперов и устройств |
| поле `fio` в описании абонента | поля совпадают с колонками базы: у абонента это `description` |
| `monitoring`, `link_check`, `nagios_handler`, `wikiname` у ip-записи | эти параметры принадлежат устройству, у адреса запрос с ними отвечает `400` ([[#monitoring]]) |
| занятая запись удалялась молча, иногда не удалялась вовсе | `400` со списком того, кто её держит, и `force=1`, который сначала освободляет ссылки ([[#delete]]) |
| `get=user_auth` по `id`, `ip` или `mac` | работает как раньше; добавлен `get=addresses&ip=...` с формой ответа сущности |
| `send=dhcp` был единственным DHCP-методом | `send=dhcp` оставляет событие в очереди `dhcp_queue` (разбирает `stat-sync.pl`), `send=user_ip` заводит или снимает запись сразу |
| пароли устройств могли попасть в ответ | пароли и ключи вырезаются из ответов ([[#security]]) |

Методы `get=user_auth`, `get=user`, `get=table_record`, `get=table_list`, `get=dhcp_all`,
`get=dhcp_subnet`, `get=user_subnet`, `get=subnet_stats`, `send=dhcp` сохранены со старой формой
ответа, чтобы действующие интеграции не сломались; новые скрипты разумно писать поверх методов
сущностей — у них предсказуемый ответ и валидация полей.

Смежные страницы: [[Мониторинг]] (хосты устройств, шаблоны модели, макросы и теги, группы хостов,
Nagios и wiki), а также раздел «HTTP API» в `INSTALL.md` и `INSTALL.ru.md`.


