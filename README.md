"""
ATTENTION TRACKER  //  real-time focus monitor (Python computer vision)

Watches you through the webcam and logs how long you actually look at the
screen. Great for study sessions: it builds a live FOCUS TIMELINE graph, a
focus score, streaks, distraction counts, and saves a CSV + PNG report.

How it decides what "focused" means (MediaPipe Face Mesh + iris tracking):
    - head yaw   (turned left / right)
    - head pitch (looking down at a phone / up)
    - eye gaze   (iris position inside the eye)
    - eye openness (eyes closed = DROWSY)
    - no face    (AWAY)
A short grace period stops quick glances and blinks from counting.

Install (same stack as your other CV projects):
    pip install opencv-python numpy mediapipe==0.10.11 protobuf==4.25.3

Run:
    python attention_tracker.py

Keys:
    C  re-calibrate (look at the screen normally for ~2 seconds)
    P  pause / resume          S  save CSV + PNG report now
    R  reset the session       A  alert sound on / off
    + / -  tolerance (more / less forgiving)
    [ / ]  window size         Q or ESC  quit (auto-saves)
"""