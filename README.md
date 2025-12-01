# Если лень клонировать files.rar все лежит
# ClickHouse Single-Node for Kuber

Я решил попробовать сделать параматизацию через helm chart, вроде даже улобнее чем чем просто .conf файлик.

Запуск и тесты проводилсь в  **K3S**
## Содержание репозитория

Файлы, которые должны быть в папке:


* Chart.yaml              - метаданные чарта
* `values.yaml`             - параметры развертывания
* `secret-users.yaml`   - Secret с паролями пользователей
* ` templates/
* `  -deployment.yaml`     - Deployment для ClickHouse
* `  -service.yaml`    - Service для доступа к Pod
* `  -pvc.yaml`               - PersistentVolumeClaim
* `  -configmap-users.yaml`- ConfigMap с users.xml


## Быстрая установка в k3s

```bash
kubectl create ns clickhouse
```


```bash
helm install clickhouse ./dirname -n clickhouse
```

---

## Конфигурация - `values.yaml`


```bash
replicaCount: 1

image:
  repository: clickhouse/clickhouse-server
  tag: 23.10 # версия кликхауса

users:
  user1: "123321" # пользователь для кликхауса

service:
  type: ClusterIP # для подключения
  port: 8123
  tcp_port: 9000

persistence: # настройки хранилища
  enabled: true
  accessModes:
    - ReadWriteOnce
  size: 3Gi
  storageClass: "local-path"

namespace: clickhouse 

```

