# las-depth-map-converter

## Overview
`las-depth-map-converter` is a tool designed to convert LAS files into depth maps. It simplifies the process of visualizing and analyzing 3D point cloud data.

## Features
- Converts LAS files to depth maps.
- Supports various customization options for output.
- Easy-to-use interface.

## Installation
1. Clone the repository:
   ```bash
   git clone https://github.com/your-repo/las-depth-map-converter.git
   ```
2. Navigate to the project directory:
   ```bash
   cd las-depth-map-converter
   ```
3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

## Usage
Run the converter with the following command:
```bash
python las2eqr.py <folder_path>
```

### Additional Options
- `--width`: Specify the width of the output depth map (default: 4096).
- `--height`: Specify the height of the output depth map (default: 2048).
- `--inpaint-passes`: Number of inpainting passes to fill missing data (default: 2).
- `--max-range`: Maximum range for depth scaling (default: 300.0).

## Screenshots
Below are some screenshots of the tool in action:

<table>
  <tr>
    <td><b>Initial LAS File - View 1</b></td>
    <td><b>Initial LAS File - View 2</b></td>
  </tr>
  <tr>
    <td><img src="screenshots/initial_las1.png" alt="Initial LAS File 1" width="300"></td>
    <td><img src="screenshots/initial_las2.png" alt="Initial LAS File 2" width="300"></td>
  </tr>
  <tr>
    <td><b>Merged LAS File - View 1</b></td>
    <td><b>Merged LAS File - View 2</b></td>
  </tr>
  <tr>
    <td><img src="screenshots/merged1.png" alt="Merged LAS File 1" width="300"></td>
    <td><img src="screenshots/merged2.png" alt="Merged LAS File 2" width="300"></td>
  </tr>
  <tr>
    <td><b>Panorama View</b></td>
    <td><b>Resulting Depth Map</b></td>
  </tr>
  <tr>
    <td><img src="screenshots/Panorama.jpg" alt="Panorama" width="300"></td>
    <td><img src="screenshots/result-depthmap.png" alt="Result Depth Map" width="300"></td>
  </tr>
</table>

## License
This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

## Contributing
Contributions are welcome! Please open an issue or submit a pull request for any improvements or bug fixes.