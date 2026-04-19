# Overview

FaceSort AI is a Flask-based web application that organizes images using face recognition. The system detects faces in uploaded images, compares them with previously stored identities, and suggests a matching label. Users can confirm or correct the prediction, allowing the system to improve over time.

This project demonstrates a human-in-the-loop approach to AI, where user feedback helps refine the recognition process and build a structured image dataset.

## Features

- User authentication (login and registration)
- Image upload through a web interface
- Face detection and recognition using embeddings
- User confirmation before storing images
- Automatic folder creation based on identities
- Incremental learning through user feedback

## Tech Stack

* Backend: Flask (Python)
* Face Recognition: face_recognition (dlib-based)
* Database: SQLite
* Frontend: HTML (basic templates)
* Libraries: OpenCV, NumPy

## Project Structure

``` 
face-app/
│── app.py
│── dataset/
│── static/
│    └── uploads/
│── templates/
│    ├── login.html
│    ├── register.html
│    ├── dashboard.html
│    ├── confirm.html
│── database.db
``` 

## How It Works

* User logs in or registers.
* User uploads an image.
* The system detects and encodes the face.
* It compares the face with stored identities.
* If a match is found, the system suggests a label.
* The user confirms or provides a new label.
* The image is stored in the appropriate folder.

## Limitations

* Works best with clear, front-facing images
* Accuracy may drop in low lighting or occlusions
* Currently supports one face per image

## Future Improvements

* Multi-face detection and tagging
* Search functionality by person name
* Sorting images by date and location metadata
* Improved UI with gallery view
* Model optimization for better accuracy
