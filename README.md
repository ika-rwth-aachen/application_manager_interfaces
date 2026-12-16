# Application Manager Interfaces

<p align="center">
  <a href="https://www.ros.org"><img src="https://img.shields.io/badge/ROS 2-humble | jazzy | kilted-22314e"/></a>
  <a href="https://github.com/ika-rwth-aachen/application_manager_interfaces/releases/latest"><img src="https://img.shields.io/github/v/release/ika-rwth-aachen/application_manager_interfaces"/></a>
  <a href="https://github.com/ika-rwth-aachen/application_manager_interfaces/blob/main/LICENSE"><img src="https://img.shields.io/github/license/ika-rwth-aachen/application_manager_interfaces"/></a>
  <a href="https://github.com/ika-rwth-aachen/application_manager_interfaces/actions/workflows/industrial_ci.yml"><img src="https://github.com/ika-rwth-aachen/application_manager_interfaces/actions/workflows/industrial_ci.yml/badge.svg"/></a>
</p>


This repository provides the ROS 2 action and message definitions of the *deployment requests* interpreted by the [application manager](https://github.com/ika-rwth-aachen/application_manager). The application manager deploys, reconfigures, and shuts down applications in a Kubernetes cluster on demand, e.g., an application providing a collective environment model for vehicles approaching an intersection. A client, e.g., the [event detector with operator action plugin](https://github.com/ika-rwth-aachen/event_detector_operator), describes the requested workload in a `DeploymentRequest` and sends it to the application manager via a [ROS 2 action](https://docs.ros.org/en/jazzy/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Actions/Understanding-ROS2-Actions.html).

> [!IMPORTANT]  
> This repository is open-sourced and maintained by the [**Institute for Automotive Engineering (ika) at RWTH Aachen University**](https://www.ika.rwth-aachen.de/).  
> **Advanced C-ITS Use Cases** are one of many research topics within our [*Vehicle Intelligence & Automated Driving*](https://www.ika.rwth-aachen.de/en/competences/fields-of-research/vehicle-intelligence-automated-driving.html) domain.  
> If you would like to learn more about how we can support your advanced driver assistance and automated driving efforts, feel free to reach out to us!  
> :email: ***opensource@ika.rwth-aachen.de***

## Repository Structure

```
application_manager_interfaces
└── application_manager_interfaces   # DeploymentRequest action, applications and connections to be deployed
```

## Packages

| Package | Purpose |
| --- | --- |
| [application_manager_interfaces](application_manager_interfaces/README.md) | `DeploymentRequest` action requesting the deployment or shutdown of applications (e.g., collective perception at a location) and connections (communication channels between nodes, e.g., via MQTT) in a Kubernetes cluster |

## Data Flow

```
client (e.g. event detector) ──► DeploymentRequest ──► application manager ──► Kubernetes cluster
                                  (ROS 2 action)                                ├─► Custom Resources (operated by custom operators)
                                                                                └─► Helm releases
```

## Installation

You can integrate the package into your existing ROS 2 workspace by cloning the repository, installing all dependencies using [*rosdep*](https://docs.ros.org/en/jazzy/Tutorials/Intermediate/Rosdep.html), and then building it from source.

```bash
# ROS workspace$
git clone https://github.com/ika-rwth-aachen/application_manager_interfaces.git src/application_manager_interfaces
rosdep install -r --ignore-src --from-paths src/application_manager_interfaces
colcon build --packages-up-to application_manager_interfaces --cmake-args -DCMAKE_BUILD_TYPE=Release
```

## Research Article

The application management framework, including the `DeploymentRequest`, is conceptualized in our associated research article. If you are using the interfaces for your own research, please consider citing it.

> **Application Management in C-ITS: Orchestrating Demand-Driven Deployments and Reconfigurations**  
> *([IEEE Xplore](https://ieeexplore.ieee.org/document/11423445), [arXiv](https://arxiv.org/abs/2509.18793))*  
>
> [Lukas Zanger](https://github.com/lukaszanger), [Bastian Lampe](https://github.com/bastilam), [Lennart Reiher](https://github.com/lreiher), [Lutz Eckstein](https://www.ika.rwth-aachen.de/en/institute/team/univ-prof-dr-ing-lutz-eckstein.html)  
> [Institute for Automotive Engineering (ika), RWTH Aachen University](https://www.ika.rwth-aachen.de/en/)
>
> <sup>*Abstract* – Vehicles are becoming increasingly automated and interconnected, enabling the formation of cooperative intelligent transport systems (C-ITS) and the use of offboard services. As a result, cloud-native techniques, such as microservices and container orchestration, play an increasingly important role in their operation. However, orchestrating applications in a large-scale C-ITS poses unique challenges due to the dynamic nature of the environment and the need for efficient resource utilization. In this paper, we present a demand-driven application management approach that leverages cloud-native techniques – specifically Kubernetes – to address these challenges. Taking into account the demands originating from different entities within the C-ITS, the approach enables the automation of processes, such as deployment, reconfiguration, update, upgrade, and scaling of microservices. Executing these processes on demand can, for example, reduce computing resource consumption and network traffic. A demand may include a request for provisioning an external supporting service, such as a collective environment model. The approach handles changing and new demands by dynamically reconciling them through our proposed application management framework built on Kubernetes and the Robot Operating System (ROS 2). We demonstrate the operation of our framework in the C-ITS use case of collective environment perception and make the source code of the prototypical framework publicly available at [github.com/ika-rwth-aachen/application_manager](https://github.com/ika-rwth-aachen/application_manager).</sup>

<details>
<summary>BibTeX</summary>

```bibtex
@INPROCEEDINGS{Zanger2025ApplicationManagementinCITS,
  author={Zanger, Lukas and Lampe, Bastian and Reiher, Lennart and Eckstein, Lutz},
  booktitle={2025 IEEE 28th International Conference on Intelligent Transportation Systems (ITSC)},
  title={Application Management in C-ITS: Orchestrating Demand-Driven Deployments and Reconfigurations},
  year={2025},
  pages={241-247},
  doi={10.1109/ITSC60802.2025.11423445}}
```
</details>

## Acknowledgements

Development and maintenance of this repository are supported by the following projects. We acknowledge the funding of the respective institutions.

| Project | Funding Institution | Grant Number |
| --- | --- | --- |
| [autotech.agil](https://www.autotechagil.de/) | 🇩🇪 Federal Ministry for Research, Technology and Space (BMFTR) | 01IS22088A |
| [iEXODDUS](https://iexoddus-project.eu/) | 🇪🇺 European Union | 101146091 |

<p>
  <img src="https://www.drought.uni-freiburg.de/stressres/images/bmftr-logo/image" height=70>
  <img src="https://ec.europa.eu/regional_policy/images/information-sources/logo-download-center/eu_funded_en.jpg" height=70>
</p>

<sup><sub>Funded by the European Union. Views and opinions expressed are however those of the author(s) only and do not necessarily reflect those of the European Union or the European Climate, Infrastructure and Environment Executive Agency (CINEA). Neither the European Union nor CINEA can be held responsible for them.</sub></sup>
