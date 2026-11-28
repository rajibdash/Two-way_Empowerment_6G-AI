## Two-way Empowerment 6G<->AI
Study for both “AI for 6G” and “6G for AI”, 17 items considered and will be covered.

### Open challenges and research directions for "EMBODIED AI-NATIVE 6G NETWORKS"

> Why Embodied AI for 6G Wireless System Design?

As we know traditional AI-native networks aim to make the communication system itself more intelligent and robust through capabilities, 
i.e., learning-based channel estimation, adaptive beamforming, and traffic-aware scheduling. While these techniques improve network 
operation, they cannot make the network suitable for embodied AI. The key distinction is that **embodied AI** is not governed solely by 
_communication performance_, but also by the physical consequences of communication on perception, decision-making, and action. for 
example a low packet error rate does not guarantee stable robot control, and high throughput does not guarantee safe autonomous driving 
if perception updates arrive too late. 

In _embodied AI systems_, the communication failures and delays can directly propagate into _incorrect and unsafe physical behavior_.

Therefore, embodied AI 6G systems must jointly optimize communication, computation, and control within the PCA (Perceive Communication & Action) closed loop.
Today, sensing is added as well.

### Simulation, Benchmarking and Validation Gaps

The progress in embodied AI-native 6G is also hindered by the lack of realistic and unified evaluation environments.
Existing/legacy tools or alogorithms rarely combine wireless channel modeling, network protocols, physical dynamics, 
human interaction, and edge intelligence within a single experimental framework. As a result, simulation-to-real 
transfer remains weak, especially in rare and safety-critical operating conditions. In addition, there is still no 
widely accepted _benchmark suite_ that jointly evaluates task accuracy, communication reliability, latency, energy 
consumption, and safety-security. 

Today, this gap makes system-level comparisons difficult and slows down reproducible research. Thus, addressing it will 
require _unified digital twin-based platforms_, _cross-domain simulators_, and _evaluation metrics_ tailored to PCA-driven 
embodied systems.

> KDDI research assumptions for practical AI Development report is added in this repo for reference.
> AI Propagation Technology Powering the "RAN Digital Twin".


