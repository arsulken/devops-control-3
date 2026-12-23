# Контрольная работа № 3 по DevOps

Васильев А. В. · ЭФБО-13-24

[Скачать отчёт Word](./DevOps-KR3-Vasiliev.docx) · [Открыть конвейер GitHub Actions](.github/workflows/ci.yml) · [Роли Ansible](ansible/roles)

Приложение Flask возвращает сведения о версии по адресу `/` и состояние службы по адресу `/health`. В основной ветке находится версия 1.0.0 после отката.

## Материалы отчёта

Код перенесён из [исходного проекта](https://github.com/alekov04032006-hub/devops-pr10/tree/1f05ef97f5e1a2f8f5d2548613e402cbb2fceb8c). Скриншоты и SHA в отчёте относятся к его запускам.

| Этап | Версия | Источник |
| --- | --- | --- |
| Настройка деплоя | 1.0.0 | [c424a06](https://github.com/alekov04032006-hub/devops-pr10/commit/c424a06c7fe8cfe6f495221935c86da567ad190c) |
| Обновление | 1.1.0-kovalishin | [PR № 4](https://github.com/alekov04032006-hub/devops-pr10/pull/4) |
| Откат | 1.0.0 | [PR № 5](https://github.com/alekov04032006-hub/devops-pr10/pull/5) |

## Локальная проверка

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r app/requirements.txt -r requirements-dev.txt
python -m pytest -q
python -m flask --app app.app run
```

В другом терминале выполните `curl http://127.0.0.1:5000/health` и `curl http://127.0.0.1:5000/`.

## Развёртывание

После проверок GitHub Actions собирает образ и при push в main публикует его в GHCR с тегом SHA. Для деплоя нужен собственный runner с меткой `devops-vm`, Ansible с коллекциями из `ansible/requirements.yml` и SSH-доступ к виртуальной машине. Адрес машины задаётся в `ansible/inventory/prod.ini` и переменной `VM_HOST` в workflow. У машины должен быть доступ к образу GHCR.
