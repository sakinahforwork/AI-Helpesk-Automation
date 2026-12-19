## Project Charter

### 1. Project Information

| Item              | Details                           |
| ----------------- | --------------------------------- |
| Project Name      | AI-Powered IT Helpdesk Automation |
| Project ID        | ITA-00                            |
| Project Developer | Missakinah                        |
| Version           | 1.0                               |
| Status            | Draft                             |

### 2. Project Background (Fake scenario)

   The IT department receives various technical support requests from employees, including network connectivity issues, hardware problems, software errors and user account issues.

   Currently, IT support technicians manually review, classify and prioritise these requests.

### 3. Business Problem

   Manual ticket processing can be time-consuming, increase administrative workload and cause delays in incident handling.

### 4. Project Objectives

* Automate initial IT support ticket classification.
* Generate AI-assisted troubleshooting recommendations.
* Suggest incident priorities.
* Store and manage ticket information.
* Reduce repetitive administrative tasks.
* Maintain human oversight of AI-generated decisions.

### 5. Project Scope

####  In Scope

* Python application development.
* REST API development and integration.
* AI-powered ticket classification.
* n8n workflow automation.
* SQLite database integration.
* Error handling and logging.
* Testing and technical documentation.

#### Out of Scope

* Production deployment.
* Automatic execution of troubleshooting commands.
* Automatic modification of employee devices.
* Processing real employee information.

### 6. Technology Stack

* Python
* FastAPI
* Ollama
* n8n
* SQLIte
* Postman
* Pytest
* Git and GitHub

### 7. Project Constraints

* Limited hardware resources.
* Approximately two hours of development time per session.
* Preference for free development tools.
* Local development environment.
* Synthetic support ticket data.

### 8. Project Risks

| Risk                        | Mitigation              |
| --------------------------- | ----------------------- |
| Incorrect AI classification | Human review            |
| AI service unavailable      | Manual fallback process |
| Invalid input               | Input validation        |
| Sensitive data exposure     | Use synthetic data      |
| Application errors          | Logging and testing     |

### 9. Success Criteria

* Successfully receive and store support tickets.
* Achieve at least 85% classification accuracy on a labelled evaluation dataset.
* Generate structured troubleshooting recommendations.
* Successfully execute the n8n automation workflow.
* Retain valid tickets during simulated AI failures.
* Pass all critical functional tests.
* Complete project documentation.

### 10. Project Deliverables

    * Project documentation.
    * Python application.
    * REST API.
    * AI integration module.
    * n8n Project documentation.
    * Python application.
    * REST API.
    * AI integration module.
    * n8n automation workflow.
    * SQLite database.
    * Test report.
    * Deployment guide.automation workflow.
    * SQLite database.
    * Test report.
    * Deployment guide.

### 11. Approval
