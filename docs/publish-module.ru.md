# Публикация модуля MikoPBX из своего репозитория GitHub

Гайд для разработчиков бесплатных модулей. Репозиторий модуля остаётся под вашей учётной записью GitHub, код публикации
лежит у MIKO (`mikopbx/.github-workflows`), а от вас нужен только ключ издателя. Пуш в `master` собирает модуль и
загружает его в маркетплейс MikoPBX черновиком; вы публикуете черновик в кабинете — и версия появляется у клиентов.

## Как это устроено

```
ваш репозиторий (GitHub)
  └─ .github/workflows/publish.yml          ← 15 строк, ссылка на общий workflow + ваш ключ
        └─ mikopbx/.github-workflows/.github/workflows/extension-publish-public.yml@master
              ├─ проверка module.json, версия, переводы, сборка ZIP, changelog
              └─ master → загрузка ZIP в Publisher API MikoPBX (lic.mikopbx.com) черновиком
```

| Ветка | Что происходит |
|---|---|
| `develop` | сборка модуля; если включено `create_github_release` — тестовая сборка в релизах GitHub (prerelease). В маркетплейс ничего не уходит |
| `master` | сборка и загрузка в маркетплейс черновиком; публикуете его вы в кабинете MIKO |

## 1. Получите ключ издателя

Ключ (`MIKOLAB_PUBLISHER_TOKEN`) выдаёт MIKO — запросите его вместе с регистрацией издателя. Создать его самому
нельзя. Ключ один на издателя и подходит для всех ваших модулей. Это длинная строка; храните её только в секретах
GitHub — не в коде, не в issue, не в чате.

## 2. Добавьте ключ в репозиторий

GitHub → ваш репозиторий → **Settings → Secrets and variables → Actions → New repository secret**:

- **Name:** `MIKOLAB_PUBLISHER_TOKEN`
- **Secret:** сам ключ (только строка, без слова `Bearer`)

## 3. Проверьте `module.json`

Обязательные поля:

```json
{
  "moduleUniqueID": "ModuleMyModule",
  "developer": "My Company",
  "support_email": "support@example.com",
  "version": "1.0",
  "min_pbx_version": "2025.1.1",
  "release_settings": {
    "publish_release": true,
    "changelog_enabled": true,
    "create_github_release": true
  }
}
```

- **`moduleUniqueID` должен совпадать с именем репозитория** (`ModuleMyModule` ↔ `github.com/you/ModuleMyModule`) — это
  идентификатор модуля в маркетплейсе. Workflow проверит и остановится, если не совпадает.
- `version` — стартовая версия, формат `X.Y`. Дальше номер считает workflow (см. «Версии»).
- `min_pbx_version` — минимальная версия MikoPBX, на которую ставится модуль.
- `release_settings.publish_release: true` — без этого `master` модуль не загрузит.
- В корне репозитория должен быть `Setup/PbxExtensionSetup.php` (стандартная структура модуля) — в ZIP он попадёт в
  корень, сервер это проверяет.

## 4. Добавьте workflow

Файл `.github/workflows/publish.yml`:

```yaml
name: Publish

on:
  push:
    branches: [master, develop]
  workflow_dispatch:

permissions:
  contents: write

jobs:
  publish:
    uses: mikopbx/.github-workflows/.github/workflows/extension-publish-public.yml@master
    secrets:
      MIKOLAB_PUBLISHER_TOKEN: ${{ secrets.MIKOLAB_PUBLISHER_TOKEN }}
```

Больше ничего не нужно. Необязательные параметры (блок `with:`):

| Параметр | По умолчанию | Зачем |
|---|---|---|
| `release_now` | `"false"` | `"true"` — сразу в стабильный канал, без черновика |
| `initial_version` | версия из `module.json` | стартовая версия, если в репозитории ещё нет релизов |
| `custom_build_steps` | — | свои команды сборки перед упаковкой (например, сборка JS) |

## 5. Выпустите версию

1. Работайте в `develop`, убедитесь, что сборка зелёная (вкладка **Actions**).
2. Влейте `develop` в `master` и запушьте. В логе шага «Publish module (MikoPBX Publisher API)» должно быть
   `Upload: HTTP 200` и `"result":"ok"`.
3. Откройте кабинет издателя MIKO и **опубликуйте черновик** этой версии.
4. Версия появится в «Маркетплейсе модулей». Станции проверяют обновления примерно раз в час и показывают
   уведомление; ставит обновление администратор АТС кнопкой «Обновить».

## Версии

Номер версии считает workflow: берётся последний релиз GitHub репозитория (`vX.Y`) и увеличивается на 0.1. Если
релизов ещё нет — от версии в `module.json` (`1.1` → первая публикация `1.2`). Номер записывается в `module.json`
внутри ZIP; вручную его поднимать не нужно. Уже загруженную версию заменить нельзя — следующая сборка получит новый номер.

## Что делать, если не получилось

| Сообщение в логе | Причина и что делать |
|---|---|
| `secret MIKOLAB_PUBLISHER_TOKEN is not passed by the caller` | нет секрета в репозитории или в `publish.yml` не передан блок `secrets:` |
| `moduleUniqueID (...) must equal the repository name` | переименуйте репозиторий или поправьте `moduleUniqueID` |
| `Setup/PbxExtensionSetup.php is not at the ZIP root` | файлы модуля лежат не в корне репозитория |
| `Required field '...' is missing` / `min_pbx_version not specified` | заполните поле в `module.json` |
| `Upload: HTTP 401` / `403` | ключ неверный, отозван или не выдан для этого модуля — обратитесь в MIKO |
| `version ... already exists with a different file` | эта версия уже загружена другим файлом; следующий пуш в `master` соберёт новую |
| `Upload: HTTP 409 version_exists`, затем «already uploaded with the same sha256» | повторный запуск той же сборки — не ошибка |

## Безопасность

- Ключ попадает только в шаг загрузки и не печатается в лог (передаётся через временный файл, а не в командной строке).
- Workflow не видит никаких секретов MIKO и не имеет доступа к хранилищам MIKO: файл уходит только в Publisher API.
- Pull request'ы из форков секреты не получают; публикация запускается только пушем в `master`.

Пример рабочего модуля: [excla1mmm/ModuleMessengerHub](https://github.com/excla1mmm/ModuleMessengerHub)
(`.github/workflows/publish.yml`).
