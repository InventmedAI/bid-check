<!-- InventMed code_docs 7fc9e1455e8f01575e70cb6cbaf9741ab523cf60e86b9f64d996d0469c005ca3 -->
# bid-check · связи по исходному коду

Статический разбор. Указаны места вызовов, включая условные ветки. Доступность API, выдача прав и выполнение сценариев требуют отдельных доказательств.

## Связи модулей

```mermaid
flowchart LR
    U["config.urls"]
    M0["app.views"]
    U -->|"path × 6"| M0
    M0 -->|"eis.notice · selection.search"| SDK["SDK inventmed"]
    M0 -->|"render"| M0_render["HTML"]
    M0 -->|"csv.writer"| M0_csv["CSV"]
    M0 -->|"rows_from_search"| M0_rows_from_search["app.domain"]
    M0 -->|"request.session"| Session["Сессия Django"]
    M1["config.oidc"]
    U -->|"path × 3"| M1
    M1 -->|"request.session"| Session["Сессия Django"]
```

## Маршруты Django

Пути указаны до добавления внешнего префикса. «–» означает, что ограничение метода по известным декораторам не установлено статическим разбором.

| Путь | Метод | Обработчик | Маршрут | Функция |
|---|---|---|---|---|
| `/` | GET | `app.views.home` | [config/urls.py:7](../config/urls.py#L7) | [app/views.py:33](../app/views.py#L33) |
| `/run` | POST | `app.views.run` | [config/urls.py:8](../config/urls.py#L8) | [app/views.py:38](../app/views.py#L38) |
| `/export` | GET | `app.views.export` | [config/urls.py:9](../config/urls.py#L9) | [app/views.py:94](../app/views.py#L94) |
| `/status` | – | `app.views.status_page` | [config/urls.py:10](../config/urls.py#L10) | [app/views.py:23](../app/views.py#L23) |
| `/health` | – | `app.views.health` | [config/urls.py:11](../config/urls.py#L11) | [app/views.py:15](../app/views.py#L15) |
| `/ready` | – | `app.views.ready` | [config/urls.py:12](../config/urls.py#L12) | [app/views.py:19](../app/views.py#L19) |
| `/auth/login` | – | `config.oidc.login_view` | [config/urls.py:13](../config/urls.py#L13) | [config/oidc.py:45](../config/oidc.py#L45) |
| `/auth/callback` | – | `config.oidc.callback_view` | [config/urls.py:14](../config/urls.py#L14) | [config/oidc.py:63](../config/oidc.py#L63) |
| `/auth/logout` | – | `config.oidc.logout_view` | [config/urls.py:15](../config/urls.py#L15) | [config/oidc.py:98](../config/oidc.py#L98) |

## Обращения к платформе

Адрес взят из SDK и сопоставлен с локальной копией OpenAPI. Права указаны по соглашению шаблона и сверены с заявкой в `service.yaml`.

| Метод SDK | Операция | Заявлено | Вызов | Реализация |
|---|---|---|---|---|
| `eis.notice` | `GET /v1/eis/notices/{reestr_number}` | `eis.read` | [app/views.py:54](../app/views.py#L54) | [packages/inventmed/client.py:63](../packages/inventmed/client.py#L63) |
| `selection.search` | `POST /v1/selection/search` | `selection.read` | [app/views.py:69](../app/views.py#L69) | [packages/inventmed/client.py:26](../packages/inventmed/client.py#L26) |

## Сверка

Область анализа и ограничения описаны в [инструкции](../.inventmed-ai/code-docs.md). Пояснения и проектные решения храните в [архитектуре](architecture.md).

Входные файлы · 19 · SHA-256 `27da3ea6890d14a559b690d214f7784fa44bd3a1b996db9dc866c45197613d70`
