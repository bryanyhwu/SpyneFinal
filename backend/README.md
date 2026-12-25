# SPYN · Pose analysis and feedback

[Project demo on Devpost](https://devpost.com/software/spyn) · PennApps XXVI · Four-person team · 36 hours

SPYN turns webcam video into feedback on posture and exercise form. This directory contains the Python scoring logic, a console demo, and the FastAPI service that supplies session data to the dashboard.

## How the scoring works

Bryan Wu reviewed studies on exercise form to decide which joint angles to measure, then designed a scoring formula for each exercise. The prototype uses different weights because the same measurement has a different role in each movement. For example, the squat rule puts the most weight on knee angle, while the push-up rule gives almost as much weight to body alignment as to elbow angle.

| Exercise | Baseline weights |
| --- | --- |
| Squat | Knee angle 45%, torso angle 30%, left–right symmetry 20%, depth 5% |
| Push-up | Elbow angle 40%, body alignment 35%, arm symmetry 20%, stability 5% |
| Biceps curl | Elbow angle at the top 30%, elbow angle at the bottom 20%, upper-arm movement 25%, range of motion 25% |

The percentages are heuristic weights chosen for the prototype. Accuracy would require a separate evaluation against labeled examples. The rules use individual frames, so camera angle and visibility can affect a score.

1. [fast_demo.py](fast_demo.py) reads the webcam and extracts MediaPipe pose landmarks for a manually selected action.
2. [pose_logic.py](pose_logic.py) uses landmark coordinates to calculate joint angles and apply the exercise rules. For a squat, the hip, knee, and ankle define the knee angle.
3. [api.py](api.py) aggregates scores, applies a 30-second cooldown to duplicate alerts, and writes session data to `metrics.json`.
4. [server.py](server.py) exposes the latest session through `GET /metrics`.

## Run the local demo

Use a desktop with a webcam and Python 3.12. The commands below are for macOS or Linux. This setup uses the legacy MediaPipe Solutions API and only the packages needed for local scoring and the metrics service.

```sh
git clone https://github.com/bryanyhwu/SpyneFinal.git
cd SpyneFinal/backend
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install "mediapipe==0.10.21" "opencv-contrib-python>=4.9,<4.12" "numpy>=1.26,<2" fastapi uvicorn requests python-dotenv
python fast_demo.py
```

Grant camera access if prompted. Focus the small **AR PT Coach** control window and read the scores in the terminal.

| Key | Action |
| --- | --- |
| `1` | Posture mode for sitting, standing, or desk posture |
| `2` | Exercise mode for squats, push-ups, or biceps curls |
| `j` / `k` | Previous or next action |
| `r` | Request a reset and confirm in the terminal |
| `q` / `Esc` | Quit |

### View the metrics

Open a second terminal in the same `SpyneFinal/backend` directory. The server reads the metrics file relative to its working directory.

```sh
source .venv/bin/activate
python -m uvicorn server:app --host 127.0.0.1 --port 8000
```

Visit [the status page](http://127.0.0.1:8000/) and [the latest session](http://127.0.0.1:8000/metrics). If the service reports that the file is missing, check that the camera demo is running and has written its first update.

### Optional integrations

The baseline runs without API keys. For the optional Cerebras feedback, Gemini summaries, and ElevenLabs speech integrations, see [.env.example](.env.example). The Gemini integration also requires the optional `google-generativeai` package. Keep credentials local and leave the keys unset for the offline scoring path. External integrations depend on provider access and model availability.

The service is intended for local use. Keep it bound to the loopback address. Session data may also be written to `/tmp/ar_pt_metrics.json`.
