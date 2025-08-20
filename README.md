# Corporate Offsite Planning Crew

This repository contains the configuration files for a CrewAI project designed to automate the initial planning stages of a corporate offsite event. Leveraging a team of specialized AI agents, this system streamlines the complex process of event management, from venue selection and logistics to program design and financial oversight.

---

## How It Works

The CrewAI system operates as a collaborative team, with each agent playing a crucial role in contributing to a comprehensive final report. The planning process is broken down into distinct, sequential stages:

### 1. Venue and Accommodation Research

* **Agent:** `HotelResearcher` 🏨
* **Task:** This agent is responsible for identifying suitable hotels within a specified proximity to a major city. It focuses on criteria such as a minimum star rating, capacity for a large group, and verified availability for a particular date range. The agent also provides estimated costs and assesses the hotel's suitability for a corporate offsite.
* **Output:** A structured report detailing potential hotel options, saved in the project's knowledge base.

### 2. Transportation Analysis

* **Agent:** `LogisticMaster` 🚆
* **Task:** Building upon the hotel options provided by the `HotelResearcher`, this agent thoroughly analyzes and proposes detailed public transportation solutions (e.g., train and bus routes) from a central urban location to each suggested venue. It evaluates factors like efficiency, travel time, and overall practicality for a large group of attendees.
* **Output:** A detailed report outlining the best transportation routes and considerations, saved in the project's knowledge base.

### 3. Program and Agenda Design

* **Agent:** `TeamBuildingManager` 🤸
* **Task:** This agent is tasked with designing a comprehensive program and agenda for the multi-day offsite event. This includes creating engaging team-building activities, planning evening entertainment, and suggesting outdoor trek options of varying difficulty levels for a group walk.
* **Output:** A detailed agenda specifying time slots, activity proposals, and any necessary setup, saved in the project's knowledge base.

### 4. Final Budget and Summary Report

* **Agent:** `BudgetAndAdminCoordinator` 💰
* **Task:** This agent acts as the central coordinator, gathering all compiled information from the previous stages—including estimated venue, accommodation, conference, transportation, and program costs. Its primary goal is to compile a preliminary overall budget for the entire offsite event and prepare a concise, actionable summary report for executive approval.
* **Output:** A comprehensive summary report that includes an itemized preliminary budget, a summary of recommended options with pros and cons, and key recommendations, structured for direct presentation to management.

---

## Getting Started

To run this CrewAI project, you will need to set up your Python environment and install the necessary dependencies. Refer to the CrewAI documentation for detailed instructions on configuring your agents and tasks.
