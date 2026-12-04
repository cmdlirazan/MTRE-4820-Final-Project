# MTRE 4820 Comprehensive Project
**Student:** Christine Marie Lirazan  
**KSU ID:** 001098126  
**Environment:** WSL Ubuntu 20.04, Python 3.8.10

## 1. Package Contents

- `env_setup/`: Requirements, installation notes, and environment validation.
- `her_push/`: FetchPush HER-DDPG training code, trained model, logs, and plots.
- `her_hand_rotatez/`: Five-finger Shadow Hand training code, trained model, logs, and plots.
- `teleop/`: Five-finger and four-finger camera-based teleoperation scripts, calibration data, and model checkpoints.
- `hand_ablation/`: Four-finger environment, modified XML/assets, training code, checkpoints, logs, and plots.

## 2. Environment Setup

Activate the tested Python environment:

    source ~/MTRE4820_Comprehensive_Project/mtre4820_env/bin/activate

Configure MuJoCo:

    export MUJOCO_PY_MUJOCO_PATH="$HOME/.mujoco/mujoco210"
    export LD_LIBRARY_PATH="$MUJOCO_PY_MUJOCO_PATH/bin:/opt/ros/noetic/lib:/opt/ros/noetic/lib/x86_64-linux-gnu:${LD_LIBRARY_PATH:-}"

Validate the environments from the package root:

    cd ~/MTRE4820_Comprehensive_Project/submission_package
    python env_setup/validate_environment.py

See `env_setup/installation_notes.md` for tested versions and system requirements.

## 3. Training Commands

Run each command from its experiment folder.

**Task 2: FetchPush**

    cd her_push
    python train.py --env-name FetchPush-v1 --n-epochs 20 --n-cycles 10 --n-batches 10 --num-rollouts-per-mpi 2 --n-test-rollouts 10

**Task 3: Five-Finger Shadow Hand**

    cd ../her_hand_rotatez
    python train.py --env-name HandManipulateBlockRotateZ-v0 --n-epochs 400 --n-cycles 10 --n-batches 10 --num-rollouts-per-mpi 2 --n-test-rollouts 10

**Task 5: Four-Finger Shadow Hand**

    cd ../hand_ablation
    PYTHONPATH=hand_ablation:$PYTHONPATH python train_hand4.py --env-name HandManipulateBlockRotateZ4_Best-v0 --n-epochs 400 --n-cycles 10 --n-batches 10 --num-rollouts-per-mpi 2 --n-test-rollouts 10

Training again will overwrite or update files in the corresponding model and results directories. Existing trained checkpoints and logs are already included.

## 4. Teleoperation Demos

Connect the webcam to WSL and make sure it is available to OpenCV. From the `teleop/` folder, run:

    python testZ_cam.py

This starts the five-finger teleoperation demo.

    python testZ_cam4.py

This starts the four-finger teleoperation demo.

Both scripts use the included camera calibration file and trained model checkpoints.

## 5. Results and Plots

Training logs and plots are stored under each experiment's `results/` directory. To regenerate plots, run the corresponding plotting script from its experiment folder:

- FetchPush: `python plot_results.py`
- Five-finger: `python plot_rotatez.py`
- Four-finger: `python plot_rotatez4.py`

The four-finger folder contains both the final checkpoint (`model.pt`) and selected best checkpoint (`model_best.pt`). The teleoperation demo uses the selected best checkpoint.

## 6. Reproducibility Notes

The experiments were run with CPU-only PyTorch (`2.4.1+cpu`). The tested system used Open MPI 4.0.3 and MuJoCo 2.1.0 with `mujoco-py` 2.1.2.14. The MuJoCo runtime and system-level dependencies must be installed separately.

## 7. Submitted Task Evidence

- Task 1 environment setup screenshot: `env_setup/Lirazan_Task_1_Environment_Setup.png`
- Task 4 teleoperation demo: `teleop/demos/Lirazan_Task_4_Teleoperation.mp4`
- Task 5A four-finger ablation demo: `teleop/demos/Lirazan_Task_5A_Four_Finger.mp4`
- Task 5B five-finger comparison demo: `teleop/demos/Lirazan_Task_5B_Five_Finger.mp4`

## 8. Teleoperation Tracking Figures

- Task 4 clockwise tracking: `teleop/figures/Lirazan_Task_4_Clockwise_Tracking.png`
- Task 4 counterclockwise tracking: `teleop/figures/Lirazan_Task_4_Counterclockwise_Tracking.png`
- Task 5A four-finger target tracking: `teleop/figures/Lirazan_Task_5A_Four_Finger_Target_Tracking.png`
- Task 5B five-finger target tracking: `teleop/figures/Lirazan_Task_5B_Five_Finger_Target_Tracking.png`
