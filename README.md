# 07 · Robot Navigation with Navigation2 (TurtleBot3)

How Nav2 plans and executes motion in simulation, and how velocity limits and obstacle inflation change its behaviour.

## Status: in progress
Parts 1 to 9 are recorded. Part 10 (comparing a candidate configuration against the baseline) is **pending**: the candidate has not yet had a clean run, so no performance conclusion is claimed.

## Results so far
- Navigation and localisation were active, and costmaps appeared around the robot.
- Goal trials at the baseline settings: two clean runs (21 s and 36 s, no recoveries). Other runs were excluded because localisation drifted.
- Speed-only configuration (`max_velocity` 0.2): one usable run at about 0.076 m/s straight-line average.
- Inflation radius 0.2 and 0.5 reached the goal with 7 recoveries each. Inflation 0.8 aborted after 10 s, but that run also had the longest route, so inflation alone cannot be blamed.

## Main lesson
Most failures came from localisation rather than planning: stale shared-memory files, an uninitialised AMCL pose, and inconsistent terminal environments. Recoveries were a useful symptom of this.

## Pending work
- Run the candidate (`max_velocity` 0.5, `inflation_radius` 0.2) from the same start and goal as Baseline 4.
- Log path length and closest obstacle distance with `part10_measure.py`.
- Apply the decision rule: faster average speed, no collisions or aborts, and no more recoveries than the baseline.

## Files
| Path | Description |
|------|-------------|
| `report/lab-report.pdf` | Full report with parameter diffs and trial tables |
| `params/` | **Not included.** Add the parameter files you used (the original `nav2_params.yaml` and the modified copies) |

## Running it
```bash
source /opt/ros/jazzy/setup.bash
export ROS_LOCALHOST_ONLY=1
ros2 launch nav2_bringup tb3_simulation_launch.py headless:=False use_sim_time:=True
```

Parameters of interest in `nav2_params.yaml`: `inflation_radius` (local_costmap line 204, global_costmap line 261) and `max_velocity` (velocity_smoother line 365). Check the controller's own speed limit as well, since the velocity smoother ceiling was not the limit in the clean runs.
