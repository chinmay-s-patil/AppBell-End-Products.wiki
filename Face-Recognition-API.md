Welcome to the AppBell-Face-Recog-API wiki!

# Introduction
Welcome to the Face Recognition API documentation. This API allows you to process videos, extract faces, and perform face recognition using the VGG-Face model. Follow the guidelines below to integrate and use the API effectively.

## Base URL
The base URL for the API is [base_url].

##  Authentication
This API does not currently require authentication. Ensure that you have the necessary permissions to access the API endpoints.

#  Endpoints
1. Process Video

   - **Method**: POST
   - **URL**: /process_video

2. Request Parameters:

   - **bid (Body)**: Business ID (integer).
   - **video_file (File)**: Video file to be processed (multipart/form-data).

3. Response:

   The API will return a JSON response containing the following information:

   - **ids**: List of recognized identities.
   - **idds**: Detailed information about each identity.
   - **counts**: Count of occurrences for each identity.


4. Example:

    ```json
    {
            "ids": ["identity_1", "identity_2", ...],
            "idds": [["image_path_1", "identity_1"], ["image_path_2", "identity_2"], ...],
            "counts": {"identity_1": 3, "identity_2": 2, ...}
    }
    ```

# Example Usage
## Python Example using requests:

```python
import requests
from pathlib import Path

url = "[base_url]/process_video"
files = {"video_file": ("your_video.mp4", open("your_video.mp4", "rb"))}
data = {"bid": 123}

response = requests.post(url, files=files, data=data)

print(response.json())
```

## curl Example:
```bash
curl -X POST -F "video_file=@your_video.mp4" -F "bid=123" [base_url]/process_video
```

# Error Handling

If an error occurs during the processing, the API will return a JSON response with an "error" field describing the issue.

## Example:

```json
{
  "error": "Description of the error."
}
```

# Notice

* Change the [base_url] to the appropriate url.
* The API is as yet still running on the localhost on the laptop it is running on.