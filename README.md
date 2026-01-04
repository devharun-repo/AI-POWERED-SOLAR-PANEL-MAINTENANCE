# Solar Panel Image Classification Project

This project classifies images of solar panels using a deep learning model. It supports multiple input sources, including **Wyze Webcam**, **Mobile Camera**, and **Pushbullet Notifications** for detected issues.

## Features

- **Real-time image classification** from webcam and mobile
- **Pre-trained deep learning model** (`solar_panel_classifier.keras`)
- **Pushbullet notifications** for non-clean panel detections
- **Flexible and modular script structure**

## Installation & Setup

### 1. Create Folder and Activate Virtual Environment

```sh

python -m venv venv
source venv/bin/activate  # On macOS/Linux
venv\Scripts\activate  # On Windows
```

### 2. Install Dependencies

```sh
pip install -r requirements.txt
```

### 3. Configure Pushbullet (Optional)

- Get **Pushbullet API key** from [Pushbullet](https://www.pushbullet.com/)

## Usage

### Run Classification Scripts

#### **1. Wyze Webcam Classification**

```sh
python classify_wyze_webcam.py
```

#### **2. Mobile Camera Classification**

```sh
python classify_mobile.py
```

#### **3. Image Classification with Pushbullet Alerts**

```sh
python classify_images_pushbullet.py
```

## Model Details

- **Model File:** `solar_panel_classifier.keras`
- **Input Shape:** `(224, 224, 3)`
- **Classes:** `['Bird-drop', 'Clean', 'Dusty', 'Electrical-damage', 'Physical-Damage', 'Snow-Covered']`

## Notes

- Ensure all test images are placed in the `test_images/` directory.
- Pushbullet notifications will only trigger for **non-clean** classifications.
- Wyze and mobile camera scripts may require **additional setup** (IP configurations).

## License

MIT License. Free to use and modify.
