# smabo

*English / [日本語](./README_jp.md)*

<p align="center">
  <img src="https://raw.githubusercontent.com/smabo-smartphone-robot/.github/main/profile/images/hero_en.webp" alt="smabo" width="300">
</p>

<h3 align="center">A palm-sized robot whose face and sensors are your own phone</h3>

<p align="center"><a href="https://smabo-smartphone-robot.github.io/en/">Website</a> ・ <a href="https://smabo-smartphone-robot.github.io/en/guides/startup/">Startup guide</a> ・ <a href="https://github.com/smabo-smartphone-robot/smabo-sim">Try it without a robot</a></p>

<p align="center">
  <img src="https://raw.githubusercontent.com/smabo-smartphone-robot/.github/main/profile/images/robots.jpg" alt="One smabo, many shapes: hands, neck, mobile robot, robot arm and navigation" width="880"><br>
  <b>One smabo, many shapes: hands, neck, mobile robot, robot arm and navigation</b>
</p>

<table>
  <tr>
    <td align="center" width="33%"><img src="https://raw.githubusercontent.com/smabo-smartphone-robot/.github/main/profile/images/assemble.gif" alt="Snaps together" width="230"><br><b>Snaps together</b><br>3D-printed parts, no tools</td>
    <td align="center" width="33%"><img src="https://raw.githubusercontent.com/smabo-smartphone-robot/.github/main/profile/images/face.gif" alt="Your phone is its face" width="230"><br><b>Your phone is its face</b><br>Expressions, gaze and speech</td>
    <td align="center" width="33%"><img src="https://raw.githubusercontent.com/smabo-smartphone-robot/.github/main/profile/images/follow.gif" alt="Sees and follows" width="230"><br><b>Sees and follows</b><br>Colors, faces, markers, QR codes</td>
  </tr>
  <tr>
    <td align="center" width="33%"><img src="https://raw.githubusercontent.com/smabo-smartphone-robot/.github/main/profile/images/arm.gif" alt="Moves an arm" width="230"><br><b>Moves an arm</b><br>From the browser, or planned by MoveIt 2</td>
    <td align="center" width="33%"><img src="https://raw.githubusercontent.com/smabo-smartphone-robot/.github/main/profile/images/nav.gif" alt="Drives itself" width="230"><br><b>Drives itself</b><br>Builds a map and goes to the goal</td>
    <td align="center" width="33%"><img src="https://raw.githubusercontent.com/smabo-smartphone-robot/.github/main/profile/images/hand.gif" alt="Waves its hands" width="230"><br><b>Waves its hands</b><br>Move them yourself, or leave it to smabo</td>
  </tr>
</table>

This organization manages the repositories for **smabo**, a robot that holds your smartphone.

smabo has the following features:
- Every part snaps together like blocks — no tools required to assemble or disassemble
- Use your own smartphone as the robot's sensors and face

Since it can be assembled without any tools, it's a great robot for beginners too!

For more details, see the [smabo introduction site](https://smabo-smartphone-robot.github.io).


# What smabo can do

| Feature | What it does | What you need |
|---|---|---|
| [Face and expressions](https://smabo-smartphone-robot.github.io/en/guides/smabo_face/) | The phone's screen becomes smabo's face; change its expression and gaze | smabo-app |
| [Audio processing](https://smabo-smartphone-robot.github.io/en/guides/audioproc/) | Talk to it after a wake word (speech recognition); make it say anything | smabo-app |
| [Image processing](https://smabo-smartphone-robot.github.io/en/guides/imgproc/) | Recognizes AR markers, colors, faces and QR codes with the camera, and follows them with its eyes, neck or wheels | smabo-app |
| Manual control | Drive with a joystick and move the servos from the browser | smabo-app + smabo-web + smabo-mcu |
| [Navigation](https://smabo-smartphone-robot.github.io/en/guides/nav/) | Builds a map with its LiDAR (SLAM) and drives itself to a goal | smabo-app + smabo-mcu + smabo-ros |
| [Motion planning](https://smabo-smartphone-robot.github.io/en/guides/plan/) | Plans and runs arm motions with MoveIt 2 | smabo-app + smabo-mcu + smabo-ros |

No robot yet? Try smabo-web and smabo-ros with [smabo-sim](https://github.com/smabo-smartphone-robot/smabo-sim) (the server: smabo-app, or smabo_server on a PC).

# How it fits together

```mermaid
flowchart LR
  subgraph phone["📱 phone"]
    app["📱 smabo-app<br/>face, sensors, speech, vision"]
    server["server :9090<br/>(inside the app)"]
  end
  web["🖥️ smabo-web<br/>browser"]
  mcu["🔌 smabo-mcu<br/>motors, servos, LiDAR"]
  ext["🤖 outside programs<br/>smabo-ros etc. (PC)"]
  app <-->|WebSocket| server
  web <-->|WebSocket| server
  mcu <-->|WebSocket| server
  ext <-->|WebSocket| server
  app -.->|"camera (WebRTC)"| web
```

smabo-app on the phone is the server: every device and program connects to the same address over the same Wi-Fi, and the server hands each message to whoever asked for it. Add smabo-ros only for navigation and motion planning (smabo-ros serves its own control screen).

# Repositories

The repositories related to smabo are as follows:
- [smabo-app](https://github.com/smabo-smartphone-robot/smabo-app)
    - The smartphone app
    - Uses the phone as the robot's sensors and face
    - The server smabo's components connect to; speech recognition, image processing and the conversation with an LLM
- [smabo-mcu](https://github.com/smabo-smartphone-robot/smabo-mcu)
    - Firmware for the microcontroller (ESP32 by default)
    - Controls the robot's actuators (motors, etc.)
- [smabo-ros](https://github.com/smabo-smartphone-robot/smabo-ros)
    - Connects to smabo-app's server and turns smabo's messages into ROS 2 communication (DDS)
    - Makes ROS's extensive libraries and tools (nav2, MoveIt, etc.) available to smabo (optional, not required)
- [smabo-web](https://github.com/smabo-smartphone-robot/smabo-web)
    - A browser-based auxiliary tool for changing smabo's settings, manual control, and visualizing sensor data
- [smabo-hardware](https://github.com/smabo-smartphone-robot/smabo-hardware)
    - Contains smabo's assembly instructions
    - Manages the STL and STEP files for each part
- [smabo-sim](https://github.com/smabo-smartphone-robot/smabo-sim)
    - A simulator that stands in for smabo-mcu and the phone (MuJoCo)
    - Try smabo-web and smabo-ros as they are, without the real robot
- [smabo-protocol](https://github.com/smabo-smartphone-robot/smabo-protocol)
    - The single source of the protocol between the repositories (topics and types)
    - Generates the definition files each repository uses
- [smabo-extension-template](https://github.com/smabo-smartphone-robot/smabo-extension-template)
    - A template for your own program that connects to smabo (Python, no ROS 2 needed)
    - With three examples: driving, adding a tool for the LLM, and replacing the speech recognition
- [smabo-smartphone-robot.github.io](https://github.com/smabo-smartphone-robot/smabo-smartphone-robot.github.io)
    - Manages the smabo site (overview, setup instructions, design docs, etc.)

# Getting started

1. Build smabo from 3D-printed parts with the assembly guides on the [smabo introduction site](https://smabo-smartphone-robot.github.io/en/) (part files in [smabo-hardware](https://github.com/smabo-smartphone-robot/smabo-hardware))
2. Start and connect smabo-app, smabo-web and smabo-mcu by following the [startup guide](https://smabo-smartphone-robot.github.io/en/guides/startup/)

# Contributing

Bug reports, ideas and pull requests are welcome. Open an issue in the repository concerned and follow its template.
See [CONTRIBUTING.md](https://github.com/smabo-smartphone-robot/.github/blob/main/CONTRIBUTING.md) for how to work across the repositories.

# License

All repositories are under the [MIT License](https://opensource.org/license/mit).
