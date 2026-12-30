# 👥 HR Analytics Dashboard

## 📌 Project Overview
An end-to-end **HR Analytics** project built using **Excel**, **MySQL**, and **Power BI** to analyze employee demographics, attendance, performance reviews, compensation, and attrition trends across the organization.

> **Note:** This project uses a practice dataset that appears to be synthetic. The findings demonstrate the analytics workflow and do not describe any real company.

---

## 🎯 Business Objectives
- Analyze workforce composition by department, gender, age group, and designation
- Track employee attendance patterns and working-day rates
- Evaluate employee performance ratings across departments
- Analyze salary, bonus, and deduction trends
- Identify key drivers of employee attrition
- Rank employees by salary within and across departments
- Generate actionable HR insights to support retention and workforce planning

---

## 📊 Key Results

| Metric | Value | Notes |
|---|---:|---|
| **Total Employees** | `1,230` | Unique employee records |
| **Performance Reviews** | `2,200` | Average rating **2.46** (62.18% rated 1 or 2) |
| **Total Attrition** | `320` | **26.02%** attrition rate |
| **Attendance Rate** | `77.31%` | Present (`62.81%`) + Work From Home (`14.50%`) |

- **Attendance breakdown:** Absent **`12.78%`**, Half Day **`9.91%`**
- **Yearly attrition trend:** `36` (2023), `115` (2024), `108` (2025), `61` (2026)

---

## 🔍 Key Insights
- **Leadership & mid-level churn:** Exits are highest in the `40–49` (`85`), `30–39` (`83`), and `18–29` (`81`) age groups, led by **Directors (`44`)**, **Analysts (`36`)**, and **Associates (`36`)**.
- **2024–2025 attrition spike:** Yearly exits jumped from `36` (2023) to `115` (2024) and remained high at `108` (2025) before easing to `61` (2026).
- **Top exit drivers:** *Better Opportunity* (`83` | `25.94%`) and *Termination* (`49` | `15.31%`) account for over **41%** of total exits.
- **Skewed performance ratings:** **62.18%** of reviews fall in rating `1` (`513`) or `2` (`855`), keeping the average rating at **`2.46`**.
- **Attendance metric alignment:** `Present` + `Work From Home` aligns with the `77.31%` attendance rate, while `Half Day` (`9.91%`) weighting affects working-day averages depending on DAX rules.

---

## ✅ Actionable Recommendations
- **[HIGH] Retention & Stay Interviews:** Benchmark pay bands for Directors, Analysts, and Associates and run stay interviews to cut *Better Opportunity* exits.
- **[HIGH] Termination Audit:** Review the `49` termination cases by department and manager to separate performance issues from avoidable churn.
- **[MEDIUM] Rating & Policy Alignment:** Calibrate KPI rubrics where ratings 1–2 exceed `62%`, and standardize `Half Day` (`0.5` vs `1.0`) weighting across MySQL and Power BI DAX.

---

## 📈 Dashboard Pages (5 Pages)
The interactive Power BI dashboard is organized across **5 pages**:

1. **HR Overview** – Organization-wide KPIs and summary metrics
2. **Workforce & Employees** – Headcount by department, gender, age group, and designation
3. **Salary & Performance** – Department/designation pay spend and performance rating distribution
4. **Attendance & Attrition** – Exit drivers, age/year/designation attrition breakdowns, and attendance status splits
5. **Key Insights & Recommendations** – Executive summary and priority-tagged retention actions

---

## 🛠️ Tools & Technologies
- **Excel / CSV** – Data inspection, cleaning, and preprocessing
- **MySQL** – 50 SQL queries covering basics, joins, subqueries, aggregations, and window functions
- **Power BI Desktop** – Data modeling, relationships, DAX measures, slicers, and a 5-page dashboard

---

## 📂 Dataset (6 Tables)

| Table | Key Columns |
|---|---|
| `employees.csv` | `employee_id`, `employee_name`, `age`, `gender`, `department_id`, `Hire_Date`, `designation`, `city`, `Date_Of_Birth` |
| `departments.csv` | `department_id`, `department_name`, `floor_number` |
| `salary.csv` | `SALARY_ID`, `EMPLOYEE_ID`, `basic_salary`, `bonus`, `DEDUCTIONS`, `NET_SALARY`, `PAY_DATE` |
| `performance.csv` | `review_id`, `employee_id`, `rating`, `manager_name`, `feedback`, `Review_Date` |
| `attendance.csv` | `attendance_id`, `employee_id`, `date`, `status`, `check_in_time`, `check_out_time` |
| `attrition.csv` | `exit_id`, `employee_id`, `reason`, `exit_type`, `exit_date` |

---

## 🧮 SQL Analysis (`HR Analytics.sql`)
**50 queries** covering:
- Filtering, sorting, and `NULL` handling (`WHERE`, `BETWEEN`, `LIKE`, `CASE`)
- Aggregations & grouping (`COUNT`, `AVG`, `MIN`, `MAX`, `SUM`, `GROUP BY`, `HAVING`)
- Joins (`INNER JOIN`, `LEFT JOIN`, `RIGHT JOIN`, `UNION`, Self-Join)
- Subqueries & date functions (`YEAR()`, second-highest salary without `LIMIT`)
- Window functions (`RANK()`, `DENSE_RANK()`, `ROW_NUMBER()`, `LAG()`, `LEAD()`, running total, 3-record moving average)

---

## 📁 Project Files
- `employees.csv`
- `departments.csv`
- `attendance.csv`
- `performance.csv`
- `salary.csv`
- `attrition.csv`
- [`HR Analytics.sql`](./HR%20Analytics.sql)
- [`HR Analytics.pbix`](./HR%20Analytics.pbix)
- [📄 View HR Dashboard (PDF)](./HR%20Analytics%20Dashboard%20PDF.pdf)


## 🚀 How to Run
1. Create a MySQL database named `HR` and import the 6 CSV files using the table names listed above.
2. Run `USE HR;`, then execute the queries in `HR Analytics.sql`.
3. Open `HR Analytics.pbix` in Power BI Desktop and refresh the connection to your MySQL server.

---

## 👤 Author
**Ayush Kukreti**  
Data Analytics Portfolio | Excel • SQL • Power BI  
