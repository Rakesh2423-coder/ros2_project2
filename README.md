# ROS 2 Listener-Talker Project

A simple ROS 2 Publisher-Subscriber (Talker-Listener) project developed in Python using **rclpy**. This project demonstrates the basic communication mechanism between ROS 2 nodes where a publisher sends messages to a topic and a subscriber receives them.

## 📌 Project Overview

This project contains two ROS 2 nodes:

- **Talker Node** – Publishes messages to the `chatter` topic every second.
- **Listener Node** – Subscribes to the `chatter` topic and displays the received messages in the terminal.

The project was developed and tested using **Oracle VM VirtualBox** with ROS 2 installed.

---

## 📁 Project Structure

```
listener_talker/
│
├── listener_talker/
│   ├── __init__.py
│   ├── talker.py
│   └── listener.py
│
├── resource/
│
├── package.xml
├── setup.py
├── setup.cfg
└── README.md
```

---

## 🚀 Technologies Used

- ROS 2
- Python 3
- rclpy
- std_msgs
- Oracle VM VirtualBox
- Ubuntu Linux

---

## 📤 Talker Node

The Talker node:

- Creates a publisher on the `chatter` topic.
- Publishes a `String` message every second.
- Sends messages in the format:

```
Hello ROS 2: 0
Hello ROS 2: 1
Hello ROS 2: 2
...
```

---

## 📥 Listener Node

The Listener node:

- Subscribes to the `chatter` topic.
- Receives published messages.
- Prints the received messages in the terminal.

Example output:

```
I heard: "Hello ROS 2: 0"
I heard: "Hello ROS 2: 1"
I heard: "Hello ROS 2: 2"
```

---

## ⚙️ Installation

### 1. Create a ROS 2 Workspace

```bash
mkdir -p ~/ros2_ws/src
cd ~/ros2_ws/src
```

### 2. Clone the Repository

```bash
git clone https://github.com/<your-username>/<repository-name>.git
```

Replace:

- `<your-username>` with your GitHub username
- `<repository-name>` with your repository name

---

### 3. Build the Package

```bash
cd ~/ros2_ws
colcon build
```

---

### 4. Source the Workspace

```bash
source install/setup.bash
```

---

## ▶️ Running the Project

Open **two terminals**.

### Terminal 1

```bash
source ~/ros2_ws/install/setup.bash
ros2 run listener_talker talker
```

Output:

```
Publishing: "Hello ROS 2: 0"
Publishing: "Hello ROS 2: 1"
Publishing: "Hello ROS 2: 2"
```

---

### Terminal 2

```bash
source ~/ros2_ws/install/setup.bash
ros2 run listener_talker listener
```

Output:

```
I heard: "Hello ROS 2: 0"
I heard: "Hello ROS 2: 1"
I heard: "Hello ROS 2: 2"
```

---

## 📚 ROS 2 Concepts Demonstrated

- ROS 2 Nodes
- Publisher
- Subscriber
- Topics
- Timers
- Message Passing
- `rclpy`
- `std_msgs/String`

---

## 📄 Package Configuration

The package uses the following console entry points in `setup.py`:

```python
entry_points={
    'console_scripts': [
        'talker = listener_talker.talker:main',
        'listener = listener_talker.listener:main',
    ],
}
```

---

## 🎯 Learning Objectives

This project helps understand:

- Creating ROS 2 packages in Python
- Writing publisher and subscriber nodes
- Topic-based communication
- Building packages using `colcon`
- Running ROS 2 nodes
- Organizing a Python ROS 2 package

---

## 🛠 Future Improvements

- Add custom ROS 2 messages
- Publish sensor data
- Add Quality of Service (QoS) settings
- Create launch files
- Add parameters
- Support multiple subscribers
- Add unit tests

---

## 👨‍💻 Author

**Maintainer:** bnmit

Email: rk2738151@gmail.com

---

## 📜 License

This project is intended for educational purposes.