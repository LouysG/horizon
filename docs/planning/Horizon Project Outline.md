# Horizon Project Outline

## Introduction
This document defines my vision for Horizon, the main features and big ideas I'd like it to incorporate, and a high-level roadmap for future development.

## Table of Contents
* [Introduction](#introduction)
* [Vision Statement](#vision-statement)
    * [Why It's Called Horizon](#why-its-called-horizon)
* [Axes of Improvement](#axes-of-improvement)
    * [Core Responsibilities](#core-responsibilities)
    * [Big Ideas](#big-ideas)
    * [Model Complexity](#model-complexity)
        * [Model Data Flows](#model-data-flows)
        * [World State Representation](#world-state-representation)
        * [Temporality](#temporality)
        * [Causality](#causality)
        * [Observability](#observability)
    * [Software Type](#software-type)
* [Roadmap](#roadmap)
    * [v1.0.0 Prototype](#v100-prototype)
    * [v2.0.0 AI Integration](#v200-ai-integration)
    * [v3.0.0 Platform Expansion](#v300-platform-expansion)
    * [v4.0.0 Distributed Operations](#v400-distributed-operations)
    * [v5.0.0 DDIL Operations](#v500-ddil-operations)
    * [v6.0.0 Ontological World Model](#v600-ontological-world-model)


## Vision Statement
Horizon is an autonomous world modeling engine that enables drones to create rich functional representations of their operating environment. 

The Horizon engine sits at the center of a larger ecosystem that enables users to view, analyze, modify, persist and perform simulations on the world models they create.

The Horizon engine and its accompanying ecosystem are intended to support autonomous drone operations by providing model-based AI agents with spatially accruate, mission relevant, and maybe even ontologically faithful world models for them to reason about.

In the short term, I am building Horizon as a portfolio project to learn more about drones, become a better engineer, and get a job. Success means designing, building, and deploying a solid prototype which represents a real step towards achieving my long terms goals for Horizon *and*, crucially, leveraging it to land my first real software engineering job. 

In the long term, In the long term, I would like Horizon to become a real product. Success will mean building a system that is (a) useful enough to be used, (b) valuable enough to be sold, and (c) which contains within it some contribution to the craft all my own.

### Why It's Called Horizon
I chose the name Horizon for two reasons:

1) The horizon is the place where the earth meets the sky. This project was initially concieved of with drones in mind. Unlike aircraft which operate in high-altitude airspace and can ignore underlying terrain or land vehicles which hug the surface and can ignore elevation, drones operate in low-altitude airspace and must take 3D obstacles such as buildings, vegetation, and the undulations of terrain into account. 
2) The horizon is the limit of a subject's perception of the world. A Horizon world model is meant to represent the drone's "own little world", the part of the uppercase "W" World it can see, interpreted in terms of its own understanding and objectives. 

## Axes of Improvement
There is a vast difference between Horizon v1.0, i.e. my portfolio project, and Horizon vX.0 which implements every last feature and idea I have for the wider Horizon ecosystem. 

This section defines several "Axes of Improvement". Each axis represents a dimension of Horizon that I can improve incrementally over time.

---

### Core Responsibilities
Horizon's core responsibilities are highest-level functional requirements. They specify what the Horizon ecosystem should be able to do. For the most part they revolve around the concept a Horizon world model. The system must be able to create and perform various operation its core data structure.

| Responsibility | Description |
| --- | --- |
| Model | Automatically generate and maintain a world model
| Simulate | Simulate change in the world model over time 
| Analyze | Derrive insights from the world model
| Visualize | Visualize the world model
| Modify | Perform CRUD operations on the model
| Persist | Store world models

Horizon v1.0 will take a stab at the "Model" and "Visualize" responsibilities, however, it will ignore the others. Progress along this axis means taking on more responsibilities.



---

### Big Ideas
I have several big ideas that I'd like to implement in Horizon. Many of them are too big! Nevertheless, here they are.

| Big Idea | Description |
| --- | --- |
| Autonomous Mapping | An AI agent builds a world map (mostly) from its own sensor data.
| Distributed World Modeling | A swarm of drones will collaborate to create a world model of their shared environment
| World Model Reconciliation | Two world models with conflicting observations will be merged to create a single world model
| DDIL Operations | A drone, or swarm of drone's will be able to generate a world model in a denied, degraded, intermitent, or low-latency (DDIL) environment.
| Digital Twin | A Horizon world model will not just be a digital shadow of a drone's operating environment, but a digital twin. That is, it will be both a represenation of, and an interface for that environment.
| Ontological World Model | A Horizon world model will, in some meangful sense, be an onotologically faithful representation of Reality. 
| Dynamic Ontology | Horizon's world model will not be populated by entites from a static data model. Rather, Horizon's data model will be learned over time through experience.

Horizon v1.0 will attempt to implement exactly none of these. Every one of my big ideas is incredibly ambitious, some of them are virtually impossible at my current skill level. No matter, progress along this access means implementing big ideas.

---

### Model Complexity
<span style="color: red;">**_(This section is subject to change)_**</span>

The Horizon ecosystem revolves around the concept of a world model. However world model can be more or less complex accross a number of dimensions. This section, attempts to identify those dimensions and craft a conceptual framework to guide the development of ever-better world models.

#### Model Data Flows
A model is a representation of something in the real world. A model's data flow describes the how information passes between a model and its physical counterpart.

| Data Flow | Description |
| --- | --- |
| Digital Model | After a digital model is created no information passes between a digital model and its physical counter part. If one changes, the other does not change to match it. 
| Digital Shadow | A digital shadow changes to match the state of its physical counterpart. Information flows from the real world to the digital shadow.
| Digital Twin | A digital twin is both a representation of and an interface for its physical counterpart. Information flows both from the real world to the digital twin and from the digital twin to the real world. How does the latter happen? Changes to the digital twin trigger actuators to alter the state of the real world to match the digital twin.

#### World State Representation
How is the state of the world represented? (_See AIMA p.58_)

| World State Representation | Description |
| --- | --- |
| Atomic | The state of the world is represented by an atomic value, a labeled "black box", that's defining property is simply being distinct from every other such possible value.
| Factored | The state of the world is represented by a fixed set of attributes, each of which has a range of possible values.
| Structured | The state of the world is represented by a set of objects and their relationships to one another. This is the principle behind first order logic and relational databases.
| Ontological | This representation is not in AIMA, it's my own invention. A structured representation is essentially a set of propositions about the world. An ontological representation is a "toy world" against which propositions can be evaluated. The key thing is that it faithfully models the structure of the world it represents.

#### Temporality
How does the model represent time? 

| Temporality | Description |
| --- | --- |
| Instant | The model represents the state of the world at an instant in time.
| Discrete | The model represents the state of the world over time and time is concieved of as a sequence of discrete moments.
| Continuous | The model represents the state of the world throughout the continuous flow of time.

#### Causality
How does the model represent causality?

| Causality | Description |
| --- | --- |
| No Causality | The world model has no notion of how the world changes from one state to the next. The state of the world is simply recorded or declared.
| Domain-Specific Rules | The world model contains a limited set of rules that describe how domain-specific entities change over time.
| Physics | A physics engine is used to calculate how the world changes over time.

#### Observability
How observable is the world?

| Observability | Description |
| --- | --- |
| Full Observability | The agent is fully aware of the state of the world.
| Partial Observability | The agent is partially aware of the state of the world.

---

### Software Type
There are multiple different types of software systems. I expect Horizon will evolve from just an engine to a platform over time. 

| Software Type | Description |
| --- | --- |
| Engine | An engine is a headless computational core of a larger software system. It generally handles complex domain logic, and is heavily optimized for that purpose. Engines generally do not have UIs.
| Application | A user facing software system designed to help users accomplish specific tasks or carry out specific workflows. Applications generally have UIs.
| Platform | While an application provides users with a pre-defined set of capabilities, a platform acts as a foundation upon which users can develop and operate their own capabilities. 

## Roadmap

<span style="color: red;">**_(This section is subject to change)_**</span>

Horizon will be developed over six versions. Each version represents a major change to Horizon's core responsibilities, the big ideas it implements, the complexity of its model, the architecture of the system as a whole or a combination thereof.

---

### v1.0.0 Prototype

| Category | Value |
| --- | --- |
| Software Type | Engine |
| Core Responsiblities | <ul><li>Model</li><li>Visualize</li></ul> |
| Big Ideas | N/A
| Model Complexity | TBD |

#### Notes
- Horizon v1.0.0 is my portfolio project.
- Horizon v1.0.0 is a lightweight mapping engine that enables drones to create a digital shadow of their environment.
    - It takes drone telemetry and publicly available data and outputs a digital shadow of the drone's environment in near-real time.
- Horizon v0.1.0 will be a digital shadow with a bare bones data model.
    - Minimal data model:
        - Drones
        - Terrain
        - Buildings
        - Some FAA Airspace restrictions / classifications
- Horizon v0.2.0 will contain a massively improved world model. What that exactly means depends on further research.
- Horizon v0.3.0 will tweak the system to work with real world drones.

---


### v2.0.0 AI Integration

| Category | Value |
| --- | --- |
| Software Type | Application |
| Core Responsiblities | <ul><li>Model</li><li>Visualize</li><li>Simulate</li><li>Modify</li></ul> |
| Big Ideas | <ul><li>Autonomous Mapping</li></ul> |
| Model Complexity | TBD |

#### Notes
- Horizon v2.0.0 implements Autonmous Mapping. The world modeling engine is completely rebuilt to rely primarily on drone sensor data.
- Horizon v2.0.0 implements the ability to run simulations on a world model.
    - This is intended to allow an AI agent to perform counterfactual reasoning.
- Horizon v2.0.0 transitions from just and engine to an applicaiton with an interface. 

---

### v3.0.0 Platform Expansion

| Category | Value |
| --- | --- |
| Software Type | Platform |
| Core Responsiblities | <ul><li>Model</li><li>Visualize</li><li>Simulate</li><li>Modify</li><li>Analyze</li><li>Persist</li></ul> |
| Big Ideas | <ul><li>Autonomous Mapping</li></ul> |
| Model Complexity | TBD |

#### Notes
- Horizon v3.0.0 transforms Horizon into a World Model platform by adding componenets to persist and analyze world models.
- The idea is that a world model is no longer a temporary artifact of a drone flight, but as persistent map.

---

### v4.0.0 Distributed Operations

| Category | Value |
| --- | --- |
| Software Type | Platform |
| Core Responsiblities | <ul><li>Model</li><li>Visualize</li><li>Simulate</li><li>Modify</li><li>Analyze</li><li>Persist</li></ul> |
| Big Ideas | <ul><li>Autonomous Mapping</li><li>Distributed World Modeling</li><li>World Model Reconciliation</li></ul> |
| Model Complexity | TBD |

#### Notes
- Horizon v4.0.0 scales from individual drones to swarms.
- Horizon v4.0.0 implements distributed world modeling where a swarm collaborates to build a single world model.
- Horizon v4.0.0 implements world model reconciliation. 
    - The ability to merge world models even if the underlying observations contradict one another.

---

### v5.0.0 DDIL Operations

| Category | Value |
| --- | --- |
| Software Type | Platform |
| Core Responsiblities | <ul><li>Model</li><li>Visualize</li><li>Simulate</li><li>Modify</li><li>Analyze</li><li>Persist</li></ul> |
| Big Ideas | <ul><li>Autonomous Mapping</li><li>Distributed World Modeling</li><li>World Model Reconciliation</li><li>DDIL Operations</li></ul> |
| Model Complexity | TBD |

#### Notes
- Horizon v5.0.0 enables drones to perform autonomous mapping operations in denied, degraded, intermittent, and/or low-latency environments.

---

### v6.0.0 Ontological World Model

| Category | Value |
| --- | --- |
| Software Type | Platform |
| Core Responsiblities | <ul><li>Model</li><li>Visualize</li><li>Simulate</li><li>Modify</li><li>Analyze</li><li>Persist</li></ul> |
| Big Ideas | <ul><li>Autonomous Mapping</li><li>Distributed World Modeling</li><li>World Model Reconciliation</li><li>DDIL Operations</li><li>Ontological World Model</li><li>Dynamic World Model</li></ul> |
| Model Complexity | TBD |

#### Notes
- Horizon v6.0.0 is where I finally give myself permission to write MAAI and attempt to implement it.
- Implement ontological world modeling and dynamic world models.
