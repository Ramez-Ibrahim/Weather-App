# Weather App

This is a simple weather dashboard application that allows users to check the current weather and 5-day forecast for a specific city or their current location.

## Features

- **Search by City Name:** Enter a city name in the input field and click "Search" to get weather details.
- **Use Current Location:** Click the "Use Current Location" button to fetch weather based on your current GPS coordinates.
- **Responsive Design:** The app is designed to work seamlessly across various devices and screen sizes.

## How to Use

1. **Clone the Repository:**
   ```bash
   git clone https://github.com/Ramez-Ibrahim/Weather-App.git
   cd Weather-App
   ```

2. **Get API Key:**
   Obtain an API key from [OpenWeatherMap](https://openweathermap.org/) and replace `API_KEY` in `script.js` with your key locally. Anyone who can load the app can see the key in the browser source.

3. **Run the App:**
   Run `python3 -m http.server 8000` from the repository root and open http://localhost:8000. Enter a city to search, or click **Use Current Location** and allow location access when prompted.

## Technologies Used

- HTML
- CSS (with custom styling)
- JavaScript (Vanilla JS for fetching data and DOM manipulation)

## Credits

- Weather data provided by [OpenWeatherMap API](https://openweathermap.org/).
- This project was based on a [video tutorial](https://youtu.be/SeXg3AX82ig?si=f0q6Qo29C8aLXY_y) By CodingNepal.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---
