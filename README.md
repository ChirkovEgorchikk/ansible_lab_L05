# Лабораторная работа L05: Ansible - Advanced

## Цель работы
Изучить продвинутые возможности Ansible: работу с переменными, циклами (`loop`), условиями (`when`), шаблонами Jinja2, отладкой (`debug`), обработкой ошибок и системой управления секретами Ansible Vault.

## Структура проекта
- `playbook.yml` — главный сценарий (использует `vars_files`).
- `vault/secrets.yml` — зашифрованный файл с паролем (Ansible Vault).
- `roles/webserver/templates/index.html.j2` — шаблон Jinja2.
- `roles/webserver/tasks/main.yml` — задачи с использованием `loop`, `debug`, `ignore_errors`.

## Ход выполнения

### 1. Создание зашифрованного файла (Vault)
С помощью команды `ansible-vault create` был создан файл с секретом.
<img width="596" height="247" alt="Снимок экрана 2026-11-20 010543" src="https://github.com/user-attachments/assets/3efa4635-6ee9-40d9-8277-e571b2085f52" />


### 2. Запуск плейбука
При запуске использовался флаг `--ask-vault-pass`. Ansible выполнил установку пакетов в цикле, вывел отладочную информацию (включая пароль), сгенерировал HTML-страницу из шаблона Jinja2 и проигнорировал заведомо ложную ошибку (`/bin/false`).
<img width="934" height="849" alt="Снимок экрана 2026-11-20 010444" src="https://github.com/user-attachments/assets/ae5d2507-56d4-4402-b04b-84abe2868d41" />

### 3. Проверка доступности хостов
```bash
ansible scanners -i inventory_nmap.ini -m ping
```
<img width="1267" height="148" alt="Снимок экрана 2026-12-09 003357" src="https://github.com/user-attachments/assets/38130be8-2d17-4bce-8741-30b1d507b55b" />

### 4.Сканирование по файлу
```bash
ansible-playbook -i inventory_nmap.ini playbook_nmap.yml -K
```
<img width="1310" height="1055" alt="Снимок экрана 2026-12-09 000511" src="https://github.com/user-attachments/assets/354592fb-481f-4746-8d60-a09afa8483de" />
Ansible устанавливает Nmap на управляемых хостах, копирует файл с целями и запускает проверку TCP-порта 80. Результаты сохраняются с помощью register и выводятся с помощью debug.

### 5. Сканирование в цикле
```bash
ansible-playbook -i inventory_nmap.ini playbook_nmap_loop.yml -K
```
Список целей считывается с помощью lookup. Сканирование выполняется отдельно для каждой цели посредством loop.
<img width="1261" height="869" alt="Снимок экрана 2026-12-09 001122" src="https://github.com/user-attachments/assets/b9a8477e-6348-4be7-965c-b7b8a4ab80b7" />

### 6. Результат работы шаблона
Веб-сервер отдает страницу, в которую подставлены переменные (имя хоста и секретный пароль).
<img width="805" height="336" alt="Снимок экрана 2026-11-20 010404" src="https://github.com/user-attachments/assets/375b6d49-7208-40d9-99bf-2929b1eac109" />

