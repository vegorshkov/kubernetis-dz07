# kubernetis-dz07
Домашнее задание "Helm"


# Домашнее задание к занятию «Helm»

### Цель задания

В тестовой среде Kubernetes необходимо установить и обновить приложения с помощью Helm.

------

### Чеклист готовности к домашнему заданию

1. Установленное k8s-решение, например, MicroK8S.
2. Установленный локальный kubectl.
3. Установленный локальный Helm.
4. Редактор YAML-файлов с подключенным репозиторием GitHub.



------

### Инструменты и дополнительные материалы, которые пригодятся для выполнения задания

1. [Инструкция](https://helm.sh/docs/intro/install/) по установке Helm. [Helm completion](https://helm.sh/docs/helm/helm_completion/).

------

### Задание 1. Подготовить Helm-чарт для приложения

Установка helm:

curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash

![alt text](image.png)


1. Необходимо упаковать приложение в чарт для деплоя в разные окружения. 
        
     для Helm чарта, предлагается простая IoT модель отправки данных в mqtt и подсчет рандомайзно полученных  0 и 1. Отправка, и считывание:

    MQTT Broker - eclipse-mosquitto
    Publisher - Python скрипт, который генерирует 0/1 и публикует в MQTT
    Consumer + Web UI - Flask приложение, которое читает из MQTT и отдает HTML страницу со статистикой
        
        Инициализация чарта:
helm create netologyapp - создаем чарт

![alt text](image-1.png)

Проверим на Ошибки:

![alt text](image-2.png)

![alt text](image-3.png)

![alt text](image-4.png)

Этот файл netologyapp-0.1.0.tgz — это сжатый архив Helm-чарта, содержащий метаданные (Chart.yaml), переменные (values.yaml) и шаблоны манифестов (templates/), готовый к распространению и установке.

2. Каждый компонент приложения деплоится отдельным deployment’ом или statefulset’ом.

Для каждого из трех компонентов (Mosquitto, Node-RED, Redis) создан отдельный манифест Deployment (deployment-mosquitto.yaml, deployment-nodered.yaml, deployment-redis.yaml)

3. В переменных чарта измените образ приложения для изменения версии.

В файле values.yaml теги образов вынесены в переменные image.tag для каждого компонента. При установке мы изменяли версии, передавая новые значения через флаг --set (например, --set mosquitto.image.tag="2.0.17").

Проверим:
![alt text](image-5.png)

![alt text](image-6.png)

![alt text](image-7.png)

Удаляем: "kubectl delete namespace test-namespace"

![alt text](image-8.png)

------
### Задание 2. Запустить две версии в разных неймспейсах

1. Подготовив чарт, необходимо его проверить. Запуститe несколько копий приложения.

Создаем неймспайс:

kubectl create namespace app1
kubectl create namespace app2

![alt text](image-9.png)

2. Одну версию в namespace=app1, вторую версию в том же неймспейсе, третью версию в namespace=app2.

Установим v.1 в app1

helm install release-v1 ./netologyapp-0.1.0.tgz -n app1

![alt text](image-10.png)

Установим v.2 в app1

helm install release-v2 ./netologyapp-0.1.0.tgz -n app1 --set mosquitto.image.tag="2.0.17" --set nodered.image.tag="3.0.2" --set redis.image.tag="7.0.0"

![alt text](image-11.png)

Установим v.3 в app2

helm install release-v3 ./netologyapp-0.1.0.tgz -n app2 --set mosquitto.image.tag="2.0.16" --set nodered.image.tag="2.2.3" --set redis.image.tag="6.2.6"

![alt text](image-12.png)

3. Продемонстрируйте результат.

Просмотрим все установленные helm:   "helm list -A"

![alt text](image-13.png)

Посмотрим все неймспейсы: "kubectl get pods -n app1", "kubectl get pods -n app2"

![alt text](image-14.png)

![alt text](image-15.png)


