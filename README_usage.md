# Running Instructions

## Environment Setup

```bash
# Create and activate Python virtual environment
uv venv --python=python3.12
source .venv/bin/activate

# Install dependencies
uv sync
```

## Running Inference

To run inference on test set with a specific model:
```bash
python src/inference.py --model imu --split-set test
```

Options:
- `--model`: Model to use (baseline, imu)
- `--split-set`: Data split to process (train, val, test)
- `--flight`: Optional, process specific flight only
- `--recalibrate`: For IMU model, force recalibration

## Running the Visualization App

```bash
python app.py
```

Options:
- `--port 7860`: Change port (default: 7860)
- `--share`: Create public shareable link
- `--server-name`: Server name (default: 127.0.0.1, use 0.0.0.0 for external access)

The app provides:
- Side-by-side comparison of raw and stabilized frames
- Model selection for comparison
- Frame-by-frame navigation
- Video playback with adjustable FPS
- Evaluation metrics display
- IMU recalibration button

## Running Evaluation

To evaluate a model on test set:
```bash
python src/evaluate.py --model imu
```

For baseline raw video metrics:
```bash
python src/evaluate.py --model original --split-set test
```

The evaluation computes:
- Inter-frame difference improvement
- Optical flow magnitude improvement
- PSNR (Peak Signal-to-Noise Ratio)
- Frame sharpness
- Cropping ratio
- Per-flight and aggregate metrics

Results are saved to:
- `output/<model>/evaluation_results.json`
- Raw video metrics: `output/original_metrics.json`