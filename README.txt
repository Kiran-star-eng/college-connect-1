COLLEGE CONNECT — JAIN COLLEGE PROJECT WEBSITE
================================================

This is a responsive browser-based FRONT-END DEMONSTRATION of the project
“Building a Versatile System for Multifaceted Query Handling”. It preserves
the report's main concepts: NLU-style intent routing, information retrieval,
a structured knowledge base, dialogue context, peer enquiry discussions,
feedback/analytics concepts and FATE privacy principles.

RUN IT
------
1. Extract the ZIP file.
2. Open index.html in Chrome, Edge, Firefox or Safari.
3. Use “Switch role” to preview Student, Faculty and Admin views.
4. Admin can manage users, add/edit books, schedule attendance sessions,
   manage knowledge entries, and set the fine amount/grace period/maximum.
5. Data is saved in the current browser using localStorage.

IMPORTANT LIMITATION
--------------------
This package is a functional front-end prototype for demonstration and project
review. It is NOT yet a production multi-user website: localStorage is browser-
local, and role switching is a demo convenience, not secure authentication.
Do not publish it with real student records or rely on it for official attendance
or payments. For deployment, replace the demo store with PHP 8.1+ and MySQL 8+
backend, server-side sessions, password_hash/password_verify, prepared SQL,
role checks on every endpoint, audit logs, and HTTPS.

TECHNOLOGY ALIGNMENT
--------------------
The supplied project report specifies HTML5, CSS3, JavaScript, PHP 8.1+,
MySQL 8+ and Apache/XAMPP. This demo uses the front-end stack and keeps the
same module boundaries conceptually. The backend/database stage is the next
step before real public deployment.

ATTENDANCE RULE
---------------
Admin creates a session by class, date, start time and end time. Students can
mark present only for their own class while the session is open and inside the
time window. This is a prototype rule; production attendance should validate
server-side time and student identity.

LIBRARY FINE RULE
-----------------
Admin sets fine per overdue day, grace days and optional maximum fine. The
prototype calculates fines from the due date and current settings.
