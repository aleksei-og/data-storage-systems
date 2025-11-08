# data-storage-systems
# Task Management System (Python + Node.js + Kubernetes)

Данный проект представляет собой распределённую систему управления задачами (Task Management System).  
Система позволяет пользователям создавать, редактировать и отслеживать задачи, получать email-уведомления и автоматически обрабатывать просроченные задачи.

Архитектура построена на микросервисном подходе и развернута в Kubernetes.

## Архитектура системы

Поток данных в системе:

Пользователь → Frontend → Backend → Database  
Backend → RabbitMQ → Email Service  
Task Scheduler → Backend + Database

## Компоненты

| Компонент | Технологии | Назначение |
|----------|------------|------------|
| Frontend UI | React + TypeScript | Веб-интерфейс для работы с задачами |
| Backend API | Node.js + Express + TypeORM | Бизнес-логика и управление задачами |
| Database | PostgreSQL | Хранение данных пользователей и задач |
| Message Queue | RabbitMQ | Асинхронная обработка уведомлений |
| Email Notification Service | Python + SMTP | Отправка email-уведомлений |
| Task Scheduler | CronJob | Автоматическая обработка просроченных задач |

## Хранение данных

Система хранит:
- Пользователей и роли
- Задачи
- Статусы задач
- Историю изменений

База данных: PostgreSQL.

## Уведомления

Email-уведомления отправляются при:
- создании задачи
- изменении статуса
- завершении задачи
- ежедневной проверке просроченных задач (CronJob)

Передача запросов на отправку писем выполняется через RabbitMQ.

## Kubernetes манифесты

| Файл | Назначение |
|------|------------|
| frontend-deployment.yaml | Развёртывание фронтенда |
| frontend-ingress.yaml | Публикация фронтенда через HTTP |
| backend-deployment.yaml | Развёртывание backend API |
| database-deployment.yaml | Развёртывание базы данных |
| database-secret.yaml | Данные для подключения к БД |
| email-service-deployment.yaml | Развёртывание сервиса уведомлений |
| task-scheduler-cronjob.yaml | Периодические задачи (Cron) |
| configmap.yaml | Общие переменные окружения |
| network-policy-default-deny.yaml | Блокировка трафика по умолчанию |
| network-policy-frontend-backend.yaml | Разрешение трафика Frontend → Backend |
| network-policy-backend-db.yaml | Разрешение трафика Backend → Database |
| network-policy-backend-email.yaml | Разрешение трафика Backend → Email Service |

## Ресурсы (Requests / Limits)

| Сервис | CPU Request | CPU Limit | RAM Request | RAM Limit |
|--------|------------|-----------|-------------|-----------|
| Frontend | 500m | 1 CPU | 256Mi | 512Mi |
| Backend | 1 CPU | 2 CPU | 512Mi | 1Gi |
| Database | 2 CPU | 3 CPU | 1Gi | 2Gi |
| Email Service | 500m | 1 CPU | 256Mi | 512Mi |
| RabbitMQ | 1 CPU | 2 CPU | 512Mi | 1Gi |

## Сетевые политики

- По умолчанию весь трафик между pod’ами запрещён
- Разрешения выдаются только явно
- Это повышает безопасность и управляемость сети
