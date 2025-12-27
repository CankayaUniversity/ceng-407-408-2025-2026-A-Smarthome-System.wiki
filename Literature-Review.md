The smart home ecosystem has evolved from simple remote-controlled appliances to
integrated environments that use Internet of Things (IoT) architectures, edge gateways, and
artificial intelligence–based automation. Recent work often describes smart homes in layered
architectures such as perception, network, and application layers, where low-power wireless
protocols including Wi-Fi, Bluetooth Low Energy (BLE), and Zigbee/Thread connect sensors,
actuators, and controllers. Across the literature, the main research priorities are interoperability,
security and privacy, and intelligent, context-aware automation under resource constraints.

# Interoperability and Standardisation

The fragmentation of vendor ecosystems has made smart home deployment difficult,
leading to the development of unified standards such as the Matter specification by the
Connectivity Standards Alliance (CSA). Matter provides IP-based connectivity, standardised
device onboarding, and local multivendor control, enabling communication between different
classes of smart devices such as locks, sensors, appliances, and HVAC systems [3]. Industry
reports highlight Matter’s growing device support and improved developer workflows as
important drivers of adoption. However, in real homes, mixed ecosystems with both Mattercertified and legacy devices are still common, and architectural guidelines for bridging these
environments are still limited in the literature [3,4].

# Security and Privacy Considerations

Security is a central concern in smart home design, especially as the number of devices
and communication channels increases. Empirical studies on early platforms revealed
vulnerabilities such as overly permissive automation rules and weak onboarding procedures
that allowed unauthorised device control. More recent surveys extend the threat model to the
entire data lifecycle and analyse both technical exploits and privacy risks for users [1,4].
Proposed countermeasures include hardware roots of trust, mutual authentication, encrypted
communication, and capability isolation. The literature also stresses that usable security through
clear user interfaces is essential for widespread adoption.

# Edge-First Architecture and Resilience

Recent studies increasingly promote edge-first architectures to reduce dependence on
continuous cloud connectivity. Moving sensing, analytics, and decision-making from remote
clouds to local gateways reduces latency, improves privacy, and allows systems to continue
operating during internet outages [1,3]. In smart homes, edge hubs can run lightweight machine
learning models for occupant detection, anomaly recognition, and real-time automation, while
cloud services remain responsible for long-term analytics. This design is particularly important
for safety-critical tasks such as intrusion detection or fire alarms. However, maintaining secure
and scalable edge infrastructures under resource constraints remains a challenge [1,3].

# AI-Driven Automation and Activity Recognition

Machine learning enables advanced capabilities in smart homes, including human
activity recognition, predictive scheduling, and reinforcement learning–based optimisation of
HVAC and lighting systems. Deep learning models such as convolutional and recurrent neural
networks are widely used for these tasks [2,3]. Key challenges include dataset collection in real
homes, robustness against noisy sensor data, and efficient inference on edge devices. Several
studies also emphasise the importance of human-in-the-loop mechanisms to reduce false
positives and maintain user trust [2–4].

# Energy Optimisation and Sustainability

Smart home systems increasingly focus on sustainability through adaptive scheduling,
demand response, and predictive energy management. Review studies show that user
acceptance strongly depends on visible energy savings, simple override controls, and
integration with utility systems [3,4]. Edge-based controllers that work without constant cloud
access can further reduce bandwidth usage and improve resilience. Nevertheless, these
solutions require reliable context sensing and accurate prediction models.

# Human Factors, Usability and Adoption

Human factors play a crucial role in the adoption of smart home technologies. User
studies report gaps in security awareness, privacy understanding, and update practices. With
the growth of multimodal interfaces, recent research recommends transparent onboarding
mechanisms and configurable privacy dashboards to support user trust [2,4]. Although
standards such as Matter reduce vendor lock-in, mixed ecosystems can still introduce usability
challenges [3].

# Synthesis and Research Gaps

Although interoperability, security, edge computing, and AI-based automation are all
well studied individually, their joint evaluation in real-world deployments remains limited.
There is still a lack of open benchmarks for on-device AI in realistic smart home environments.
Moreover, long-term user trust in edge-based AI systems is not sufficiently explored in current
studies. This project aims to address these gaps by combining interoperable frameworks, secure
local analytics, and adaptive automation policies in a real-world smart home deployment [1–4].

# Conclusion

In summary, the literature highlights interoperability as a core enabler, security and
privacy as fundamental requirements, and intelligent automation as the main value proposition
for users. Effective smart home systems must integrate these three dimensions in a unified
architecture. Building on this perspective, the present study proposes an edge-centric, AIenabled smart home framework designed for real-world evaluation.
