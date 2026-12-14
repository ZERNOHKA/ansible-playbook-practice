# Практическая работа «Написание playbook»

Для запуска нужен сервер Ubuntu с `systemd`, доступом по SSH и пользователем с правами `sudo`. В `inventory.ini` указан адрес временного стенда. Перед запуском укажите адрес, SSH-порт и пользователя своего сервера.

```sh
ansible-playbook -i inventory.ini playbook.yml
ansible-playbook -i inventory.ini playbook.yml
ansible-playbook -i inventory.ini install-git.yml
ansible-playbook -i inventory.ini remove-git.yml
ansible-playbook -i inventory.ini remove-git.yml
```

Если `sudo` требует пароль, добавьте `-K` к командам `ansible-playbook`.

## Результат проверки

Проверка выполнена по SSH от пользователя `deploystage` на временной Ubuntu 24.04 LTS в WSL. Для `become` на стенде использовался `sudo` без пароля.

| Проверка | Результат |
| --- | --- |
| Первый запуск `playbook.yml` | `changed=1`, Nginx установлен |
| `nginx -v` | `nginx/1.24.0 (Ubuntu)` |
| `systemctl is-active nginx` и `systemctl is-enabled nginx` | `active` и `enabled` |
| Повторный запуск `playbook.yml` | Обе задачи `ok`, итог `changed=0` |
| `install-git.yml` и `git --version` | `changed=1`, `git version 2.43.0` |
| `remove-git.yml` и `git --version` | `changed=1`, команда Git не найдена, код `127` |
| Повторный запуск `remove-git.yml` | `changed=0`, Nginx остался `active` |
