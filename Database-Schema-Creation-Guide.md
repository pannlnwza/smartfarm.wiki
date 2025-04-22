# Database Schema Creation Guide

This guide outlines how to create the database schema for the SmartFarm project. The schema consists of the following tables:

- `smartfarm`
- `weather_api`
- `sunrise_sunset`
- `plant_health`

Each table is essential for managing data related to the SmartFarm project, including sensor data, weather forecasts, and plant health status.

## Table 1: `smartfarm`

The `smartfarm` table stores the data from the sensors in the SmartFarm system. It includes information about soil moisture, temperature, light levels, and timestamps.

### Schema:
![Screenshot 2568-04-22 at 23 04 22](https://github.com/user-attachments/assets/6abf5730-162c-4028-9bb4-31d8d07293de)

## Table 2: `weather_api`

The `weather_api` table stores weather-related data retrieved from the OpenWeather API. This table includes temperature, humidity, and other relevant weather parameters at the given location.

### Schema:
![Screenshot 2568-04-22 at 23 04 47](https://github.com/user-attachments/assets/231ac6a3-92ec-4bca-abe7-459c6ecf694a)

## Table 3: `sunrise_sunset`

The `sunrise_sunset` table stores the times for sunrise and sunset based on the location of the SmartFarm system. This data helps track sunlight duration for plant care.

### Schema:
![Screenshot 2568-04-22 at 23 04 36](https://github.com/user-attachments/assets/32256a9d-6ea0-4220-a906-b450b749a0e9)

## Table 4: `plant_health`

The `plant_health` table stores information about the health status of the plants based on sensor data using the prediction model.

### Schema:
![Screenshot 2568-04-22 at 23 05 02](https://github.com/user-attachments/assets/a25f2ce1-d881-4315-84e2-336be31fddf9)



