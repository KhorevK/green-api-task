# Тестовое задание на должность - «DevOps-инженер» (GREEN-API)


## Безопасность и SSL-сертификаты
Поскольку работа с GREEN-API подразумевает передачу чувствительных данных (ключей авторизации `idInstance` и `ApiTokenInstance`, а также номеров телефонов), использование протокола **HTTP недопустимо** из соображений безопасности. 

Для шифрования трафика был настроен HTTPS. Так как проект разворачивается на выделенном IP-адресе без привязанного доменного имени, был использован функционал **Let's Encrypt** по выдаче *short-lived* (6-дневных) SSL-сертификатов напрямую для IP-адресов. Инфраструктура упакована в Docker Compose, а контейнер с Certbot автоматически занимается ротацией и продлением этих сертификатов в фоновом режиме.


---


## Установка с помощью Docker Compose

### 1. Проверка публичного IP-адреса сервера
```bash
$ curl icanhazip.com
```
![alt text](docs/screen-1.png)

### 2. Проверим nginx.conf что блок с ssl отключен, тк нет готовых сертификатов
```bash
$ cat nginx.conf
```
![alt text](docs/screen-2.png)

### 3. Запустим Docker Compose
```bash
$ docker compose up -d
```
![alt text](docs/screen-3.png)

### 4. Запросим SSL сертификат
```bash
$ docker compose run --rm --entrypoint "" certbot certbot certonly \
  --webroot -w /usr/share/nginx/html \
  --ip-address 81.94.159.120 \
  --preferred-profile shortlived \
  -m your.email@example.com \
  --agree-tos --no-eff-email
```
![alt text](docs/screen-4.png)

### 5. После успешного выпуска изменим nginx.conf
```bash
$ cat nginx.conf
```
![alt text](docs/screen-5.png)

### 5. Перезапускаем Nginx с обновленным конфигом
```bash
$ docker compose restart web
```
![alt text](docs/screen-6.png)

## Демонстрания работы

### Без сертификата
![alt text](docs/page-http.png)

### С сертификатом
![alt text](docs/page-https.png)

### getSettings
![alt text](docs/page-https-2.png)

### getStateInstance
![alt text](docs/page-https-3.png)

### sendMessage
![alt text](docs/page-https-4.png)

### sendFileByUrl
![alt text](docs/page-https-5.png)
