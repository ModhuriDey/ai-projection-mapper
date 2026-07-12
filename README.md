# AI Projection Mapper
An AI-powered projection-mapping application designed to make projection mapping accessible to people without professional design or technical experience.

## Project Vision
The application allows users to point a phone or camera at a physical object, select or outline it, choose a design, and project the design accurately onto the object.

Examples include:
- Projecting floral animations onto a sofa
- Previewing wallpaper patterns on a wall
- Testing furniture colours and materials
- Creating holiday decorations
- Producing retail and event displays

## Proposed Workflow
1. Connect the device to a projector
2. Point the camera at an object
3. Select or outline the object
4. Detect the object's shape and edges
5. Choose or upload a visual design
6. Automatically create the projection mask
7. Warp and align the visual
8. Project the result
9. Automatically correct alignment if the projector moves

## Core Features

### Manual Object Outlining
Users can draw a polygon around an object using the camera preview.

### AI Object Segmentation
The application identifies objects and automatically produces a projection mask.

### Automatic Perspective Correction
The selected visual is resized, warped and aligned with the physical surface.

### One-Click Projector Calibration
The application calculates the relationship between the camera view and projector output.

### Real-Time Self-Correction
The camera detects movement and automatically realigns the projection.

### Design Library
Users can select images, animations, videos, textures and colour themes.

### AI-Generated Designs
Users can describe a desired appearance, such as:
- Blue velvet sofa
- Marble table
- Animated aquarium wall
- Christmas light display

## Target Users
- Homeowners
- Interior designers
- Event planners
- Retail businesses
- Museums
- Schools
- Projection artists
- Restaurants and hotels

## Proposed Technology
- Python
- OpenCV
- NumPy
- PySide6
- SAM 2 or another segmentation model
- Unity or native mobile development in later versions

## Initial MVP
The first prototype will:
- Load an image
- Allow the user to select four points
- Apply perspective transformation
- Show the warped visual on a second display
- Output the visual through a connected projector

## Project Status
Planning and early prototyping.

## Disclaimer
This repository currently documents an experimental software concept. Features and technical approaches may change during development.
