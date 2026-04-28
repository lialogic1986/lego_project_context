# LEGO Train System

## Goal

Система управления LEGO поездами с видео и распознаванием.

## Основные функции

* Управление поездами через BLE (Powered Up)
* Видео поток с ESP32-CAM (UDP MJPEG)
* Распознавание ArUco маркеров
* Event-driven архитектура (WebSocket event bus)
* GUI с отображением поездов и состояния

## Технологии

* Python 3.10 (asyncio, multiprocessing)
* OpenCV (ArUco)
* Bleak (BLE)
* ESP-IDF (ESP32, NimBLE)
* WebSockets

## Ключевая концепция

1 поезд = 1 логическая сущность = (камера + LEGO устройство)

