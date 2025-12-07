---
id: ros2-fundamentals
title: ROS 2 Fundamentals
---

ROS 2 (Robot Operating System 2) is a flexible framework for writing robot software. It provides a collection of tools, libraries, and conventions that aim to simplify the task of creating complex and robust robot applications. ROS 2 is designed to be real-time capable, multi-robot friendly, and suitable for production environments.

### ROS 2 Architecture

ROS 2 is built around a distributed network of *nodes* that communicate with each other. Key architectural concepts include:

*   **Nodes:** These are individual executable processes that perform specific tasks (e.g., a camera driver node, a navigation node, a motor control node). Each node is responsible for a single module of functionality.
*   **Topics:** Nodes communicate by sending messages over named buses called topics. A node can *publish* messages to a topic, and other nodes can *subscribe* to that topic to receive the messages. This is a one-to-many communication pattern.
*   **Services:** Services enable a request-reply communication pattern between nodes. A *service client* sends a request to a *service server* and waits for a response. This is useful for tasks that require an immediate, one-time response.
*   **Actions:** Actions are similar to services but are designed for long-running tasks with periodic feedback. An *action client* sends a goal to an *action server*, which then provides continuous feedback on the progress of the task and eventually a result. This is ideal for tasks like moving a robot to a specific goal.
*   **Parameters:** Nodes can expose configurable values as parameters, allowing users or other nodes to modify their behavior at runtime.

### Basic ROS 2 Commands

Interacting with a ROS 2 system typically involves a set of command-line tools:

*   `ros2 run <package_name> <executable_name>`: Launches an executable from a ROS 2 package.
*   `ros2 topic list`: Lists all active topics.
*   `ros2 topic echo <topic_name>`: Displays messages being published on a specific topic.
*   `ros2 service list`: Lists all available services.
*   `ros2 service call <service_name> <service_type> <arguments>`: Calls a service with specified arguments.
*   `ros2 node list`: Lists all running nodes.

### Example: Inter-node Communication (Conceptual)

Imagine a simple robot with two nodes:

1.  **`camer-node`:** Publishes image data to a topic named `/robot/camer-images`.
2.  **`image_processing_node`:** Subscribes to `/robot/camer-images`, processes the images (e.g., detects objects), and then publishes the results to `/robot/detected_objects`.

This demonstrates how decoupled nodes can work together by communicating through topics, forming a modular and scalable robotics application.