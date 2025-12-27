The proliferation of the Internet of Things (IoT) has transitioned from a futuristic concept to a
practical, everyday reality, fundamentally altering human interaction with physical
environments. This technological shift has catalyzed the rapid development and adoption of
smart home systems. In the contemporary market, commercial platforms such as Google
Home, Amazon Alexa, and Apple HomeKit have popularized the concept of home
automation, primarily focusing on convenience and voice-activated controls

However, despite their prevalence, many existing commercial systems and homes advertised
as "smart" often lack the comprehensive functionalities that users expect. These systems
frequently operate as closed ecosystems with limited capabilities, prioritizing user
convenience over holistic security, in-depth environmental monitoring, and intelligent,
proactive automation. A significant gap exists between systems that offer simple, commandbased automation and the growing need for integrated platforms that intelligently manage a
home's safety, security, and environment.

The challenge lies not only in connecting devices but in creating a cohesive system that can
sense, process, and act upon complex and critical information. Many platforms fail to
adequately address the fundamental security and safety concerns of homeowners, such as the
immediate detection of environmental threats like fire, flooding, or unauthorized intrusion.
Furthermore, while a system may alert a user to motion, it often lacks the intelligence to
differentiate a benign event (a resident returning home) from a genuine threat (an intruder).
This limitation places the burden of analysis and response entirely on the end-user.

This project, "A Smarthome System", is designed to address these limitations and bridge this
functional gap. The project proposes the design and development of a comprehensive, multifaceted smart home system that integrates environmental monitoring, advanced security, and
intelligent automation using IoT technologies.

    The core of the proposed system is architected around three essential, interconnected
    modules:
        1. An IoT Sensor Module responsible for real-time data acquisition from the home
        environment, utilizing a suite of sensors for heat, humidity, smoke, water, and images.
        2. A Cloud-Based Web Application serving as the central nervous system, responsible
        for receiving, processing, and storing the collected data, and presenting it to users.
        3. A Mobile Application designed to provide end-users with uninterrupted, remote
        monitoring capabilities and instant notifications.

A distinguishing feature of this project is the deep integration of artificial intelligence (AI) for
security analysis. The system will not merely report motion; it will actively process captured
image data to identify human movement, compare it against a database of known residents,
and intelligently identify unauthorized individuals entering the home. This moves the system
from a passive reporter to an active participant in home security.

This endeavor aligns with broader technological and societal goals, specifically contributing
to the UN Sustainable Development Goal 9: "Industry, Innovation, Technology, and
Infrastructure". By focusing on research and development in the increasingly vital fields of
IoT, AI, and data management, this project aims to enhance technological capabilities and
foster innovation.

# Project Objectives

To achieve the vision laid out in the introduction, the project is guided by one primary
goal, which is broken down into several specific, measurable sub-objectives.

## 1.1. Main Objective
The main objective of this project is to design and develop a robust, integrated smart
home system that monitors the indoor environment, ensures resident safety, and performs
intelligent automation using Internet of Things (IoT) technologies.
This system is intended to provide residents with peace of mind by enabling them to
monitor their homes remotely from anywhere and receive instantaneous notifications regarding
critical events such as fire, flooding, or burglary.
    
## 1.2. Sub-Objectives

To successfully realize the main objective, the project will focus on the following
four key sub-objectives:
    ● To Implement Comprehensive Monitoring: This involves the deployment of a
robust environmental sensing network. The system must collect and process real-time
data from a variety of sensors, including but not limited to temperature, humidity,
smoke, and water level detection. It must be capable of immediately and reliably
notifying users in the event of emergencies like fire or flooding.
    ● To Integrate Artificial Intelligence (AI) for Security: This objective focuses on
creating an intelligent security component. Upon the detection of human motion, the
system will automatically capture camera footage and utilize AI processing models to
analyze the visual data. The goal is to accurately distinguish between authorized
residents and unauthorized persons, thereby reducing false alarms and providing
actionable security alerts.
    ● To Ensure Seamless User Accessibility: This objective is to provide continuous and
intuitive remote access to the home's status. This will be achieved through the
development of two primary user interfaces: a comprehensive web application
(Module 2) for detailed data visualization and management, and a mobile application
(Module 3) for on-the-go monitoring and push notifications.
    ● To Enable Action-Based Automation: This objective aims to extend the system’s
functionality beyond passive monitoring into active home control. The system will be
designed to enable action-based automation, allowing it to control actuators (e.g.,
smart curtains, air conditioning) based on predefined thresholds or rules derived from
sensor data (e.g., adjusting curtains based on light intensity or activating AC based on
temperature).

# Scope

To ensure a clear focus and successful completion, the project's scope is defined in two parts:
the core functionalities required for project completion and the extended functionalities
identified as potential future work.
    
## 1.3. Core Functionality (Minimum Scope)

The successful completion of this project is contingent upon the stable and functional
implementation of its three core modules and the integrated AI feature.
    
### 1. The IoT Sensor Module (Module 1): This foundational module is responsible for all
data acquisition. The minimum scope includes the successful integration and operation
of sensors for temperature, humidity, smoke, water level , and motion (PIR) , as well as
a camera for visual data capture.

### 2. The Cloud-Based Web Application (Module 2): This module serves as the central
backend and data hub. It must be capable of receiving all data from the IoT module,
securely storing this data , and presenting both real-time and historical data to the user
via a web interface.

### 3. The Mobile Monitoring Application (Module 3): This module provides the primary
interface for end-user remote interaction. It must allow users to monitor their homes
from anywhere , visualize sensor data , and, most critically, receive instant push
notifications for emergency events.

### 4. AI-Based Recognition Feature: A non-negotiable component of the core scope is the
development and integration of a stable AI-based recognition feature. The system must
successfully execute the control flow of detecting motion, capturing an image, and
applying an AI model to classify the detected person as "authorized" or "unauthorized"

## 1.4. Extended Scope (Potential Future Work)

While the following features are central to the project's long-term vision, they are
considered outside the minimum scope required for the CENG 407 project. They represent
logical extensions and future work that can be built upon the core architecture.
    ● Seamless Integration of New Hardware: Designing the architecture to be fully
scalable, allowing for the easy integration of new, unplanned sensors (e.g., light
sensors, sound sensors) and actuators (e.g., relays, servo motors).
    ● Scenario-Based Automation Engine: Implementing an advanced, IFTTT-style (If
This, Then That) rule engine. This would allow users to create personalized
"scenarios" (e.g., "Away Mode," "Night Mode") and complex automation rules, such
as "IF (motion is detected) AND (AI detects unauthorized person) AND (Time is
Night) THEN (Turn on all lights) AND (Send high-priority alert)".
    ● Energy Consumption Monitoring: Integrating non-invasive current transformer
sensors (e.g., SCT-013) to monitor real-time power (W) and cumulative energy (kWh)
usage. This would provide users with actionable insights into energy inefficiency and
contribute directly to UN Sustainable Development Goals 7 and 9.
    ● Advanced AI Analysis: Expanding the AI module's capabilities beyond security to
include safety and wellness features. This could involve using pose estimation models
(like MediaPipe) for fall detection to ensure elderly safety or implementing a sound
classification model to detect specific abnormal sounds like glass breaking or a smoke
alarm.
