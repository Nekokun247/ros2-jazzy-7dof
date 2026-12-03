# robot7dof_description

Mo ta canh tay robot 7 DOF cho ROS2 Jazzy (chuyen tu SW2URDF).

| Thu muc | Noi dung |
| --- | --- |
| `urdf/robot7dof.urdf.xacro` | Mo ta robot: 7 khop quay + tay kep 2 ngon (left mimic right) |
| `meshes/visual/` | Mesh hien thi goc tu SolidWorks |
| `meshes/collision/` | Mesh va cham rut gon (<= 3000 tam giac; link1, link6 dung convex hull) |
| `launch/display.launch.py` | RViz2 + thanh truot khop |
| `config/joint_names.yaml` | Thu tu khop dung chung |

Chay: `ros2 launch robot7dof_description display.launch.py`

Kiem tra dong hoc: o tu the 0, `ros2 run tf2_ros tf2_echo base_link tool_link`
phai cho Translation [0.272, 0.000, 0.197].
