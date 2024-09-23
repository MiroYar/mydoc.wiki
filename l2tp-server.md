# Настройка L2TP сервера на MicroTik роутере

## 1. Настройки пула адресов

`IP` -> `Pool`

![Pool](https://github.com/MiroYar/mydoc/blob/main/docs/microtic/img/pool.png)
[[https://github.com/MiroYar/mydoc/blob/main/docs/microtic/img/pool.png|alt=Pool]]

## 2. Настройки профиля

`PPP` -> `Profiles`

В настройке `Remote Address` выбран пул из настройки в предыдущем пункте.

![Profiles](https://github.com/MiroYar/mydoc/blob/main/docs/microtic/img/profiles.png)

## 3. Настройки авторизации

`PPP` -> `Secrets`

В настройке `Profile` выбран профиль из настроки в предыдущем пункте.

![Secrets](https://github.com/MiroYar/mydoc/blob/main/docs/microtic/img/secrets.png)

## 4. Включение l2tp сервера

`PPP` -> `Interface` -> `L2TP Server`

![L2TP Server](https://github.com/MiroYar/mydoc/blob/main/docs/microtic/img/l2tp-server.png)

## 5. Настройки NAT

`IP` -> `Firewall` -> `NAT`

![NAT](https://github.com/MiroYar/mydoc/blob/main/docs/microtic/img/nat-01.png)
![NAT](https://github.com/MiroYar/mydoc/blob/main/docs/microtic/img/nat-02.png)

[Источник](https://vk.com/video?q=Настройка%20защищённого%20VPN%20L2TP%20на%20маршрутизаторе.&z=video-34914823_456239303%2Fpl_cat_trends)