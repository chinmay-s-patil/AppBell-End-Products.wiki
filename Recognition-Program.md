# Introduction

- The provided Python script serves as a FastAPI-based face recognition system that processes video uploads, extracts faces from video frames, and performs facial recognition using the VGG-Face model.
- The system utilizes the RetinaFace model for face extraction and the DeepFace library for facial recognition.
- Additionally, the script demonstrates multithreading for concurrent video frame processing and offers a simple cleanup mechanism.

# Example Usage

- Run the script to launch a FastAPI web service.
- Upload a video file using the provided API endpoint.
- The system will process the video, extract faces, and perform facial recognition.
- The results, including recognized IDs and counts, will be returned in a JSON response.

# Error Handling

- The script incorporates basic error handling mechanisms to catch and print exceptions during various operations.
- If an error occurs during face extraction or recognition, an error message will be displayed.

# Example

```python
if __name__ == "__main__":
    bid = input("Enter your Business ID: ")
    process_video(bid)
```

- The script is executed from the command line, prompting the user to enter a Business ID.
- The `process_video` function is then called, initiating the video processing, face extraction, and recognition.

# Notice

- Ensure that required external libraries, such as RetinaFace, FastAPI, DeepFace, and others, are installed in the Python environment.
- Adjust constants and parameters (e.g., `MODEL_NAME`, `DISTANCE_METRIC`, `DETECTOR_BACKEND`) based on specific requirements.
- The script creates temporary folders (`Video_Frames`, `Faces`, `Uploads`) during video processing. These folders are cleaned up after the operation.
- The uploaded video file is temporarily stored in the `Uploads` folder and is removed after processing.
- This script is a basic example and may need modifications for specific use cases or integration with other systems.