h3. Sending Reposition Commands

h4. Action Interface

The state machine communicates with the reposition planner over an action interface defined by the RepositionBaseCommand action specification in rcta_msgs.

h4. GraspingCommandPanel

TODO

h4. Visualizations

* base_probable_candidates - 3d visualization of all candidates returned by the reposition planner
* candidate_footprints - 2d visualization of all candidates returned by the reposition planner
* footprint_polygon_collisions - 2d visualization of candidates rejected due to definite collision with the environment
* base_pose_candidate - visualization of the current selected base pose candidate returned by the reposition planner. This one actually comes from the GraspingCommandPanel.
* base_candidates_seen                  - visualizations related to the exhaustive search performed when the robot cannot be positioned on the left side of the gascan
* candidate_arm_collisions              - visualizations related to the exhaustive search performed when the robot cannot be positioned on the left side of the gascan
* grasp_candidates_checkIKPLAN          - visualizations related to the exhaustive search performed when the robot cannot be positioned on the left side of the gascan
* grasp_candidates_checkIKPLAN_filtered - visualizations related to the exhaustive search performed when the robot cannot be positioned on the left side of the gascan

h4. Troubleshooting

TODO
