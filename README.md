# Toronto Metropolitan University - Biophilic Design Interactive Map

![BIOPHILIC DESIGN - TMU CAMPUS](Screenshot%202025-11-12%20211112.png)

*Interactive campus map showcasing biophilic design patterns and the TMU Mood Route*

An interactive web-based mapping application that documents and visualizes biophilic design patterns across the Toronto Metropolitan University (TMU) campus. This project explores how natural elements, lighting, and spatial design contribute to human well-being in educational environments.

## Overview

Biophilic design improves well-being by reducing stress, enhancing creativity, and promoting healing. The '14 Patterns of Biophilic Design' framework explores the relationship between nature, human biology, and the built environment. It offers strategies for incorporating biophilic elements into design applications to benefit individuals and society.

The project features an interactive campus map with clickable nodes for each location, showcasing biophilic design elements including visual connections with nature, dynamic lighting, natural materials, and the designated **TMU Mood Route** - a walking path through campus that highlights biophilic design principles.

## 🌿 About

This project is a comprehensive study of biophilic design implementation at TMU, featuring an interactive map that allows users to explore different campus locations and learn about the biophilic patterns present in each space. Biophilic design is an approach that incorporates natural elements, patterns, and processes into the built environment to improve human health and well-being.

## 📍 Features

- **Interactive Campus Map**: Clickable markers on a campus map showing various locations
- **Location Documentation**: Detailed information about biophilic design patterns in each space
- **Image Galleries**: Visual documentation of each location with multiple images
- **Research Resources**: Collection of academic papers and resources on biophilic design
- **Pattern Analysis**: Documentation of specific biophilic patterns found in each location

## 🗺️ Campus Locations

The project documents biophilic design patterns in the following locations:

- **CCB** - Campus Community Building
- **CLASSROOMS** - Various classroom spaces
- **DCC** - Design and Communication Centre
- **ENG** - Engineering Building
- **EPH** - Engineering and Architectural Sciences Building
- **KH** - Kerr Hall
- **LIB** - Library/Podium
- **MATERIALS** - Materials and design spaces
- **RCC** - Recreation and Athletics Centre
- **SLC** - Student Learning Centre
- **SUN** - Spaces with solar analysis

## 🎨 Biophilic Design Patterns Documented

The project identifies and documents various biophilic design patterns including:

1. **Visual Connection with Nature**: Views of natural elements, terraces, and connecting bridges
2. **Dynamic & Diffuse Light**: Natural lighting through skylights and windows
3. **Non-rhythmic Sensory Stimuli**: Elements that create varied sensory experiences
4. **Prospect and Refuge**: Spaces that offer both views and shelter
5. **Material Connection with Nature**: Use of natural materials and textures
6. **Complexity and Order**: Patterns that mimic natural complexity

## 🛠️ Technologies Used

- **HTML5** - Structure and layout
- **CSS3** - Styling and animations
- **JavaScript** - Interactive functionality and dynamic content loading
- **Bootstrap 5** - Responsive framework and UI components
- **Python** - Utility scripts for path generation
- **Font Awesome** - Icons for markers and UI elements

## 📁 Project Structure

```
TorontoBiophilcDesign/
├── index.html              # Main interactive map page
├── functions.js            # JavaScript functions for loading descriptions
├── styles.css              # Styling for the map and markers
├── generatepath.py         # Python utility for generating image paths
├── descriptions/           # Text descriptions for each location
│   ├── one.txt
│   ├── two.txt
│   └── ...
├── CCB/                    # Images for Campus Community Building
├── CLASSROOMS/             # Classroom documentation images
├── DCC/                    # Design and Communication Centre images
├── ENG/                    # Engineering Building images
├── EPH/                    # Engineering and Architectural Sciences images
├── KH/                     # Kerr Hall images
├── LIB/                    # Library images
├── MATERIALS/              # Materials documentation
├── RCC/                    # Recreation Centre images
├── SLC/                    # Student Learning Centre images
├── SUN/                    # Solar analysis images and data
└── mood_routes/            # Mood route documentation
```

## 📚 Research Resources

The repository includes several research papers and resources on biophilic design:

- **Indoor air quality in schools.pdf** - Research on air quality in educational environments
- **Lighting in Schools.pdf** - Studies on natural and artificial lighting
- **Overheating measurement and simulation in classroom.pdf** - Thermal comfort research
- **Urban gardens as a space to Engender Biophilia.pdf** - Urban biophilic design
- **How do humans value urban nature.pdf** - Human-nature connection research
- **Guide to living terrace roofs and green roofs.pdf** - Green infrastructure
- **Glumac-Shanghai-Office-Fall-2016.pdf** - Case study on biophilic office design

## 🚀 Getting Started

### Prerequisites

- A modern web browser (Chrome, Firefox, Safari, Edge)
- A local web server (for best results, due to CORS restrictions)

### Installation

1. Clone the repository:
```bash
git clone https://github.com/leolorence12345/TorontoBiophilcDesign.git
cd TorontoBiophilcDesign
```

2. Serve the files using a local web server:

**Using Python:**
```bash
# Python 3
python -m http.server 8000

# Python 2
python -m SimpleHTTPServer 8000
```

**Using Node.js:**
```bash
npx http-server
```

**Using PHP:**
```bash
php -S localhost:8000
```

3. Open your browser and navigate to:
```
http://localhost:8000/index.html
```

## 🎯 Usage

1. **Explore the Map**: Click on markers on the interactive campus map
2. **View Descriptions**: Each marker opens a modal with detailed information about biophilic patterns
3. **Browse Images**: Navigate through image carousels to see visual documentation
4. **Read Research**: Access PDF resources in the repository for deeper understanding

## 📝 Marker System

Each location on the map has interactive markers with different icons:
- 🔍 **Magnifying Glass** - Investigation/analysis points
- ❓ **Question Mark** - Inquiry/exploration points
- 📎 **Paperclip** - Documentation points
- 💡 **Lightbulb** - Design insights
- 🔄 **Reply** - Connection/relationship points

## 🔧 Utility Scripts

### `generatepath.py`

A Python utility script to generate relative paths for images in a directory. Useful for updating image paths in the JavaScript code.

**Usage:**
```python
# Update the image_dir variable in the script
image_dir = 'path/to/your/image/directory'

# Run the script
python generatepath.py
```

## 🎨 Customization

### Adding New Locations

1. Add images to a new directory (e.g., `NEW_LOCATION/`)
2. Create a description file in `descriptions/` (e.g., `new_location.txt`)
3. Add a marker in `index.html` with appropriate positioning
4. Create a corresponding `loadDescription()` function in `functions.js`

### Styling

Modify `styles.css` to customize:
- Marker colors and sizes
- Map container dimensions
- Modal styling
- Animation effects

## 📊 Project Statistics

- **Locations Documented**: 11+ campus locations
- **Biophilic Patterns Identified**: 6+ major patterns
- **Research Papers Included**: 7+ academic resources
- **Images Documented**: 100+ location photographs

## 🤝 Contributing

Contributions are welcome! If you'd like to add new locations, improve documentation, or enhance functionality:

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

## 📄 License

[Specify your license here]

## 👥 Authors

- Project developed for Toronto Metropolitan University biophilic design research

## 🙏 Acknowledgments

- Toronto Metropolitan University for providing access to campus spaces
- Research contributors and authors of included papers
- Biophilic design community for inspiration and guidance

## 📧 Contact

For questions or inquiries about this project, please open an issue on GitHub.

---

**Note**: This project is part of ongoing research into biophilic design in educational environments. The interactive map serves as both a documentation tool and an educational resource for understanding how natural elements can be integrated into built environments to enhance human well-being.
