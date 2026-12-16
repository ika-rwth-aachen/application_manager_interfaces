# application_manager_interfaces

ROS 2 action and message definitions of the **deployment requests** interpreted by the [application manager](https://github.com/ika-rwth-aachen/application_manager). A client (e.g., the [event detector](https://github.com/ika-rwth-aachen/event_detector)) sends a `DeploymentRequest` as goal of a [ROS 2 action](https://docs.ros.org/en/jazzy/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Actions/Understanding-ROS2-Actions.html) to the application manager, which deploys, reconfigures, or shuts down the requested *applications* and *connections* in a Kubernetes cluster.

- [Message Overview](#message-overview)
- [Action DeploymentRequest](#action-deploymentrequest)
- [Messages](#messages)
  - [Application](#application)
  - [Application Types](#application-types)
  - [Connection](#connection)
  - [Topic](#topic)
- [Semantics](#semantics)
  - [Deployment and Shutdown](#deployment-and-shutdown)
  - [Shared and Dedicated Workloads](#shared-and-dedicated-workloads)
  - [Topics per Requester](#topics-per-requester)
- [Example](#example)
- [Adding a New Application Type](#adding-a-new-application-type)

## Message Overview

```
DeploymentRequest                        action sent to the application manager
├── Goal
│   ├── Application[] apps               applications to be deployed
│   │   ├── ApplicationHeader header     ID of the application and of the node running it
│   │   ├── uint8 type                   selects the application-specific field below
│   │   └── <Type>App <type>_app         application-specific data, e.g. CollectivePerceptionApp
│   │       └── Topic[] ...              input/output topics of the application
│   ├── Connection[] connections         topics to be bridged between nodes
│   ├── string id                        ID of the DeploymentRequest
│   └── bool shutdown                    deployment (false) or shutdown (true)
├── Result
│   └── string message
└── Feedback
    └── string message
```

| Message | Description |
| --- | --- |
| [`DeploymentRequest`](action/DeploymentRequest.action) | Action requesting the deployment or shutdown of applications and connections |
| [`Application`](msg/Application.msg) | One application: header, type, and application-specific data |
| [`ApplicationHeader`](msg/ApplicationHeader.msg) | ID of the application and of the node running it |
| [`Connection`](msg/Connection.msg) | Communication channel bridging topics from a source node to a target node (ROS, MQTT, Zenoh) |
| [`Topic`](msg/Topic.msg) | Name, publishing node, and type of a topic |
| [`Applications/*`](msg/Applications/) | Application-specific data, see [Application Types](#application-types) |

## Action DeploymentRequest

#### Goal
| Name | Type | Description |
| --- | --- | --- |
| `apps` | `Application[]` | Applications which are part of the requested workload |
| `connections` | `Connection[]` | Connections (communication channels) which are part of the requested workload |
| `id` | `string` | ID of the DeploymentRequest |
| `shutdown` | `bool` | Whether a shutdown is requested (if true, shutdown is requested; if false, deployment is requested) |

#### Result
| Name | Type | Description |
| --- | --- | --- |
| `message` | `string` | Result message informing whether the goal was successfully reached |

#### Feedback
| Name | Type | Description |
| --- | --- | --- |
| `message` | `string` | Feedback message with updates regarding the goal |

## Messages

### Application

| Name | Type | Description |
| --- | --- | --- |
| `header.id` | `string` | Unique identifier of the application |
| `header.node_id` | `string` | ID of the node running the application |
| `type` | `uint8` | Type of the application, see [Application Types](#application-types) |
| `<type>_app` | `<Type>App` | Application-specific data; only the field matching `type` is interpreted |

### Application Types

| Value | `type` | Field | Description |
| --- | --- | --- | --- |
| 0 | `TYPE_POSE_POINT_CLOUD_DB_RECORDING` | [`pose_point_cloud_db_recording_app`](msg/Applications/PosePointCloudDBRecordingApp.msg) | Records point clouds and poses into a database based on analysis rules, e.g., for collective learning |
| 1 | `TYPE_COLLECTIVE_PERCEPTION` | [`collective_perception_app`](msg/Applications/CollectivePerceptionApp.msg) | Detects objects in the point clouds of the requesters and of the stationary sensors at a location and fuses the object lists with the EgoData of the requesters |
| 2 | `TYPE_RITA_PERCEPTION_ON_DEMAND` | [`rita_perception_on_demand_app`](msg/Applications/RitaPerceptionOnDemandApp.msg) | Deploys point cloud object detection services on sRISU nodes |
| 3 | `TYPE_RITA_ROS_RECORDING_ON_DEMAND` | [`rita_ros_recording_on_demand_app`](msg/Applications/RitaROSrecordingOnDemandApp.msg) | Triggers ROS bag recordings of the event detector on sRISU nodes |
| 4 | `TYPE_COOPERATIVE_TRAJECTORY_PLANNING` | [`cooperative_trajectory_planning_app`](msg/Applications/CooperativeTrajectoryPlanningApp.msg) | Plans trajectories for the requesting vehicles based on their EgoData and routes; includes object detection on the point clouds of the stationary sensors at a location |
| 5 | `TYPE_ML_MODEL_UPGRADE` | [`ml_model_upgrade_app`](msg/Applications/MLModelUpgradeApp.msg) | Deploys, upgrades, and unloads the models of ML-based ITS services (e.g., point cloud object detection) from an MLflow model registry, using dynamic reconfiguration or shadow mode as upgrade strategy |
| 6 | `TYPE_COOPERATIVE_PERCEPTION_PLANNING` | [`cooperative_perception_planning_app`](msg/Applications/CooperativePerceptionPlanningApp.msg) | Fuses the object lists of the stationary sensors at a location with the CAMs and CPMs of the requesting vehicles and plans trajectories for them |

The fields of each application type are documented in its message file.

### Connection

| Name | Type | Description |
| --- | --- | --- |
| `id` | `string` | ID of the connection |
| `broker_node_id` | `string` | In case of brokered communication: ID of the node running the broker |
| `requester_ids` | `string[]` | IDs of the entities requesting the connection (e.g., approaching vehicles); see [Shared and Dedicated Workloads](#shared-and-dedicated-workloads) |
| `source_node_id` | `string` | ID of the source node |
| `source_topics` | `string[]` | Topics to be bridged from the source node; `source_topics[i]` is mapped to `target_topics[i]` |
| `target_node_id` | `string` | ID of the target node |
| `target_topics` | `string[]` | Topics to be bridged to the target node |
| `type` | `uint8` | Type of communication: `TYPE_ROS` (0), `TYPE_MQTT` (1), `TYPE_ZENOH` (2) |

### Topic

| Name | Type | Description |
| --- | --- | --- |
| `topic_name` | `string` | Name of the topic |
| `source_node_id` | `string` | ID of the node publishing the topic |
| `type` | `string` | Type of the topic (e.g., `perception_msgs__ObjectList`) |

## Semantics

### Deployment and Shutdown

- A `DeploymentRequest` with `shutdown = false` deploys the listed applications and connections, or reconfigures them if they are already deployed.
- To shut them down, send a `DeploymentRequest` with the **same `id`** and `shutdown = true`.

### Shared and Dedicated Workloads

Several entities (e.g., vehicles approaching an intersection) may request the same workload. The `requester_ids` define whether a workload is shared by its requesters or dedicated to one `DeploymentRequest`.

- **Applications per location:** `CollectivePerceptionApp`, `CooperativeTrajectoryPlanningApp`, and `CooperativePerceptionPlanningApp` run once per `location_id`. Each requester adds its own topics. The stationary sensors at the location (e.g., roadside units) are processed as long as at least one requester requests the application. A shutdown only withdraws the requests of the listed `requester_ids`.
- **Shared connections** (`requester_ids` set): the connection is kept as long as at least one requester requests it. A shutdown only withdraws the requests of the given requesters, i.e., it has to contain the connection with the same requester IDs. Use shared connections for applications shared by several requesters.
- **Dedicated connections** (`requester_ids` empty): the connection is removed with the shutdown of the `DeploymentRequest` (same `id`), which does not need to contain the connection.
- Do not use the same connection `id` both with and without `requester_ids`.

### Topics per Requester

In `CooperativeTrajectoryPlanningApp` and `CooperativePerceptionPlanningApp`, the topic arrays of the requesters are mapped to `requester_ids` by index, e.g., `input_cam_topics[i]` and `output_trajectory_topics[i]` belong to `requester_ids[i]`.

## Example

Deployment of the *Cooperative Perception and Planning* application at an intersection for the requesting vehicle `vehicle1`. The application runs on the edge server `srisu4` and fuses the object lists of the roadside units `srisu1` and `srisu4`. Two shared MQTT connections bridge the route of the vehicle to the edge server and the planned trajectory back. The action name is set by the parameter `deployment_action_name` of the application manager.

```bash
ros2 action send_goal /deployment_request application_manager_interfaces/action/DeploymentRequest "
id: intersection/cooperative-perception-planning
shutdown: false
apps:
  - header: {id: srisu4/intersection/cooperative_perception_planning, node_id: srisu4}
    type: 6  # TYPE_COOPERATIVE_PERCEPTION_PLANNING
    cooperative_perception_planning_app:
      location_id: intersection
      requester_ids: [vehicle1]
      input_cam_topics: [{topic_name: /vehicle1/cam, source_node_id: vehicle1, type: etsi_its_cam_msgs__CAM}]
      input_cpm_topics: [{topic_name: /vehicle1/cpm, source_node_id: vehicle1, type: etsi_its_cpm_ts_msgs__CollectivePerceptionMessage}]
      input_route_topics: [{topic_name: /vehicle1/route, source_node_id: vehicle1, type: route_planning_msgs__Route}]
      output_trajectory_topics: [{topic_name: /vehicle1/trajectory, source_node_id: srisu4, type: trajectory_planning_msgs__Trajectory}]
      location_object_list_topics:
        - {topic_name: /srisu1/perception/point_cloud_object_detection/object_list, source_node_id: srisu1, type: perception_msgs__ObjectList}
        - {topic_name: /srisu4/perception/point_cloud_object_detection/object_list, source_node_id: srisu4, type: perception_msgs__ObjectList}
connections:
  - {id: vehicle1/srisu4, type: 1, broker_node_id: srisu4, requester_ids: [vehicle1], source_node_id: vehicle1, target_node_id: srisu4, source_topics: [/vehicle1/route], target_topics: [/vehicle1/route]}
  - {id: srisu4/vehicle1, type: 1, broker_node_id: srisu4, requester_ids: [vehicle1], source_node_id: srisu4, target_node_id: vehicle1, source_topics: [/vehicle1/trajectory], target_topics: [/vehicle1/trajectory]}
"
```

The shutdown request has the same content with `shutdown: true`: it withdraws the requests of `vehicle1`, while the application keeps running for other requesters at the intersection.

## Adding a New Application Type

1. Add a message with the application-specific data to [`msg/Applications`](msg/Applications/) and to `msg_files` in the [`CMakeLists.txt`](CMakeLists.txt).
2. Add a `TYPE_*` constant and a field of the new message type to [`Application.msg`](msg/Application.msg).
3. Implement the application in the application manager.
