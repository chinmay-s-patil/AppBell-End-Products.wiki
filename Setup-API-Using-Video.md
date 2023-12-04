## Video Processing and Face Recognition Wiki

### Overview

This Python script demonstrates a video processing pipeline using FastAPI for web API, OpenCV for video processing, RetinaFace for face detection, and DeepFace for facial recognition. The script allows users to upload a video file, processes the video frames, extracts faces, and generates facial representations. The processed data is then stored in a pickle file for further use.

### Prerequisites

Before running the script, ensure you have the necessary dependencies installed. You can install them using the following:

```bash
pip install opencv-python numpy fastapi tqdm deepface pyngrok uvicorn retinaface
```

### Usage

1. **Run the Script:**
   - Execute the script by running the following command in your terminal:
     ```bash
     python script_name.py
     ```

2. **Upload Video File:**
   - Access the FastAPI application at the provided ngrok URL (e.g., http://127.0.0.1:8000/).
   - Use an API testing tool like [Swagger UI](http://127.0.0.1:8000/docs) or [ReDoc](http://127.0.0.1:8000/redoc).
   - Navigate to the `/processing_video` endpoint and upload an MP4 video file.

3. **Processing Steps:**
   - The script will record frames from the uploaded video and save them in the "Recorded" folder.
   - It will then use RetinaFace for face detection, extract faces, and save them in the "Processing" folder.
   - DeepFace is employed to generate facial representations, and these representations are stored in a pickle file in the "PKL" folder.

4. **Cleanup and Movement:**
   - The recorded and processed frames are moved and cleaned up.
   - The "Recorded" and "Processing" folders are cleared after the necessary data has been extracted.

### Configuration

- **Maximum Workers:** Adjust `FACE_MAX_WORKERS` and `PKL_MAX_WORKERS` for parallel processing.
- **Face Detection Threshold:** Set `FACE_THRESHOLD` for face detection confidence threshold.
- **Output Directories:** Customize folder names and paths for different stages of processing.

### Ngrok Setup

To expose your FastAPI application to the public, provide your Ngrok authentication token:

```python
ngrok.set_auth_token("YOUR_TOKEN_HERE")
```

### Constants and Folders

- **Folders:**
  - `RECORDED_FOLDER`: Folder for storing recorded video frames.
  - `FACE_FOLDER`: Folder for storing processed face images.
  - `PROCESSING_FOLDER`: Folder for temporarily storing processed images.
  - `PKL_FOLDER`: Folder for storing pickle files.
  - `UPLOADS_FOLDER`: Folder for uploading video files.

### Classes

1. **VideoManager:**
   - `generate_filename(count)`: Generates a filename for recorded frames.
   - `process_video(videoname)`: Processes a video file, extracts frames, and saves them to the "Recorded" folder.

2. **FaceExtractor:**
   - `process_frame(frame, id, bid)`: Processes a single frame using RetinaFace to extract faces.
   - `video_to_faces_parallel(frames, id)`: Processes video frames in parallel to extract faces.

3. **Cleanup:**
   - `clean()`: Cleans up the "Recorded" and "Processing" directories.
   - `move()`: Moves processed images from the "Processing" folder to the "Data" folder.

4. **Deep:**
   - `represent(img_path, model_name, ...)`: Extracts facial embeddings using DeepFace.
   - `Create_PKL(model_name, ...)`: Creates a pickle file with face representations from processed images.

### FastAPI Endpoint

- **Endpoint:** `/processing_video`
  - **Parameters:**
    - `id`: User ID.
    - `bid`: Business ID.
    - `video_file`: Uploaded video file (MP4 format).
  - **Functionality:**
    - Processes the uploaded video, extracts faces, generates facial representations, and stores them in a pickle file.

### Additional Notes

- **Progress Bar:** Utilizes `tqdm` for displaying progress bars during processing.
- **FastAPI and Ngrok:** FastAPI is used to create a web API, and Ngrok is used to expose the API to the public.

### Acknowledgments

- This script relies on the following libraries: OpenCV, NumPy, FastAPI, tqdm, DeepFace, RetinaFace, and pyngrok.

### License

This project is licensed under the [MIT License](LICENSE).

### Author

[Your Name]

Feel free to customize this wiki according to your specific use case and preferences.