# EX.NO.4 – GENERATING AND EVALUATING DIFFERENT PROMPT PATTERNS USING AI TOOLS

## DATE: 08.12.2026

## REGISTER NUMBER: 212224230271

## AIM

To write prompts for the following prompt types — Zero-shot Prompting, Few-shot Prompting, Chain of Thought, Persona Pattern, Reverse Prompting, Graph Prompting, and Active Prompting — compare their outputs using different AI tools, and evaluate their performance using an evaluation method such as a rubric.

## EXPLANATION

Prompt engineering is the process of designing effective instructions for Artificial Intelligence systems to generate accurate, relevant, and meaningful responses. Different prompt patterns help AI models perform tasks such as problem-solving, content generation, analysis, and decision-making.

This experiment uses a manufacturing automation scenario to demonstrate seven different prompt engineering patterns. The prompts are designed to generate solutions for improving production efficiency, reducing machinery downtime, monitoring equipment, and optimizing energy consumption using IoT devices and embedded controllers.

## 1. DEFINE THE SCENARIO AND USE CASE

**Scenario: Manufacturing Automation Using IoT**

The manufacturing industry is looking to reduce manual monitoring and increase efficiency through automation. The system will utilize IoT devices and embedded controllers to automate equipment, monitor performance, and enable predictive maintenance.

The goal is to streamline the production process, minimize downtime, and enhance energy efficiency.

**Target Audience:** Manufacturing companies, specifically in sectors like automotive, electronics, and food processing, where automation can significantly improve productivity.

### Main Objectives

1. Improve production efficiency by 30%.
2. Minimize machinery downtime with predictive maintenance.
3. Enable real-time monitoring and remote control of manufacturing systems.
4. Reduce energy consumption by optimizing processes.

---

## 2. IDENTIFY PROMPT PATTERNS FOR EACH DESIGN ASPECT

### 1. Zero-shot Prompting

**Definition:** Zero-shot prompting involves providing an instruction to an AI model without giving any examples. The model generates an answer based on its existing knowledge.

**Prompt Used:**

"Explain how IoT technology can improve manufacturing automation. Include its role in production monitoring, equipment performance, predictive maintenance, and energy management."

**Generated Output:**

IoT technology improves manufacturing automation by connecting machines, sensors, and controllers through a communication network. Sensors collect real-time information about machine temperature, vibration, pressure, and energy consumption. This information helps manufacturers monitor production activities and identify equipment problems. Predictive maintenance techniques analyze sensor data to identify possible machine failures before they occur. Remote monitoring allows operators to supervise equipment from different locations. IoT-based automation improves production efficiency, reduces unexpected downtime, and supports better energy management.

**Evaluation:**

Zero-shot prompting generates relevant information without requiring sample inputs. It is useful for obtaining general explanations and introductory knowledge. However, the output may not always follow a specific format or satisfy detailed requirements.

### 2. Few-shot Prompting

**Definition:** Few-shot prompting provides a small number of examples before asking the AI model to perform a similar task. It helps the model understand the expected output pattern.

**Prompt Used:**

"Identify manufacturing problems and suggest IoT-based solutions using the following examples.

Example 1:
Problem: Machine overheating.
Solution: Install temperature sensors to monitor heat levels and generate alerts.

Example 2:
Problem: Excessive energy consumption.
Solution: Use smart energy meters to monitor electricity usage and identify wastage.

Now provide three additional manufacturing problems and their IoT-based solutions."

**Generated Output:**

| Manufacturing Problem | IoT-Based Solution |
|---|---|
| Unexpected machine breakdown | Use vibration sensors to identify abnormal machine conditions. |
| Production delays | Install production monitoring sensors to track machine performance. |
| Poor product quality | Use connected inspection sensors to identify defects during production. |

**Evaluation:**

Few-shot prompting helps the AI model understand the expected response format through examples. It produces consistent and structured answers. However, the quality of the output depends on the relevance and accuracy of the examples provided.

### 3. Chain of Thought Prompting

**Definition:** Chain of Thought prompting encourages the AI model to solve a problem through an organized sequence of steps instead of providing only a final answer.

**Prompt Used:**

"A manufacturing company experiences frequent machine failures and production delays. Explain a structured approach to solve this problem using IoT technology.

Organize the solution into these stages:
1. Identify the problem.
2. Collect machine data.
3. Analyze equipment conditions.
4. Predict possible failures.
5. Recommend maintenance actions.
6. Explain the expected benefits."

**Generated Output:**

**Step 1 – Problem Identification:** Identify machines that frequently experience failures and cause production interruptions.

**Step 2 – Data Collection:** Install IoT sensors to collect temperature, vibration, pressure, and operating-time information.

**Step 3 – Data Analysis:** Analyze the collected information to identify unusual machine behavior.

**Step 4 – Failure Prediction:** Use predictive maintenance models to identify possible equipment failures.

**Step 5 – Maintenance Planning:** Schedule maintenance activities before serious machine failures occur.

**Step 6 – Expected Benefits:** Reduce unexpected downtime, improve equipment reliability, and increase production efficiency.

**Evaluation:**

Chain of Thought prompting organizes complex problems into smaller steps. It improves the clarity and logical presentation of solutions. It is useful for technical planning and problem-solving, although the response may be longer than a direct answer.

### 4. Persona Pattern

**Definition:** Persona prompting assigns a specific professional role or identity to the AI model so that it responds from a particular perspective.

**Prompt Used:**

"Act as an Industrial Automation Engineer with experience in IoT-based manufacturing systems.

Recommend a smart manufacturing solution for a company that wants to improve production efficiency, reduce machine downtime, and monitor energy consumption.

Include suitable IoT sensors, embedded controllers, monitoring methods, and expected benefits. Explain the solution in simple technical language."

**Generated Output:**

As an Industrial Automation Engineer, I recommend implementing an IoT-based smart manufacturing system.

- **IoT Sensors:** Temperature, vibration, pressure, and energy sensors can monitor machine conditions.
- **Embedded Controllers:** Microcontrollers and PLCs can collect sensor information and control connected equipment.
- **Real-Time Monitoring:** A centralized dashboard can display production information and machine status.
- **Predictive Maintenance:** Data analysis can identify unusual operating conditions and provide maintenance alerts.
- **Energy Management:** Smart meters can monitor electricity consumption and identify inefficient equipment.

This system can improve production visibility, reduce unexpected breakdowns, and support efficient manufacturing operations.

**Evaluation:**

Persona prompting produces responses based on a specified professional role. It makes the generated content more relevant to the intended audience and practical application. However, assigning a role does not guarantee professional-level accuracy.

### 5. Reverse Prompting

**Definition:** Reverse prompting involves providing a desired output or result and asking the AI model to identify, construct, or reconstruct the prompt that could generate that output.

**Prompt Used:**

"A manufacturing company wants an IoT-based monitoring system with temperature sensors, vibration sensors, predictive maintenance alerts, and a real-time dashboard.

The desired output should include:
- System architecture.
- Required hardware components.
- Software requirements.
- Working procedure.
- Expected advantages.

Generate a detailed prompt that could be given to an AI model to produce this complete manufacturing automation proposal."

**Generated Output:**

**Suggested Prompt:**

"Act as an IoT system designer. Develop a smart manufacturing monitoring system using temperature and vibration sensors, embedded controllers, and a real-time monitoring dashboard. Explain the system architecture, required hardware and software components, data collection process, predictive maintenance mechanism, implementation procedure, and expected benefits. Present the solution in a structured technical report suitable for manufacturing companies."

**Evaluation:**

Reverse prompting helps generate effective instructions from a predefined requirement or expected result. It is useful when users know what output they need but are unsure how to frame the prompt. However, the generated prompt may require refinement to include all project-specific requirements.

### 6. Graph Prompting

**Definition:** Graph prompting instructs the AI model to represent information using nodes and connections. It helps explain relationships between different components of a system.

**Prompt Used:**

"Create a structured graph representation of an IoT-based manufacturing automation system.

Include the following components as connected nodes:
- IoT Sensors
- Embedded Controllers
- Data Collection
- Cloud Platform
- Data Analysis
- Predictive Maintenance
- Monitoring Dashboard
- Machine Control

Show the flow of information between these components and explain their relationships."

**Generated Output:**

**Graph Representation:**

```text
             IoT Sensors
                  |
                  v
        Embedded Controllers
                  |
                  v
           Data Collection
                  |
                  v
           Cloud Platform
                  |
                  v
             Data Analysis
              /        \
             v          v
    Predictive       Monitoring
    Maintenance      Dashboard
             \          /
              v        v
              Machine Control
```

**Explanation:**

1. IoT sensors collect machine operating information.
2. Embedded controllers receive sensor readings and manage connected equipment.
3. Data collection transfers information to the processing platform.
4. The cloud platform stores and manages collected information.
5. Data analysis identifies unusual machine conditions.
6. Predictive maintenance generates alerts for possible equipment failures.
7. The monitoring dashboard displays machine performance.
8. Machine control supports automated operation based on authorized control instructions.

**Evaluation:**

Graph prompting represents complex systems through connected components. It improves understanding of information flow and relationships between system elements. However, complex systems may require additional diagrams or detailed explanations.

### 7. Active Prompting

**Definition:** Active prompting is an interactive approach in which the AI model asks relevant questions to collect missing information before generating a final response. It helps improve the relevance and completeness of the output.

**Prompt Used:**

"Help a manufacturing company design an IoT-based automation system.

Before suggesting a solution, ask relevant questions about:
- Type of manufacturing industry.
- Number of machines.
- Existing equipment and controllers.
- Required monitoring parameters.
- Available budget.
- Maintenance requirements.

After collecting the answers, recommend a suitable IoT automation system with hardware, software, monitoring methods, and expected benefits."

**Generated Output:**

**AI-Generated Clarification Questions:**

1. Which manufacturing sector does the company operate in?
2. How many machines need to be monitored?
3. Are PLCs or microcontrollers already installed?
4. Which parameters need monitoring, such as temperature, vibration, or pressure?
5. What is the approximate implementation budget?
6. Is predictive maintenance required for all machines or selected equipment?

**Sample Recommendation After Receiving Requirements:**

Based on the collected requirements, an IoT-based monitoring system can be implemented using industrial sensors, embedded controllers, and a centralized dashboard. Sensor data can be analyzed to identify abnormal operating conditions and generate maintenance alerts. Remote monitoring can improve equipment visibility, while energy monitoring can help reduce unnecessary power consumption.

**Evaluation:**

Active prompting helps gather missing information before generating a solution. It improves personalization and makes recommendations more relevant to specific requirements. However, it requires additional interaction and may take more time to complete.

---

## 3. COMPARISON OF PROMPT PATTERNS

| Prompt Pattern | Main Purpose | Output Characteristics | Limitation |
|---|---|---|---|
| Zero-shot | Generate answers without examples | Direct and general | Less control over output |
| Few-shot | Learn from provided examples | Consistent and structured | Depends on example quality |
| Chain of Thought | Organize problem-solving | Stepwise explanation | Can produce lengthy answers |
| Persona | Adopt a specified professional role | Role-oriented and relevant | Role does not guarantee accuracy |
| Reverse Prompting | Generate prompts from desired results | Reconstructed instructions | May need refinement |
| Graph Prompting | Show relationships between components | Visual and connected structure | Complex graphs may be difficult |
| Active Prompting | Collect missing information | Interactive and personalized | Requires multiple interactions |

## 4. EVALUATION USING RUBRIC METHOD

The seven prompt patterns are evaluated using four criteria. Each criterion is assigned a score from 1 to 5.

**Evaluation Scale:**

- 5 – Excellent
- 4 – Very Good
- 3 – Good
- 2 – Average
- 1 – Poor

| Prompt Pattern | Clarity | Accuracy | Structure | Usefulness | Total / 20 |
|---|---:|---:|---:|---:|---:|
| Zero-shot | 4 | 4 | 4 | 4 | 16 |
| Few-shot | 5 | 4 | 5 | 5 | 19 |
| Chain of Thought | 5 | 4 | 5 | 5 | 19 |
| Persona | 5 | 4 | 5 | 5 | 19 |
| Reverse Prompting | 4 | 4 | 4 | 4 | 16 |
| Graph Prompting | 4 | 4 | 5 | 5 | 18 |
| Active Prompting | 5 | 4 | 5 | 5 | 19 |

## 5. COMPARISON OF DIFFERENT AI TOOLS

The same manufacturing automation requirements can be tested using ChatGPT, Google Gemini, and Microsoft Copilot.

| AI Tool | Major Strength | Expected Output Quality | Limitation |
|---|---|---|---|
| ChatGPT | Detailed explanations and structured responses | Very Good | May require specific instructions for technical details |
| Google Gemini | Context understanding and organized explanations | Very Good | Output formatting may vary |
| Microsoft Copilot | Practical information and concise responses | Very Good | Complex technical outputs may need refinement |

**Note:** These are indicative comparison observations, not verified benchmark measurements. Actual platform ratings should be recorded after testing the same prompts in each AI tool.

## 6. OVERALL FINDINGS

1. Zero-shot prompting is useful for obtaining quick information without providing examples.
2. Few-shot prompting improves output consistency by demonstrating the expected response pattern.
3. Chain of Thought prompting helps organize complex manufacturing problems into logical stages.
4. Persona prompting generates responses according to a specified professional role.
5. Reverse prompting helps create suitable instructions from predefined output requirements.
6. Graph prompting explains the relationships and information flow between manufacturing components.
7. Active prompting improves the relevance of solutions by collecting additional information from users.

## RESULT

The experiment was successfully performed by designing and evaluating seven different prompt engineering patterns using the IoT-based manufacturing automation scenario.
The rubric-based evaluation demonstrated that each prompting technique has different strengths. Few-shot, Chain of Thought, Persona, and Active Prompting provided structured and relevant responses, while Graph Prompting helped represent system relationships effectively. Reverse Prompting was useful for constructing prompts from predefined requirements, and Zero-shot Prompting generated quick general explanations.
Thus, selecting an appropriate prompt pattern improves the clarity, relevance, organization, and usefulness of AI-generated solutions for real-world manufacturing automation applications.
