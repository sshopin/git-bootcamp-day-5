# LAB — день 5

> Скопируйте этот файл в `LAB.md` в корне вашего репозитория `git-bootcamp-day-5` и заполните по ходу работы.

## Базовая задача — `01-history-detective`

### Часть 1 — pickaxe и blame

**Коммит с паролем БД (`wp_s3cr3t`):**

- Хеш: `ddaed7aff3e433beaa648b8544a0d9f7a15e287e`
- Что изменилось (1–2 предложения): в файле `vars/main.yml` добавлена переменная `db_password` со значением пароля. Изменения внесены `Git Bootcamp Starter <bootcamp@example.com>`.

```bash
# git log -S 'wp_s3cr3t' --oneline
commit ddaed7aff3e433beaa648b8544a0d9f7a15e287e
Author: Git Bootcamp Starter <bootcamp@example.com>
Date:   Thu May 28 08:49:38 2026 +0200

    feat(wordpress): add WordPress download and configuration

diff --git a/vars/main.yml b/vars/main.yml
index 9d8fcb3..96e92b8 100644
--- a/vars/main.yml
+++ b/vars/main.yml
@@ -6,3 +6,5 @@ wp_db_user: wp_user
 php_version: "8.2"
 nginx_client_max_body_size: "10m"
 nginx_keepalive_timeout: 30
+db_password: "wp_s3cr3t"
+wordpress_download_url: "https://wordpress.org/latest.tar.gz"

# git show ddaed7aff3e433beaa648b8544a0d9f7a15e287e
commit ddaed7aff3e433beaa648b8544a0d9f7a15e287e
Author: Git Bootcamp Starter <bootcamp@example.com>
Date:   Thu May 28 08:49:38 2026 +0200

    feat(wordpress): add WordPress download and configuration

diff --git a/site.yml b/site.yml
index 00b0508..dc269d6 100644
--- a/site.yml
+++ b/site.yml
@@ -40,3 +40,14 @@
       src: php-fpm.conf.j2
       dest: "/etc/php/{{ php_version }}/fpm/pool.d/wordpress.conf"
       notify: Restart php-fpm
+
+  - name: Download WordPress
+    ansible.builtin.get_url:
+      url: "{{ wordpress_download_url }}"
+      dest: /tmp/wordpress.tar.gz
+
+  - name: Deploy wp-config.php
+    ansible.builtin.template:
+      src: wp-config.php.j2
+      dest: /var/www/wordpress/wp-config.php
+      mode: "0640"
diff --git a/templates/wp-config.php.j2 b/templates/wp-config.php.j2
index e69de29..2f955a2 100644
--- a/templates/wp-config.php.j2
+++ b/templates/wp-config.php.j2
@@ -0,0 +1,5 @@
+<?php
+define('DB_NAME', '{{ wp_db_name }}');
+define('DB_USER', '{{ wp_db_user }}');
+define('DB_PASSWORD', '{{ db_password }}');
+define('DB_HOST', 'localhost');
diff --git a/vars/main.yml b/vars/main.yml
index 9d8fcb3..96e92b8 100644
--- a/vars/main.yml
+++ b/vars/main.yml
@@ -6,3 +6,5 @@ wp_db_user: wp_user
 php_version: "8.2"
 nginx_client_max_body_size: "10m"
 nginx_keepalive_timeout: 30
+db_password: "wp_s3cr3t"
+wordpress_download_url: "https://wordpress.org/latest.tar.gz"
```

**Строка `client_max_body_size` (blame):**

- Автор из `git blame`: `Git Bootcamp Starter `
- Хеш коммита: `c93c5315e5803ca6f36f6871b2efd6a1f7fffb55`
- Кратко, что сделал этот коммит: `явно прописано значение переменной`

```bash
# git blame -L '/client_max_body_size/,+3' templates/nginx.conf.j2

c93c5315 (Git Bootcamp Starter 2026-05-28 08:49:38 +0200 5)     client_max_body_size 64m;
c93c5315 (Git Bootcamp Starter 2026-05-28 08:49:38 +0200 6)     keepalive_timeout 65;
3324c769 (Git Bootcamp Starter 2026-05-28 08:49:38 +0200 7) 
```

### Часть 2 — reset --hard и reflog

- Хеш HEAD **до** `reset --hard HEAD~2`: `16014f1`
- Хеш из `reflog`, на который откатывались при восстановлении: `16014f1`
- Полная команда восстановления: `git reset --hard 16014f1`

```bash
# git reflog | head -10
16014f1 HEAD@{0}: reset: moving to 16014f1
8bf4ed7 HEAD@{1}: reset: moving to HEAD~2
16014f1 HEAD@{2}: commit: сhore(security): Исправлен явный пароль db_password.
83d2282 HEAD@{3}: revert: Revert "fix(nginx): update nginx template defaults and keepalive_timeout"
8bf4ed7 HEAD@{4}: clone: from /home/sshopin/Учеба/slurm-git-bootcamp/ДЗ5/../git-bootcamp/hometasks/day5/starter/wordpress-deploy.bundle
```

### Часть 3 — revert

- Хеш отменённого коммита (`fix(nginx): update nginx template defaults and keepalive_timeout`): `c93c5315e5803ca6f36f6871b2efd6a1f7fffb55`
- Заголовок revert-коммита (как в `git log --oneline -1` после revert): `83d2282 Revert "fix(nginx): update nginx template defaults and keepalive_timeout"`
- Хеш security-коммита после ротации пароля: `16014f1`
- Первая строка body этого security-коммита: `Пароль ротирован. Значение больше не актуально.`
- Как теперь выглядит строка в `16014f1` вместо открытого пароля: `#db_password: ""`

**Revert vs reset --hard (2–3 предложения, своими словами):**

`revert` всегда безопасен, т.к. создается отдельный отменяющий коммит.
`reset --hard` необходим, если нужно сбросить все изменения на локальной ветке. История после push будет переписана, поэтому нельзя применять на публичной ветке.

---

## ⭐1 — удалённая ветка

`35bdba1 HEAD@{1}: commit: feat(vars): move db_password to vault variable`. Использована строка с последним коммитом в удаленную ветку.

```bash
# git reflog | grep security-hardening
35bdba1 HEAD@{0}: checkout: moving from main to feat/security-hardening
16014f1 HEAD@{1}: checkout: moving from feat/security-hardening to main
16014f1 HEAD@{3}: checkout: moving from main to feat/security-hardening
```

---

## ⭐2 — pickaxe с regexp (`-G`)

**Команда с `-G`, находящая тот же коммит, что и `-S 'wp_s3cr3t'`:**

```bash
# git log -G 'password.*\"[0-9A-Za-z_]+\"' --oneline
```

```text
16014f1 (main) сhore(security): Исправлен явный пароль db_password.
ddaed7a feat(wordpress): add WordPress download and configuration
```

**Команда с `-G`, находящая коммит `feat(php-fpm)` через regex на обе директивы:**

```bash
# git log -G 'pm.max_children|request_terminate_timeout' --oneline
```

```text
8bf4ed7 feat(php-fpm): tune pm.max_children and request timeout
```

**Разница `-S` и `-G` на примере из вашей истории (2–3 предложения):**

- -S считает изменение числа вхождений, -G считает наличие вхождений в diff. 
- -S токже поддерживает regex (--pickaxe-regex)
- -S полезен для поиска появления и исчезновения точных литералов, как пример с точным значением пароля в данном примере
