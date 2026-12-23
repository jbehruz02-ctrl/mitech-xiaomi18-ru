**Обновление 23.12.2026 (вечер) — комплект версии 3 принимает и Recovery-пакеты (OTA-зипы):** архивы вида `модель_global-ota_full-*.zip` / `модель_ru_global-ota_full-*.zip` шьются тем же комплектом. Комплект проверяет пакет (payload, предназначение именно этой модели — по метаданным), копирует его в память телефона, установка идёт через штатное «Обновление» («Выбрать файл обновления»), **данные телефона при этом НЕ стираются**. После установки сборок Россия/Глобал комплект сам возвращает китайский модем, проверяет сеть и выключает автообновление. Телефон должен быть включён с «Отладкой по USB». Исправленный актив — та же ссылка, sha256 ниже.

| Телефон | Комплект MI-TECH (рекомендуемый) | sha256 |
|---|---|---|
| Xiaomi 17 (вся серия) и 18 Pro / 18 Pro Max, любая прошивка — fastboot tgz и recovery zip | [MI-TECH_Xiaomi18ProMax_AnyFirmware_v3.zip](https://github.com/jbehruz02-ctrl/mitech-xiaomi18-ru/releases/download/ru-cnmodem-4.0.2.0/MI-TECH_Xiaomi18ProMax_AnyFirmware_v3.zip) (324 МБ) | 3cce9713bd566ffc8eeb45b07e8aae9ebef0a94a5dd841d539376892df716f7d |

---

**Обновление 23.12.2026 — комплект версии 3 теперь на всю серию 17/18:** тот же `MI-TECH_Xiaomi18ProMax_AnyFirmware_v3.zip` прошивает и телефоны 17-й серии: Xiaomi 17 (`pudding*.tgz`), 17 Pro (`pandora*.tgz`), 17 Pro Max (`popsicle*.tgz`), 17 Ultra (`shennong*.tgz`). Список моделей лежит в файле `models.txt` внутри комплекта — новая модель добавляется одной строкой блокнотом, когда выйдут новые телефоны или прошивки, без обновления комплекта. Для моделей, у которых китайский модем не вложен в комплект (сейчас — весь 17-й ряд), при прошивке Россия/Глобал рядом нужен китайский пакет этой модели (`модель_images_*CNXM*.tgz`): комплект сам возьмёт из него модем и контрольные суммы и запомнит. У 18 Pro / 18 Pro Max модем, как и раньше, внутри комплекта.

| Телефон | Комплект MI-TECH (рекомендуемый) | sha256 |
|---|---|---|
| Xiaomi 17 (вся серия) и 18 Pro / 18 Pro Max, любая прошивка | [MI-TECH_Xiaomi18ProMax_AnyFirmware_v3.zip](https://github.com/jbehruz02-ctrl/mitech-xiaomi18-ru/releases/download/ru-cnmodem-4.0.2.0/MI-TECH_Xiaomi18ProMax_AnyFirmware_v3.zip) (324 МБ) | cc6741548ebd2c94617f2bb09c07f5fc3ce2cae9538c68bc9f43a3966c2476e6 |

---

**Обновление 22.12.2026 — комплект версии 3 теперь универсальный:** `MI-TECH_Xiaomi18ProMax_AnyFirmware_v3.zip` принимает и прошивает официальные прошивки **обеих моделей** — Xiaomi 18 Pro Max (`madrid*.tgz`) и Xiaomi 18 Pro (`hongkong*.tgz`): Россия, Глобал, Китай (Mi). Модель определяется по имени архива и сверяется с телефоном; у каждой модели — свой китайский модем и свои контрольные суммы. Сборки Россия и Глобал прошиваются вместе с китайским модемом, китайские — как есть. Сценарий в комплекте теперь называется `MI-TECH_Xiaomi18.bat`. Прошивка 18 Pro подготовленным пакетом побайтово сверена с комплектом версии 2 для 18 Pro. Предыдущие комплекты версии 2 остаются для совместимости.

| Телефон | Комплект MI-TECH (рекомендуемый) | sha256 |
|---|---|---|
| Xiaomi 18 Pro и 18 Pro Max, любая прошивка | [MI-TECH_Xiaomi18ProMax_AnyFirmware_v3.zip](https://github.com/jbehruz02-ctrl/mitech-xiaomi18-ru/releases/download/ru-cnmodem-4.0.2.0/MI-TECH_Xiaomi18ProMax_AnyFirmware_v3.zip) (324 МБ) | e7e29a9338eb3dad936e76945862ba5d93a34026429f8503ce144e3ebe7cf75d |

---

**Обновление 20.12.2026 — для Xiaomi 18 Pro Max выпущена версия 3 комплекта:** `MI-TECH_Xiaomi18ProMax_AnyFirmware_v3.zip` — принимает и прошивает **любую официальную прошивку** для 18 Pro Max (архив `madrid*.tgz`): Россия, Глобал, Китай (Mi). Сборки Россия и Глобал прошиваются вместе с китайским модемом, китайские — как есть. Рекомендуемая сборка России по-прежнему сверяется по размеру и md5. Комплект версии 2 (только Россия 4.0.2.0) остаётся в релизе для совместимости.

| Телефон | Комплект MI-TECH (рекомендуемый) | sha256 |
|---|---|---|
| Xiaomi 18 Pro Max, любая прошивка | [MI-TECH_Xiaomi18ProMax_AnyFirmware_v3.zip](https://github.com/jbehruz02-ctrl/mitech-xiaomi18-ru/releases/download/ru-cnmodem-4.0.2.0/MI-TECH_Xiaomi18ProMax_AnyFirmware_v3.zip) (162 МБ) | f04fd8b17a2d11c173acb394805eb526feb0985a66e2d54bcc37c5eb73e3c02e |

---

Комплекты версии 2 для Xiaomi 18 Pro и 18 Pro Max (китайская версия): прошивка региона Россия OS4.0.2.0 + китайский модем.

**Что нужно сделать:** скачать комплект, скачать официальную прошивку по ссылке ниже, положить архив рядом с комплектом и запустить сценарий. Подробности — в README и в README_RU.txt внутри комплекта. Загрузчик телефона должен быть разблокирован. Все данные телефона стираются.

Сценарий ведёт журнал `session_log.txt`, сохраняет сведения о телефоне `device_info.txt` и журнал прошивки `flash_log.txt` — их отправляют в MI-TECH, если что-то пошло не так или по запросу (для Xiaomi 18 Pro Max — до запуска прошивки).

| Телефон | Комплект MI-TECH | Официальная прошивка (Xiaomi) | md5 архива |
|---|---|---|---|
| Xiaomi 18 Pro | MI-TECH_Xiaomi18Pro_RU_CNmodem_4.0.2.0_v2.zip (167 МБ) | https://cdnorg.d.miui.com/OS4.0.2.0.XFRRUXM/hongkong_ru_global_images_OS4.0.2.0.XFRRUXM_20261122.0000.00_17.0_ru_37479a4e38.tgz | 37479a4e38026e163af890458f183e2d |
| Xiaomi 18 Pro Max | MI-TECH_Xiaomi18ProMax_RU_CNmodem_4.0.2.0_v2.zip (162 МБ) | https://cdnorg.d.miui.com/OS4.0.2.0.XEORUXM/madrid_ru_global_images_OS4.0.2.0.XEORUXM_20261122.0000.00_17.0_ru_e869869650.tgz | e8698696505e19f3054b7f0173b882a4 |

Дополнительно — возврат китайского модема после обновления по воздуху: `Xiaomi18Pro_CN_Modem_Fix_4.0.29.zip` (Xiaomi 18 Pro), `Xiaomi18ProMax_CN_Modem_Fix_4.0.29.zip` (Xiaomi 18 Pro Max).

Контрольные суммы (sha256):

- MI-TECH_Xiaomi18Pro_RU_CNmodem_4.0.2.0_v2.zip — 255782f6e5c72789d6eaa41b6d6fe804669579561211217771f343fe55dcbbda
- MI-TECH_Xiaomi18ProMax_RU_CNmodem_4.0.2.0_v2.zip — 682a3a01713c25d212d98203698eb20b1709fe8b1872d0d279b70430f946d994
- Xiaomi18Pro_CN_Modem_Fix_4.0.29.zip — 7f3106bbb050c90309369cf495addd7ff3ec91638ecbc1939140f2e363e00858
- Xiaomi18ProMax_CN_Modem_Fix_4.0.29.zip — 4f3272d3e563db8100fbcb227c4123d7113e0417ac0bb2f805521bd0b8a27ec7
