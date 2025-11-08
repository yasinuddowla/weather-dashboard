# Weather Dashboard

A simple, responsive weather dashboard mockup built with vanilla HTML, CSS (Tailwind), and JavaScript. This project currently uses mock data to simulate weather API responses.

## Project Status

**Current Status:** Mockup/Prototype  
This is a mockup project that demonstrates the UI and functionality without requiring an API key. Real weather data integration can be added later.

## Features

- **City Search**: Enter a city name to fetch weather information
- **Weather Details View**: Displays comprehensive weather information including:
  - Location and country code
  - Weather icon and description
  - Current temperature and "feels like" temperature
  - Humidity percentage
  - Wind speed
  - Atmospheric pressure
  - Cloudiness percentage
- **Recent Searches**: Automatically saves and displays your recent searches (stored in browser localStorage)
- **Loading States**: Visual feedback during data fetching
- **Error Handling**: User-friendly error messages for invalid city names
- **Responsive Design**: Works seamlessly on desktop and mobile devices

## Getting Started

### Prerequisites

No dependencies required! This project uses:
- Tailwind CSS (via CDN)
- Vanilla JavaScript
- Browser localStorage

### Usage

1. Open `index.html` in your web browser
2. Enter a valid city name in the search field
3. Click "Search" or press Enter
4. View the weather details for the selected city

### Supported Cities (Mock Data)

The following cities have mock weather data available:

- **Dhaka** (BD)
- **London** (GB)
- **New York** (US)
- **Tokyo** (JP)
- **Paris** (FR)
- **Sydney** (AU)

*Note: City names are case-insensitive. You can search for "dhaka", "Dhaka", or "DHAKA".*


## Future Enhancements

When ready to integrate with a real weather API:

1. **API Integration**: Replace mock data with actual API calls (e.g., OpenWeatherMap)
2. **API Key Configuration**: Add secure API key management
3. **Extended City Support**: Support for any city worldwide via API
4. **Forecast Data**: Add multi-day weather forecasts
5. **Geolocation**: Auto-detect user location for weather
6. **Unit Toggle**: Switch between Celsius and Fahrenheit
7. **Weather Maps**: Visual weather map integration

## Technical Details

- **Frontend Framework**: None (Vanilla JavaScript)
- **Styling**: Tailwind CSS (CDN)
- **Data Storage**: Browser localStorage for recent searches
- **No Build Process**: Direct HTML file execution

## License

This is a practice project for learning purposes.


