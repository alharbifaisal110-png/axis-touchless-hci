# AXIS: Universal Touchless Human-Computer Interaction

Control a Windows PC with hand gestures from a standard webcam.
Graduation project, University of Jeddah, College of Computer Science and Engineering, 2026.

## Gestures
Open palm: move cursor · Fist: click / drag · Index point: right click · Peace: scroll ·
Pinch: zoom · Thumbs up: switch window · OK sign: Enter

## How it works
OpenCV preprocessing, MediaPipe hand tracking, 28 geometric features, a hybrid of rules,
MediaPipe categories and an SVM, temporal confirmation and safety-controlled actions.

## Run
    pip install -r requirements.txt
    python main.py

Turn on ACTIONS only when you want gestures to control the mouse.
Emergency stop: move the physical mouse into a screen corner.

## Results reported in the project
- 61 automated tests passed
- SVM: 100% on 8 trained classes, 80% across 10 labels, on **synthetic data**; real-hand accuracy is not yet verified
- Mean SUS 60.2 from 30 participants (target was 70)

## Documents
See `docs/` for the final report and presentation.

## Author
Faisal Almohammadi. This was a five-member team project.
