# Smart Rover Projects

## Project Overview
Welcome to the Smart Rover Projects wiki! These are the pre-uploaded coding projects provided on your Smart Rover's Smart Module. If your module is missing projects, please contact smartfactorybelievers@deloitte.com.

## Getting Started
### Introduction to Raspberry Pi
Inside your **Smart Module** is a **Raspberry Pi**. The Raspberry Pi is a fully functioning microcomputer that plugs into a monitor and
uses a standard **keyboard** and **mouse**. Like your computer, it runs on an operating system (OS) called the Raspberry Pi OS. It can
do everything your desktop computer can and can also interact with a variety of different products—including the Smart Rover. By
programming the Pi, we can enable the Rover and its components to do a variety of things.

![Smart Rover](https://example.com/smart_rover.jpg)

The Smart Module houses a Raspberry Pi 4. This Pi comes pre-configured with an SD card installed with the Raspberry Pi OS. **To use the**
**Raspberry Pi, you will need an external keyboard and monitor with USB connectors.**

**Connecting your keyboard, mouse, and monitor:** To get started, you will need to connect your keyboard and mouse USB connectors to
the two USB ports on the Pi (either port is fine). You will also need to connect the power cord to the Pi and to an outlet. Your monitor will be
connected to the Pi through the left-hand HDMI port. An optional second screen can be connected to the right-hand port.

The camera will be used in later projects, while the network, sound, and electrical components ports will not be used in this manual. The Pi
does not have a power switch; once the power port is connected, it will turn on. After a few moments, the Raspberry Pi OS desktop will appear.

When you start the Pi for the first time, the Welcome to Raspberry Pi application may pop up and guide you through setting up your country,
language, time zone, password, and wireless network. There may also be software updates to be installed.

### Downloading code from GitHub
1. Fork the repository by clicking the "Fork" button at the top right of the repository page.
2. Clone the forked repository by typing the following command into the terminal of your Raspbery Pi:
    ```
    git clone https://github.com/your-username/SmartRoverProjects.git
    ```
3. Navigate to the project directory:
    ```
    cd SmartRoverProjects
    ```
4. Install the dependencies:
    ```
    pip install -r requirements.txt
    ```

## Usage
### Running the Project
Your Raspberry Pi comes with a variety of programming applications, which you can access under **Programming** in the menu, and
click on **Thonny Python IDE**. IDE stands for Integrated Development Environment. IDE applications help us organize and manage
our programs.
When you load up Thonny, across the top bar there are icons to create a **New** program, as well as **Save, Load, Run, and Stop** icons.
Each project will be its own program, saved in its own file. In the middle of the page is the code editor, where you will write your code.
At the bottom is the **Shell**, where you will see outputs from your code.
Once Thonny is open, click **Load** in the top left to select a program from the Projects folder. Once you have loaded a program and are
ready to run it, click the green **Run** arrow button at the top. You’ll know your code was successfully loaded when it shows the **>>> %Run** command in the bottom in the **Shell** window. If you need to make changes to your code and want to run it again or run a different
script, press the red **Stop** button at top. It’s important to stop running your code before you attempt to run something else so the Pi
can reset itself.


## Contributing
We welcome contributions! Please follow our [contributing guidelines](link to contributing guidelines) to get started.

## Contact
For any questions or issues, please contact us at smartfactorybelievers@deloitte.com