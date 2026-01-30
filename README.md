# LAB 2 – Monolithic Architecture (FastAPI)

## Aim
To understand monolithic architecture by building a single FastAPI application, observing monolithic failure, and analyzing performance bottlenecks using load testing and optimization.

---

## Theory
A monolithic architecture is a software design in which all components of an application—such as user interface, business logic, and database access—are combined into a single codebase and deployed as one unit.

In this lab, a fest management system was implemented as a monolithic FastAPI application. Since all routes run in the same process, a failure or inefficiency in one route affects the entire application. Load testing using Locust was used to identify bottlenecks and improve performance through optimization.

---

## Tools & Technologies Used
- Python
- FastAPI
- SQLite
- Locust (Load Testing)
- HTML (Jinja2 Templates)

---

## Project Structure
CC_LAB2/
├── checkout/
│ └── init.py
├── locust/
│ ├── events_locustfile.py
│ └── myevents_locustfile.py
├── templates/
│ ├── events.html
│ └── my_events.html
├── database.py
├── insert_events.py
├── main.py
├── requirements.txt
└── README.md

---

## Procedure
1. Created a Python virtual environment and installed dependencies.
2. Initialized the database using sample event data.
3. Ran the FastAPI monolithic application.
4. Demonstrated monolithic failure by triggering a crash in the checkout route.
5. Fixed the bug and restored application functionality.
6. Performed load testing using Locust on `/events` and `/my-events`.
7. Identified performance bottlenecks and optimized the code.
8. Compared performance before and after optimization.

---

## Optimization Explanation

### Route: `/events`

**What was the bottleneck?**  
The route contained an unnecessary computational loop that caused high CPU usage and increased response time.

**What change did you make?**  
The redundant loop was removed, leaving only the required database query and template rendering.

**Why did the performance improve?**  
Removing unnecessary computation reduced execution time per request, improving response time under load.

---

### Route: `/my-events`

**What was the bottleneck?**  
The route included a dummy loop that introduced artificial delay and increased response time.

**What change did you make?**  
The dummy loop was removed while retaining only essential database join queries and rendering logic.

**Why did the performance improve?**  
Eliminating CPU-intensive operations reduced processing time and improved overall performance.

---

## Screenshots
Screenshots SS1 to SS9 are included showing:
- Application setup
- Monolithic failure
- Bug fix
- Locust load testing before and after optimization

---

## Conclusion
This lab demonstrates that monolithic applications are simple to build but suffer from single point of failure and performance issues. Load testing and optimization showed how inefficient code in one route affects the entire system, highlighting the need for better architectural practices.

---

## Author
**Name:** Vishnu  
**SRN:** PES2UG23CS295 
