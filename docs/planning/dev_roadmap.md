# Horizon v0.1.0 Development Roadmap
This document is my development TODO list for Horizon v0.1.0. Normally this would be derived from a
requirements specification, but I don't think Horizon is ready for that level of sophistication yet. Maybe after v1.0.0

## Milestone 1 - Project Foundation
Establish the technical architecture, development environment, and project structure necessary to begin implementing Horizon v0.1.0.

### Tasks
- [X] __1.1__ Diagram the system's architecture
- [X] __1.2__ Configure the development environment
  - [X] __1.2.1__ Initialize the GitLab repo
  - [X] __1.2.2__ Define the project structure
  - [X] __1.2.3__ Identify the toolchain
  - [X] __1.2.4__ Configure the toolchain
- [X] __1.3__ Implement the application entry point
- [X] __1.4__ Document the development setup

### Definitions
- __1.1__ Identify the principal software components, their responsibilities, and how they interact.
- __1.2__ Set up the Git repo, the file structure, and the toolchain
  - __1.2.1__ Create the repository, establish the branching strategy, and configure basic version control conventions.
  - __1.2.2__ Establish the organization of the codebase, including packages, modules, configuration files, and tests.
  - __1.2.3__ Configure the tool chain, linter, formatter, type checker, dependency management, etc.
- __1.3__ Create the initial application entry points and verify that the application can start and initialize its principal components.
- __1.4__ Write instructions for installing dependencies, configuring the environment, running the application, and executing tests. Put this info in README.md

## Milestone 2 - Data Model
Design and implement the data model and database infrastructure necessary to represent, validate, and persist Horizon's core entities.

### Tasks
- [ ] __2.1__ Define Horizon v0.1.0's ontology / conceptual model
- [ ] __2.2__ Design the logical data model
- [ ] __2.3__ Define & document spatial & temporal data conventions
- [ ] __2.4__ Design the physical database schema 
- [ ] __2.5__ Implement database initialization
- [ ] __2.6__ Implement data access layer

### Definitions
- __2.1__ Identify the entities that will be represented within a Horizon world model.
- __2.2__ Define the entities, attributes, and relationships necessary to represent Horizon v0.1.0's core entities.
- __2.3__ Establish standards for representing geographic coordinates, spatial geometries, elevations, coordinate reference systems, and measurement units. Establish how timestamps, observation times, and temporal validity intervals will be represented.
- __2.4__ Translate the logical data model into database tables, columns, relationships, indexes, and integrity constraints.
- __2.5__ Develop the mechanisms necessary to initialize the database.
- __2.6__ Develop reusable operations for creating, retrieving, updating, and deleting records without requiring other application components to interact directly with the database.

### Readings
- Universal Data Modeling 

## Milestone 3 - Data Ingestion
Develop the mechanisms necessary to ingest and integrate heterogeneous geospatial datasets into Horizon's data model.

### Tasks
- [ ] __3.1__ Select initial data sources 
- [ ] __3.2__ Design the data ingestion component
  - [ ] __3.2.1__ Design transformation and normalization mechanisms
  - [ ] __3.2.2__ Design data validation mechanisms
  - [ ] __3.2.3__ Design source-specific ingestion adapters
- [ ] __3.3__ Implement data ingestion component

### Definitions
- __3.1__  Identify representative datasets covering multiple core entity categories and document their schemas, formats, geographic coverage, and update characteristics.
- __3.2__ Define the components, interfaces, and processing stages responsible for extracting, transforming, validating, and loading external data. 
  - __3.2.1__  Develop reusable mechanisms for mapping source-specific schemas into Horizon's common data model, including coordinate reference system conversions, measurement unit conversions, and spatial data normalization.
  - __3.2.2__ Develop mechanisms for validating incoming records, handling errors, tracking provenance, detecting duplicates, and ensuring repeatable ingestion operations.
  - __3.2.3__ Develop ingestion workflows for the selected datasets, using the shared ingestion framework to extract, transform, validate, and persist their contents.
- __3.3__ Implement the data ingestion component. 

### Readings
- Data Engineering Fundamentals ch. 7
  
## Milestone 4 - World Model Generation
Develop the functionality necessary to construct geographically bounded world models.

### Tasks
- [ ] __4.1__ Design the world model architecture
- [ ] __4.2__ Implement world model configuration
- [ ] __4.3__ Implement spatial data selection
- [ ] __4.4__ Implement world model assembly
- [ ] __4.5__ Implement world model persistence and retrieval

### Definitions
- __4.1__ Define the structure of world models and their relationship to integrated datasets.
- __4.2__ Develop mechanisms for defining the parameters necessary to generate a world model.
- __4.3__ Develop mechanisms for identifying and retrieving entities within a specified geographic extent, including entities whose geometries intersect the model's boundaries.
- __4.4__ Develop the functionality necessary to construct world models from selected entities, preserving their attributes, spatial properties, and relationships.
- __4.5__ Develop mechanisms for storing generated world models, maintaining their associations with constituent entities, and retrieving previously generated models.

## Milestone 5 - Programming Interface (Doubt)
Develop a documented programmatic interface that exposes Horizon's core capabilities to external software.

### Tasks
- [ ] __5.1__ Design the programmatic interface
- [ ] __5.2__ Implement world model interaction operations
- [ ] __5.3__ Implement request validation and error handling
- [ ] __5.4__ Document the programmatic interface

### Definitions
- __5.1__ Define the interface architecture, supported operations, request and response formats, and conventions for representing world models, entities, and spatial data.
- __5.2__ Expose functionality for querying world model contents, inspecting individual entities and their relationships, and creating, modifying, or deleting operational features.
- __5.3__ Establish consistent mechanisms for validating requests, reporting invalid inputs, and communicating operation failures to external clients.
- __5.4__ Produce interface documentation describing supported operations, data representations, parameters, responses, and example usage.

## Milestone 6 - Visualization
Develop a visualization application to visualize world models.

### Tasks
- [ ] __6.1__ Design the visualization engine
- [ ] __6.2__ Design the visualization GUI
- [ ] __6.3__ Implement the visualization engine
- [ ] __6.4__ Implement the visualization GUI

### Definitions
- __6.1__ Define the engine architecture, its principal components, and other relevant attributes. 
- __6.2__ Define the application layout, principal interface components, and user workflows.
- __6.3__ Implement the visualization engine.
- __6.4__ Implement the visualization GUI.

## Milestone 7 - Integration, Testing, & Release
Validate Horizon v0.1.0 as a complete, reliable, and reproducible standalone application. 

### Tasks
- [ ] __7.1__ Perform end-to-end integration testing
- [ ] __7.2__ Validate reliability and data integrity
- [ ] __7.3__ Evaluate and optimize performance
- [ ] __7.4__ Finalize application documentation
- [ ] __7.5__ Prepare and release Horizon v0.1

### Definitions
- __7.1__ Verify that Horizon's components operate together correctly, from data ingestion and world model generation through visualization.
- __7.2__ Test system behavior under invalid inputs, processing failures, and interrupted operations. Verify transactional integrity, persistence, and idempotency across principal operations.
- __7.3__ Assess ingestion, world model generation, querying, and visualization performance using representative datasets. Identify and resolve significant performance bottlenecks.
- __7.4__ Complete installation, configuration, usage, and interface documentation necessary for developers and users to operate Horizon independently.
- __7.5__ Establish a reproducible release process, prepare representative demonstration datasets, verify installation in a clean environment, and publish the initial version.
