# CLAUDE.md

Guidance for working in this repository.

## What this is

HuNavSim (v2.0 branch of the code of "HuNavSim: A ROS 2 Human Navigation Simulator for
Benchmarking Human-Aware Robot Navigation", RA-L 2023). It is a **simulator-agnostic**
controller of simulated humans for ROS 2 Humble: a simulator wrapper (Gazebo Classic,
Gazebo Fortress, Webots, Isaac Sim; separate repositories) sends the state of the human
agents and of the robot to HuNavSim every step, HuNavSim moves the humans with the
Social Force Model (lightsfm) and per-agent behavior trees (BehaviorTree.CPP v4) that
implement the robot reactions of the paper (regular, impassive, surprised, scared,
curious, threatening), and the evaluator computes social-navigation metrics.

## Packages (colcon workspace layout; each top-level folder is a ROS 2 package)

- `hunav_msgs` - `Agent`, `Agents`, `AgentBehavior` messages; services `ComputeAgents`,
  `ComputeAgent`, `MoveAgent`, `ResetAgents`, `GetParameters`, `GetAgents`, `StartEvaluation`.
- `hunav_agent_manager` (C++) - two executables:
  - `hunav_loader`: reads the agents scenario YAML (node `hunav_loader` parameters:
    `yaml_base_name`, `simulator`, `global_goals.<id>.{x,y}`, `agents`, `<agent>.*`) and
    serves `/get_parameters`.
  - `hunav_agent_manager`: `BTnode` (`src/bt_node.cpp`) + `AgentManager`
    (`src/agent_manager.cpp`, SFM update and reactions) + BT nodes (`src/*_node.cpp`,
    `src/bt_functions.cpp`). Services `/compute_agents`, `/compute_agent`, `/move_agent`,
    `/reset_agents`; publishes `/human_states`, `/robot_states`, `/people`, `/sfm_forces`, TF.
    On the first `/compute_agents` call it loads one BT per agent from
    `<ws>/src/<wrapper pkg>/behavior_trees/<yaml_base_name>__agent_<id>_bt.xml`, where the
    wrapper package is chosen from the `simulator` parameter and located via the ament index
    (`share_to_src_path` maps `.../install/<pkg>/share/<pkg>` to `.../src/<pkg>`).
  - `behavior_trees/`: BT templates with a `{GOAL_SEQUENCE}` placeholder (filled by the RViz panel).
- `hunav_evaluator` (Python) - `hunav_evaluator_node`: records `/human_states` and
  `/robot_states` between `/hunav_start_recording` and `/hunav_stop_recording`, computes the
  metrics enabled in `config/metrics.yaml` (`hunav_metrics.py`) and appends them to
  `<result_path>/<result_file>.csv`, plus `_beh_<n>.csv` per behavior and `_steps_*.csv`.
- `hunav_rviz2_panel` (C++/Qt) - RViz2 panel to create agents/goals and BTs (GUI).
- `hunav_behavior_tree_generator` (Python) - LLM (OpenAI) based BT generator; depends on
  `hunav_gazebo_wrapper`.
- `hunav_sim` - metapackage.

## Dependencies

ROS 2 Humble, `behaviortree_cpp` (v4), `nav2_behavior_tree`, `people_msgs` (from
`wg-perception/people`, ros2 branch; not released for Humble), lightsfm headers in
`/usr/local/include/lightsfm`, Python numpy/pandas/matplotlib, `angles`, `tf_transformations`.

## Build

```bash
source /opt/ros/humble/setup.bash
colcon build --packages-skip hunav_behavior_tree_generator --parallel-workers 3
```

## Docker (replication add-on)

- `Dockerfile` (root): `ros:humble-ros-base`, installs the dependencies, lightsfm and
  people_msgs at pinned commits, builds every package except the BT generator, runs as
  user `hunav`. Default command: `docker/run_demo.sh`.
- `docker/demo/demo.launch.py`: `hunav_loader` + `hunav_agent_manager` + `hunav_evaluator_node`
  + `docker/demo/headless_sim.py`, a GUI-less stand-in for a simulator wrapper (2-D walled
  room with two tables, `closest_obs` filled per agent, a kinematic robot going from (0,-7)
  to (0,7), `/clock` published, real-time 10 Hz steps because the stateful BT nodes time
  their reactions with the wall clock). It starts/stops the evaluator and prints a per-agent
  summary, the metrics row and `[demo] RESULT: PASS|FAIL`.
- `docker/demo/scenario.yaml`: six agents, one per behavior; `docker/demo/behavior_trees/`:
  their BTs (`demo_agents__agent_<id>_bt.xml`, `BTRegularNav.xml`).
- `docker/hunav_env.sh`: sources the workspace and adds a marker-only ament prefix
  `hunav_gazebo_wrapper` whose `behavior_trees` is a symlink to `docker/demo/behavior_trees`.
- Results: `$HUNAV_RESULTS_DIR` (default: a fresh temporary directory).

```bash
docker build -t hunav_sim .
docker run --rm -e ROS_DOMAIN_ID=42 hunav_sim
```

## Gotchas

- The simple BT action `ScaredNav` reads a `safe_distance` port that is not in its registered
  port list, so it throws; use the stateful `AvoidRobot` node instead (as the v2.0 templates do).
- `SetGoal` appends goals; do not also send goals inside the `Agent` messages or they are duplicated.
- `hunav_evaluator` default `result_path` is a path inside a Gazebo container; always override it.
