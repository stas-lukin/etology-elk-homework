# Домашнее задание: ELK стек

**Студент:** stas-lukin
**Дата:** 11 мая 2026 г.

---

## Задание 1. Elasticsearch

### Команда:
```bash
docker exec stas-elasticsearch-1 curl -X GET 'localhost:9200/_cluster/health?pretty'
```

### Скриншот:
![Elasticsearch](screenshots/задание1_elasticsearch_cluster_health.png)

---

## Задание 2. Kibana

### Скриншот Dev Tools:
![Kibana](screenshots/задание2_kibana_dev_tools.png)

---

## Задание 3. Logstash + Nginx

### Скриншот логов Nginx:
![Logstash](screenshots/задание3_logstash_nginx_logs.png)

---

## Задание 4. Filebeat

### Скриншот логов через Filebeat:
![Filebeat](screenshots/задание4_filebeat_nginx_logs.png)

---

## Команды для запуска

```bash
docker compose -f docker-compose_hw.yml up -d
for i in {1..30}; do curl http://localhost:80 > /dev/null 2>&1; done
curl -X GET "localhost:9200/_cat/indices?v"
```

**Все задания выполнены.**
