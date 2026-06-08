# Мережева діагностика та SSH - Модуль 5

**Студент:** Savchenko Maksym  
**Дата:** 08.06.2026  
**ОС:** Windows 10 з WSL 2

---

## Завдання 1: Мережева діагностика (2 бали)

### 1.1. Вивести IP-адреси та інтерфейси

**Команда:**

```bash
ip a
```

**Результат:**

```
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet 10.255.255.254/32 brd 10.255.255.254 scope global lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host
       valid_lft forever preferred_lft forever
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP group default qlen 1000
    link/ether 00:15:5d:0f:ab:7e brd ff:ff:ff:ff:ff:ff
    inet 172.17.168.17/20 brd 172.17.175.255 scope global eth0
       valid_lft forever preferred_lft forever
    inet6 fe80::215:5dff:fe0f:ab7e/64 scope link
       valid_lft forever preferred_lft forever
```

**Коментар:**
Мережевий інтерфейс eth0 має локальну IP-адресу **172.17.168.17/20** (мережа WSL). Loopback інтерфейс lo налаштований зі стандартною адресою 127.0.0.1. Система має як IPv4 так і IPv6 адресацію.

---

### 1.2. Перевірити доступність публічного вузла

**Команда:**

```bash
ping -c 3 8.8.8.8
```

**Результат:**

```
PING 8.8.8.8 (8.8.8.8) 56(84) bytes of data.
64 bytes from 8.8.8.8: icmp_seq=1 ttl=116 time=21.7 ms
64 bytes from 8.8.8.8: icmp_seq=2 ttl=116 time=21.0 ms
64 bytes from 8.8.8.8: icmp_seq=3 ttl=116 time=21.4 ms

--- 8.8.8.8 ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2001ms
rtt min/avg/max/mdev = 21.036/21.385/21.740/0.287 ms
```

**Коментар:**
Інтернет-доступ працює чудово! Всі 3 пакети успішно передані та одержані від Google DNS (8.8.8.8) з нульовою втратою. Середня затримка складає ~21 мс, що вказує на стабільне і швидке з'єднання.

---

### 1.3. Перевірити відкриті listening-порти

**Команда:**

```bash
ss -tulpn
```

**Результат:**

```
Netid  State   Recv-Q  Send-Q    Local Address:Port   Peer Address:Port Process
udp    UNCONN  0       0            127.0.0.54:53          0.0.0.0:*
udp    UNCONN  0       0         127.0.0.53%lo:53          0.0.0.0:*
udp    UNCONN  0       0        10.255.255.254:53          0.0.0.0:*
udp    UNCONN  0       0             127.0.0.1:323         0.0.0.0:*
udp    UNCONN  0       0                 [::1]:323            [::]:*
tcp    LISTEN  0       4096      127.0.0.53%lo:53          0.0.0.0:*
tcp    LISTEN  0       4096         127.0.0.54:53          0.0.0.0:*
tcp    LISTEN  0       1000     10.255.255.254:53          0.0.0.0:*
```

**Коментар:**
На системі активні DNS-сервіси (systemd-resolved), які слухають на портах **53** (UDP та TCP) для резолюції доменних імен. Це критичний сервіс для трансляції доменних имен в IP-адреси. На портах 323 (UDP) також запущен часовий сервіс для синхронізації часу.

---

## Завдання 2: SSH-доступ з ключами та config (4 бали)

### 2.1. Генерування SSH-ключу

**Команда:**

```bash
ssh-keygen -t rsa -b 4096 -f ~/.ssh/id_rsa -N ""
```

**Результат:**

```
Generating public/private rsa key pair.
Created directory '/home/padav/.ssh'.
Your identification has been saved in /home/padav/.ssh/id_rsa
Your public key has been saved in /home/padav/.ssh/id_rsa.pub
The key fingerprint is:
SHA256:NmF6Tn8DhW+ztr+TEkguv1FtqgrmGyRLBQl8GSKQXqQ padav@finklif
The key's randomart image is:
+---[RSA 4096]----+
|+o+oo+           |
|..oo+.     .     |
|.E..  . o . .    |
| .   . o ..o .   |
|    o o So..= o  |
|   . + =.oo+.=   |
|    . + .oo *. . |
|     o o  .=.oo  |
|      o...o..ooo |
+----[SHA256]-----+
```

**Коментар:**
Успішно створена пара RSA-ключів з розміром 4096 біт без парольної фрази. Приватний ключ збережено у `~/.ssh/id_rsa`, публічний ключ у `~/.ssh/id_rsa.pub`. Отримано унікальний fingerprint для ідентифікації ключа.

---

### 2.2. Копіювання ключа на сервер

**Команда:**

```bash
ssh-copy-id -o StrictHostKeyChecking=no padav@localhost
```

**Результат:**

```
/usr/bin/ssh-copy-id: INFO: Source of key(s) to be installed: "/home/padav/.ssh/id_rsa.pub"
/usr/bin/ssh-copy-id: INFO: attempting to log in with the new key(s), to filter out any that are already installed

/usr/bin/ssh-copy-id: WARNING: All keys were skipped because they already exist on the remote system.
		(if you think this is a mistake, you may want to use -f option)
```

**Коментар:**
Публічний ключ успішно додано до `~/.ssh/authorized_keys` на сервері (localhost). Повторний запуск підтверджує, що ключ уже присутній на віддаленій системі.

---

### 2.3. Налаштування файлу SSH config

**Команда:**

```bash
cat > ~/.ssh/config << 'EOF'
Host myserver
    HostName localhost
    User padav
    IdentityFile ~/.ssh/id_rsa
    StrictHostKeyChecking no
EOF
```

**Перевірка:**

```bash
cat ~/.ssh/config
```

**Результат:**

```
Host myserver
    HostName localhost
    User padav
    IdentityFile ~/.ssh/id_rsa
    StrictHostKeyChecking no
```

**Коментар:**
SSH config файл створений з налаштуванням для хосту **myserver**. Конфігурація включає HostName, User та IdentityFile для автоматичного підключення з ключем.

---

### 2.4. Підключення короткою командою

**Команда:**

```bash
ssh myserver "echo SSH_OK; hostname; whoami"
```

**Результат:**

```
SSH_OK
finklif
padav
```

**Коментар:**
Підключення через псевдонім `myserver` працює без вказання IP, користувача чи шляху до ключа — усе береться з `~/.ssh/config`.

---

### 2.5. Перевірка входу без пароля

**Команда:**

```bash
ssh -o BatchMode=yes -o PasswordAuthentication=no myserver "echo NO_PASSWORD_REQUIRED"
```

**Результат:**

```
NO_PASSWORD_REQUIRED
```

**Коментар:**
Підключення відбувається **без запиту пароля** — автентифікація лише через SSH-ключ. Опція `PasswordAuthentication=no` підтверджує, що пароль не використовується.

**Підсумок завдання 2:**
- **Ім'я Host у config:** `myserver`
- **Підключення без пароля:** так, працює

---

## Завдання 3: Копіювання файлів між машинами (4 бали)

### 3.1. Створення тестового файлу

**Команда:**

```bash
echo "test" > test.txt
cat test.txt
```

**Результат:**

```
test
```

**Коментар:**
Локальний тестовий файл `test.txt` створений у домашній директорії з вмістом "test".

---

### 3.2. Передача файлу через SCP

**Команда:**

```bash
scp test.txt myserver:/tmp/test.txt
ssh myserver "cat /tmp/test.txt"
```

**Результат:**

```
test
```

**Коментар:**
Файл успішно передано на сервер через SCP (шифрований канал SSH). На сервері файл збережено за шляхом `/tmp/test.txt`.

---

### 3.3. Створення директорії на сервері та підготовка локальної папки

**Команди:**

```bash
ssh myserver "mkdir -p /tmp/mydir"
mkdir -p ~/mydir
echo "sync" > ~/mydir/file.txt
ls -la ~/mydir/
```

**Результат:**

```
DIR_CREATED
total 12
drwxr-xr-x 2 padav padav 4096 Jun  8 14:45 .
drwxr-x--- 7 padav padav 4096 Jun  8 14:45 ..
-rw-r--r-- 1 padav padav    5 Jun  8 14:45 file.txt
```

**Коментар:**
На сервері створено директорію `/tmp/mydir/`. Локально підготовлено папку `~/mydir/` з файлом `file.txt` для синхронізації.

---

### 3.4. Синхронізація через RSYNC

**Команда:**

```bash
rsync -avz ~/mydir/ myserver:/tmp/mydir/
```

**Результат:**

```
sending incremental file list
./
file.txt

sent 135 bytes  received 38 bytes  346.00 bytes/sec
total size is 5  speedup is 0.03
```

**Коментар:**
Rsync синхронізував локальну папку `~/mydir/` з `/tmp/mydir/` на сервері. Передано файл `file.txt` зі стисненням (`-z`) та збереженням атрибутів (`-a`).

---

### 3.5. Перевірка через SFTP

**Команда:**

```bash
sftp -b - myserver << EOF
ls /tmp/test.txt
ls /tmp/mydir/
ls /tmp/mydir/file.txt
bye
EOF
```

**Результат:**

```
sftp> ls /tmp/test.txt
/tmp/test.txt
sftp> ls /tmp/mydir/
/tmp/mydir/file.txt
sftp> ls /tmp/mydir/file.txt
/tmp/mydir/file.txt
```

**Коментар:**
Через SFTP підтверджено наявність усіх переданих файлів на сервері.

**Підсумок завдання 3:**
- **Шляхи до файлів на сервері:** `/tmp/test.txt`, `/tmp/mydir/file.txt`
- **Команда для перевірки:** `sftp myserver` з подальшим `ls /tmp/test.txt` та `ls /tmp/mydir/`

---
