Welcome to the AppBell-Setup-Photos-API wiki!

# Overview:

This FastAPI-based application provides a simple and extensible framework for real-time face recognition and representation using a webcam. It utilizes the RetinaFace library for face detection, the DeepFace library for face recognition, and supports parallel processing for efficient video handling.

# Setup and Requirements:
## Download and Install Dependencies:

* Make sure you have Python installed on your system.
* Install required Python packages using the following command:

```bash
pip install -r requirements.txt
```

## Download the Code:

```bash
git clone https://github.com/MurderousNinja/AppBell-Setup-Photos-API
cd AppBell-Setup-Photos-API
```

## Ngrok Authentication:

* Sign up on [ngrok](https://ngrok.com/) to obtain an authentication token.
* Replace the placeholder token in the code with your ngrok token:

```python
#Python
ngrok.set_auth_token("your_ngrok_token")
```

# Usage:

## 1. Run the FastAPI Application:

* Open a terminal and run the following command:

```bash
uvicorn SetupPhotos:app --reload
```

* The application will be accessible at http://127.0.0.1:8000/.

## 2. Access the Web Interface:

* Open a web browser and go to http://127.0.0.1:8000/.
* Enter a unique ID and your Business ID in the form and click "Let's start recording and processing!"
## 3. Webcam Recording and Processing:

* The application will initiate webcam recording and face processing.
* The progress can be monitored in the terminal.

## 4. Post-Processing Page:

* Once face representation is done, you will be redirected to http://127.0.0.1:8000/postfacerep.

# Endpoints:

## Home Page: /

* Provides an HTML form to initiate video processing.

## Processing Video: /processing_video

* Method: GET
* Parameters:
id: User ID (string)
bid: Business ID (string)
* Initiates webcam recording, face extraction, deep face representation, and redirects to the post-processing page.

## Post-Processing Page: /postfacerep

* Method: GET
* Displays a message indicating that face representation is complete.

# Example Usage:

## Run the Application:

```bash
uvicorn SetupPhotos:app --reload
```

## Access Web Interface:

* Open a browser and go to http://127.0.0.1:8000/.
* Enter a unique ID and your Business ID, then click "Let's start recording and processing!"

## Monitor Progress:

* Observe progress in the terminal as the application records video, extracts faces, and performs deep face representation.

## View Results:

* Once complete, you will be redirected to the post-processing page (http://127.0.0.1:8000/postfacerep).
* You can modify the code to customize the behavior or integrate it into your own projects.

# Notes:
* The application uses ngrok to create a public URL for the FastAPI application, making it accessible externally.
* Ensure that your system has a webcam connected and accessible by OpenCV.
* The application cleans up recorded and processed frames automatically after face representation.
* Adjust the FACE_THRESHOLD, FPS, CAMERA_INDEX, and other constants in the code as needed.