# 1. Project Context

## 1.1. Company Overview

Novaris Industries is a French company operating in the industrial sector, specializing in the manufacturing of electromechanical components for national and international customers.

The manufacturing of these products relies on the procurement of essential components from numerous suppliers. These suppliers therefore play a strategic role in the company's operations, as production continuity and customer satisfaction directly depend on the availability and quality of the supplied components.

## 1.2. Current Business Environment

Novaris Industries has several departments, including procurement, logistics, production and data governance.
The company uses an Enterprise Resource Planning (ERP) system to centralize part of its operational data, including data related to its interactions with suppliers.
In addition to this ERP system, each department maintains its own tracking files related to its area of responsibility. Some of the data is manually entered, updated and consolidated by the relevant employees.

## 1.3. Project Background

During performance review and decision-making meetings, several inconsistencies have been identified in the results presented by the different departments, particularly discrepancies in Key Performance Indicators (KPIs).
Furthermore, the company faces challenges related to delivery delays, defective goods and non-compliance with certain contractual terms.
In this context, the project aims to improve supplier data reliability, standardize performance indicators and enhance supplier performance monitoring to support informed decision-making.

# 2. Business Problem Statement

The stakeholder interviews revealed several issues affecting supplier performance monitoring and data reliability.

## 2.1. Supplier Performance Issues

- Delivery delays and incomplete deliveries.
- Discrepancies between negotiated contractual terms and actual purchase orders.
- Poor quality of supplied components.
- Non-compliance with contractual obligations.
- Inconsistent performance indicators across departments, particularly the on-time delivery rate (87% reported by Procurement compared to 76% reported by Logistics).
- Difficulties in determining supplier responsibility for delivery delays and product defects.

## 2.2. Data Quality and Governance Issues

- Different KPI calculation methodologies across departments.
- Manual data entry and consolidation, increasing the risk of errors.
- Inconsistent application of data quality controls across data sources.
- Incomplete and outdated data dictionaries.
- Lack of standardized business definitions.
- Absence of a centralized system for monitoring and managing data quality anomalies.

These issues affect the reliability of supplier performance assessments and limit the company's ability to make informed business decisions.

# 3. Stakeholders

The project involves several departments that contribute to supplier management, operational performance and data governance within Novaris Industries.

| Stakeholder | Role | Responsibilities |
|---|---|---|
| Marc Laurent | Procurement Director | Strategic supplier management, supplier performance evaluation, contract renewal and decision-making. |
| Sophie Bernard | Purchasing Manager | Supplier relationship management, contract negotiation, purchase order management and delivery rescheduling. |
| Thomas Moreau | Logistics Manager | Inventory management, goods reception, quantity and quality verification, and delivery monitoring. |
| Julie Martin | Production Manager | Manufacturing of electromechanical components, detection and reporting of production non-conformities. |
| Nicolas Petit | Data Steward | Data quality monitoring, data documentation, definition of data quality rules and oversight of their implementation across departments. |
| Data Analyst : Diana PEMHA | Project Implementation | Business requirements analysis, data integration, data quality assessment, KPI definition and development of BI reports. |

# 4. Project Objectives

The main objective of this project is to develop a centralized Business Intelligence solution supporting supplier performance monitoring and data quality management.

## 4.1. Business Objectives

- Improve supplier performance visibility.
- Standardize performance indicators across departments.
- Support supplier evaluation and contract renewal decisions.
- Identify delivery, quality and contractual compliance issues.
- Improve the reliability of business decision-making.

## 4.2. Data Management Objectives

- Consolidate data from multiple sources.
- Identify and document data quality issues.
- Implement systematic data quality controls.
- Update the existing data dictionary.
- Establish standardized business definitions.
- Improve data traceability and accountability.

---

# 5. Available Data Sources

| Data source | Format | Responsible department |
|---|---|---|
| suppliers.csv | CSV | Procurement |
| contracts.csv | CSV | Procurement |
| purchase_orders.csv | CSV | Procurement |
| deliveries.csv | CSV | Logistics |
| production_nonconformities.csv | CSV | Production |
| purchase_rescheduling_log.xlsx | Excel | Procurement |

The available data sources contain supplier master data, contractual information, purchase orders, delivery records, production non-conformities and delivery rescheduling requests.

---

# 6. Functional Requirements

## 6.1. Supplier Performance Report

| ID | Functional requirement |
|---|---|
| FR01 | Monitor supplier delivery punctuality. |
| FR02 | Evaluate delivered quantities against ordered quantities. |
| FR03 | Identify partial and incomplete deliveries. |
| FR04 | Monitor supplier-related product quality issues. |
| FR05 | Evaluate compliance with contractual terms. |
| FR06 | Analyze delivery rescheduling requests and available responsibility information. |
| FR07 | Compare supplier performance across periods, countries and purchasing categories. |
| FR08 | Provide detailed analysis at supplier and purchase order levels. |

## 6.2. Data Quality Monitoring Report

| ID | Functional requirement |
|---|---|
| FR09 | Measure data quality compliance rates. |
| FR10 | Detect and quantify data quality anomalies. |
| FR11 | Monitor compliance with established data quality rules. |
| FR12 | Analyze anomalies by source, dimension and severity. |
| FR13 | Identify departments responsible for affected data. |
| FR14 | Provide record-level anomaly details. |
| FR15 | Compare data quality results against established thresholds. |

---

# 7. Project Scope and Limitations

## 7.1. In Scope

- Business requirements analysis.
- Business process modeling.
- Data integration into a centralized MySQL database.
- Data quality assessment and cleansing.
- Data dictionary development.
- Business rule and KPI documentation.
- Dimensional data modeling.
- Development of two Power BI reports.
- Technical and functional project documentation.

## 7.2. Limitations

- Delivery rescheduling records are not exhaustive.
- Historical delivery date changes are not systematically recorded.
- Some supplier responsibilities cannot be determined from the available data.
- Independent source documents are not available to fully assess data accuracy.
- Data entry timestamps are not available to fully measure data timeliness.
- Historical anomaly resolution records are unavailable.

## 7.3. Future Enhancements

- Implementation of a centralized anomaly management register.
- Monitoring of anomaly resolution times.
- Monitoring of recurring anomalies.
- Integration of independent delivery verification documents.
- Automated data quality alerts.
- Automated data refresh and monitoring.

---

# 8. Project Deliverables

- Business Requirements Document (BRD).
- BPMN business process diagrams.
- Centralized MySQL database.
- Data dictionary.
- Data quality rules catalogue.
- Data quality assessment and cleansing scripts.
- Business KPI catalogue.
- Supplier Performance Power BI Report.
- Data Quality Monitoring Power BI Report.
- GitHub project documentation.

