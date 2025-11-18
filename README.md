# Abidi Pharma Database - Data Dictionary & Analytics

This repository contains a **mock database for the fictional pharmaceutical company Abidi Pharma**, which I personally created. The primary purpose is for **learning, data analysis, and dashboard creation**. The data is not real and is suitable for **practicing SQL, data analysis, and visualization using Power BI, Tableau, or Python**.

### Objectives:

* Understand the structure of a complete pharmaceutical database
* Learn the relationships between different tables
* Practice data analysis and creating management dashboards
* Generate performance and sales reports

### Content:

This data dictionary includes **17 main tables**, listing only **table names and columns** for clarity and compactness.

### Usage:

You can use this repository to:

* Explore table relationships and database schema
* Write SQL queries to retrieve, aggregate, and analyze data
* Build interactive dashboards to visualize metrics such as sales, inventory, clinical trials progress, and quality control
* Test data transformation, reporting, and predictive analytics workflows

This repository is ideal for students, analysts, and developers looking to **gain hands-on experience with a realistic pharmaceutical dataset** without the need for real sensitive data.

| Table                     | Columns                                                                                                                                                              |
| ------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| clinical_trials           | trial_id, trial_number, product_id, phase, start_date, end_date, status, number_of_patients, primary_endpoint, result_summary, sponsor                               |
| competitors               | competitor_id, company_name, country, market_share_percent, annual_revenue_eur, main_products, last_updated                                                          |
| departments               | id, subsidiary_id, name, description, manager_name, manager_experience_years                                                                                         |
| employees                 | employee_id, department_id, first_name, last_name, position, hire_date, termination_date, salary, phone, is_active, birth_date, department                           |
| distribution_cities       | city_id, city_name, region, is_active, coverage_type, pharmacies_count                                                                                               |
| inventory                 | inventory_id, material_id, po_number, receipt_batch_number, product_id, production_batch_number, quantity_available, location, last_updated                          |
| material_receipts         | receipt_id, po_number, material_id, received_qty, received_date, batch_number, status, qc_report, inspector_name                                                     |
| materials                 | material_id, material_code, material_name, unit, category, min_stock_level, description, supplier_country                                                            |
| orders                    | order_id, order_number, product_id, city_id, batch_number, order_qty, order_date, delivery_date, status, customer_name, customer_phone                               |
| pharmacovigilance_reports | report_id, report_number, product_id, batch_number, report_date, patient_age, patient_gender, adverse_effect, severity, reporter_type, city_id, action_taken, status |
| production_batches        | batch_id, product_id, batch_number, production_date, quantity_produced, expiry_date, status, line_number, supervisor_id, shift                                       |
| products                  | id, subsidiary_id, brand_name, generic_name, category, dosage_form, therapeutic_group, license_holder, description                                                   |
| purchase_orders           | po_id, po_number, supplier_id, material_id, order_qty, order_date, status, expected_date, total_amount                                                               |
| quality_control_tests     | test_id, batch_number, test_type, test_date, result, lower_limit, upper_limit, status, tester_id, equipment_used                                                     |
| sales_forecast_ai         | forecast_id, product_id, forecast_month, predicted_sales, confidence_lower, confidence_upper, actual_sales, model_version, forecast_date                             |
| subsidiaries              | id, name, full_name, established_year, description, activity_focus                                                                                                   |
| suppliers                 | supplier_id, supplier_name, country, contact_person, description, established_year, website                                                                          |
