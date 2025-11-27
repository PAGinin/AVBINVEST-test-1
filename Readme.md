Задание 1
Напиши минимальный docker-compose.yml, который поднимает:
- контейнер с Nginx в роли reverse-proxy;
- контейнер с простым web-service на порту 5000;
- отдельную docker-сеть;
- healthcheck для web-service.

# Запуск
docker compose up --build
# В терминале:
curl http://localhost:8080/
# Должно вернуть: Hello from Flask!

# healthcheck

docker inspect <web-container-id> | grep -A 10 Health