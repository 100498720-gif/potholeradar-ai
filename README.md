# PotholeRadar: Smart Road Maintenance

Final project for the Building AI course

## Summary
PotholeRadar is an AI-powered system designed to automatically detect, classify, and map road damage (like potholes and cracks) using video feeds from standard smartphones mounted on vehicle dashboards. This project is a Building AI course project that aims to optimize city maintenance budgets and improve driving safety.

## Background
Road maintenance is a persistent and expensive problem for municipalities worldwide. Delayed repairs lead to:
* Severe damage to citizen vehicles.
* Increased traffic accidents and reduced road safety.
* Exponentially higher repair costs when minor cracks grow into massive potholes.

My personal motivation comes from seeing my local community struggle with broken streets that take months to get fixed because city councils rely on manual, slow, and irregular reporting systems. Automating this process means fixing roads before they become dangerous.

## How is it used?
The solution is designed to be highly accessible:
1. **Data Collection:** Drivers (such as taxi fleets, public transit buses, or sanitation trucks) mount a smartphone on their windshield running the PotholeRadar app while doing their normal routes.
2. **Real-time Processing:** The app uses the phone's camera to scan the asphalt ahead, running a lightweight object detection model.
3. **Mapping:** When a pothole is detected, its GPS coordinates and severity level are sent to a centralized cloud database.
4. **Actionable Dashboard:** City maintenance crews access a live map prioritizing the most critical damages, helping them plan efficient repair routes.

<img src="https://upload.wikimedia.org/wikipedia/commons/d/d3/Pothole_on_a_road.jpg" width="400" alt="Example of road damage to detect">

## Data sources and AI methods
* **Data Sources:** * Initial training will use public open-source datasets like the *Global Road Damage Detection Challenge (GRDDC)* dataset.
  * Real-time GPS location telemetry using standard smartphone location APIs.
* **AI Techniques:**
  * **Convolutional Neural Networks (CNNs):** Specifically, object detection architectures like YOLO (You Only Look Once) to identify and draw bounding boxes around potholes in video frames.
  * **K-Nearest Neighbors (k-NN) / Clustering:** To aggregate multiple reports of the exact same pothole from different drivers into a single unique database entry, filtering out duplicate alerts.

## Challenges
* **Night and Weather Conditions:** The computer vision model might suffer from reduced accuracy during heavy rain, snow, or nighttime driving.
* **Privacy Considerations:** The system must actively blur out vehicle license plates and pedestrians' faces captured in the video stream to comply with privacy regulations (like GDPR).
* **Hardware Limitations:** Processing live video on older smartphone models might cause overheating or fast battery drainage.

## What next?
In the next phase, PotholeRadar could grow by:
* Partnering with local delivery companies or riding apps (like Uber) to turn hundreds of daily drivers into passive road inspectors.
* Integrating a predictive linear regression model to estimate how fast a detected crack will degrade into a severe pothole based on local weather forecasts and traffic density.
* Seeking collaboration with mobile developers and GIS (Geographic Information Systems) specialists to build a robust municipal dashboard.

## Acknowledgments
* Inspired by the open-source community working on the Global Road Damage Detection Challenge.
* Road damage sample image from [Wikimedia Commons](https://commons.wikimedia.org/).
