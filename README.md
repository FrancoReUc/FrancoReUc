# Franco Reque Ucancial · Robotics, simulation and control

I build robot systems that go from simulation to a running pipeline: learning, perception and control, mostly with ROS 2.

**Master's thesis:** dexterous grasping with a Schunk hand on a UR5e arm, trained with PPO in Isaac Lab.

**Tools:** Python · C++ · ROS 2 · Isaac Sim / Isaac Lab · MuJoCo · PyTorch · ONNX

[LinkedIn](https://www.linkedin.com/in/franco-reque-ucancial-85332816b)

## Projects

<table>
<tr>
<td colspan="2" valign="top">
<a href="https://github.com/FrancoReUc/humanoid-tote-carry-ros2"><img src="https://raw.githubusercontent.com/FrancoReUc/humanoid-tote-carry-ros2/HEAD/docs/carry_zigzag.gif" width="100%" alt="Humanoid carrying a tote through a warehouse"></a>
<br><b><a href="https://github.com/FrancoReUc/humanoid-tote-carry-ros2">Humanoid carrying a tote through a warehouse</a></b><br>
Unitree G1: NVIDIA SONIC walks, LiDAR and camera navigate, and a PPO correction helps with the load. With a 7 kg tote it reached the goal in 4 of 6 runs, against 0 of 6 without the correction. Isaac Lab, MuJoCo, ROS 2.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/FrancoReUc/ur5e-mujoco-dr-ros2"><img src="https://raw.githubusercontent.com/FrancoReUc/ur5e-mujoco-dr-ros2/HEAD/outputs/m4_rgbd_rollout.gif" width="100%" alt="UR5e pick-and-place from a camera"></a>
<br><b><a href="https://github.com/FrancoReUc/ur5e-mujoco-dr-ros2">UR5e pick-and-place from a camera</a></b><br>
PPO with domain randomization, RGB-D closed loop, ONNX, ROS 2. 92 % success in simulation (74 % with randomization and pushes).
</td>
<td width="50%" valign="top">
<a href="https://github.com/FrancoReUc/mobile-manipulator-wbc-cpp"><img src="https://raw.githubusercontent.com/FrancoReUc/mobile-manipulator-wbc-cpp/HEAD/outputs/wbc_demo.gif" width="100%" alt="Whole-body control with obstacle avoidance"></a>
<br><b><a href="https://github.com/FrancoReUc/mobile-manipulator-wbc-cpp">Whole-body control with obstacle avoidance</a></b><br>
C++20 QP torque controller for a 9-DoF mobile manipulator. Pinocchio, ProxQP, MuJoCo, ROS 2.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/FrancoReUc/industrial-6d-pose-ros2"><img src="https://raw.githubusercontent.com/FrancoReUc/industrial-6d-pose-ros2/HEAD/outputs/pose6d_demo.gif" width="100%" alt="6D pose of industrial parts"></a>
<br><b><a href="https://github.com/FrancoReUc/industrial-6d-pose-ros2">6D pose of industrial parts</a></b><br>
Detector plus CAD registration on RGB-D. 91.7 % ADD(-S) at 10 % on synthetic test scenes.
</td>
<td width="50%" valign="top">
<a href="https://github.com/FrancoReUc/stl-detector-studio"><img src="https://raw.githubusercontent.com/FrancoReUc/stl-detector-studio/HEAD/docs/studio_demo.gif" width="100%" alt="From an STL to a trained detector"></a>
<br><b><a href="https://github.com/FrancoReUc/stl-detector-studio">From an STL to a trained detector</a></b><br>
Upload a mesh, get a YOLO11 segmentation model trained on rendered images. No hand labelling.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/FrancoReUc/scan-to-cad-stock-recovery"><img src="https://raw.githubusercontent.com/FrancoReUc/scan-to-cad-stock-recovery/HEAD/docs/scan_to_cad.gif" width="100%" alt="Scan-to-CAD for worn parts"></a>
<br><b><a href="https://github.com/FrancoReUc/scan-to-cad-stock-recovery">Scan-to-CAD for worn parts</a></b><br>
Scan a worn part in Isaac Sim, align it to the CAD and check whether a new part fits in the remaining stock.
</td>
<td width="50%" valign="top">
<a href="https://github.com/FrancoReUc/mfgen"><img src="https://raw.githubusercontent.com/FrancoReUc/mfgen/HEAD/docs/mfgen.gif" width="100%" alt="Synthetic CAD dataset for machining features"></a>
<br><b><a href="https://github.com/FrancoReUc/mfgen">Synthetic CAD dataset for machining features</a></b><br>
STEP parts with exact per-face labels, 47 machining features, for GNN training.
</td>
</tr>
</table>

All results above come from simulation or synthetic data, not from real hardware.
