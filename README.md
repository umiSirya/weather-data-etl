# Week 7: Weather Data ETL Pipeline

## Project Overview
This project builds a basic ETL (Extract, Transform, Load) pipeline that pulls real-time weather data for multiple African cities and prepares it for analysis. 

## Data Source
OpenWeather Current Weather API (https://openweathermap.org/api)

## ETL Process
1. **Extract:** Connected to the OpenWeather API using Python's `requests` library, pulling live weather data for 5 cities across Africa — Nairobi, Lagos, Cairo, Johannesburg, and Accra.
2. **Transform:** Parsed the nested JSON responses into a clean Pandas DataFrame — renamed fields, converted temperatures to Celsius, converted Unix timestamps to UTC datetimes, and typed the weather condition column as a category.
3. **Load:** Saved the cleaned dataset to a CSV file (`weather_data.csv`) and a SQLite database (`weather_data.db`) for downstream analysis.

## Tools Used
- Python
- Requests (API calls)
- Pandas (data transformation)
- SQLite3 (storage)
- Jupyter Notebook

## Steps Taken
1. Created an OpenWeather account and generated an API key.
2. Wrote a `fetch_weather()` function to retrieve data per city, with error handling for failed requests.
3. Wrote a `transform_weather()` function to structure the raw JSON into a clean DataFrame.
4. Loaded the final dataset into CSV and SQLite formats.
5. Ran comparative analysis on temperature, humidity, and weather conditions across all 5 cities.

## Key Findings
Weather data was collected for 5 cities across Africa on 17th July 2026, showing notable variation in both temperature and precipitation patterns despite the cities sharing similar latitudes.

- **Temperature:** Cairo recorded the highest temperature at 37.66°C, over 16°C warmer than the coolest city, Johannesburg, at 21.22°C — coastal/southern cities stayed noticeably cooler than the North African city of Cairo on the same day.
- **Humidity:** Lagos had the highest humidity at 90%, consistent with its coastal, tropical location, while Cairo had the lowest humidity at just 15%, reflecting its arid desert climate.
- **Weather Conditions:** Conditions were split across the dataset — Rain in Nairobi and Lagos, Clear skies in Cairo and Johannesburg, and Clouds in Accra — showing the value of pulling from multiple cities rather than relying on a single-city snapshot.
- **Takeaway:** Even within one continent and at a single point in time, weather can vary dramatically by region, driven by proximity to coastlines, latitude, and local climate zones (desert vs. tropical vs. subtropical highland).

