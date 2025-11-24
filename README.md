TASK7:

# Fetch Users API Demo

## Overview
This project is a simple web application demonstrating how to fetch user data from an external API and display it on a web page using HTML, CSS, and JavaScript. It uses the Fetch API to retrieve a list of users from the JSONPlaceholder API and dynamically creates user cards with their name, email, and address.

## Features
- Fetches user data from [JSONPlaceholder](https://jsonplaceholder.typicode.com/users) API.
- Dynamically generates user cards displaying:
  - Name
  - Email
  - Address (street, city, zipcode)
- Reload button to fetch and reload the user data.
- Responsive and clean user interface with hover effects on user cards.
- Error handling for network or API failures with a user-friendly message.

## Technologies Used
- HTML5 for structure
- CSS3 for styling and layout
- JavaScript (ES6) for fetching data and DOM manipulation
- Fetch API for HTTP requests

## File Structure
- index.html — Main HTML file containing structure, style, and embedded JavaScript.

## How to Use
1. Open the index.html file in any modern web browser.
2. The user list will automatically be fetched and displayed on page load.
3. Click the "Reload Data" button to manually refresh the user list.
4. If the data fails to load, an error message will be shown below the list.

## Code Highlights
- Uses fetch() to asynchronously retrieve user data.
- Checks for successful HTTP response before parsing JSON.
- Creates user cards by dynamically injecting HTML.
- Displays error messages if the fetch fails.
- Simple, clean CSS styling with hover animations on user cards.

## Customization
- API URL can be changed by modifying the apiURL variable in the script.
- User card layout and styles can be customized via CSS in the <style> block.
- Additional user details can be displayed by updating the card creation logic.

## Limitations
- Uses a mock API (JSONPlaceholder), so data is static and for demonstration only.
- No pagination or advanced filtering is implemented.
- Internet connection required to fetch API data.

***

OUTPUT:
<img width="1750" height="643" alt="Screenshot 2025-11-24 182557" src="https://github.com/user-attachments/assets/73d8638f-1454-4b24-b5b4-f6f704a484aa" />
<img width="1727" height="862" alt="Screenshot 2025-11-24 182725" src="https://github.com/user-attachments/assets/dacde883-c711-4f61-ac99-eff77bcbdc66" />

