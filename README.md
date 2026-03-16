# yokohama-hazardmap
日本語のREADMEはこちらです: [README.ja.md](README.ja.md)

This repository contains an open-source hazard map application for the city of Yokohama, Japan.

## Features
- Displays polygons representing hazard areas for landslides and flooding
- Allows toggling between different hazard types
- Displays markers for emergency shelters in the city

## Requirements
This project uses Deno as the runtime environment. Deno version 1.14.0 or later is required.

## Usage
To run the application locally:

1. Clone the repository
2. Install Deno: https://deno.land/
3. Run the server script: `deno run --allow-net --allow-read serve.js`
4. Open the application in your web browser at `http://localhost:8000`

## Data / API
The application uses static GeoJSON data stored in the repository to display the hazard polygons. The emergency shelter locations are loaded from a JSON file.

## License
This project is licensed under the [MIT License](LICENSE).
