---
title: "AWS CloudOps, Resilience & High Availability Tech Talk"
date: 2026-12-12
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

### 1. General Information

* **Event Name:** AWS CloudOps, Resilience & High Availability Tech Talk (First Cloud AI Journey)
* **Date:** Saturday, 12/12/2026
* **Location:** AWS Vietnam Office, Bitexco Financial Tower, District 1, Ho Chi Minh City
* **Speakers:** Phúc Khang, Đỗ Hoàng Hiếu, and FCAJ Mentors
* **Role:** Attendee

---

### 2. Key Takeaways

#### 1. Modern CloudOps Through the Build – Break – Heal Lifecycle
In the opening CloudOps session, we explored how engineering teams move beyond reactive manual troubleshooting toward a closed-loop automated workflow. During the build phase, infrastructure and deployment pipelines are standardized into reusable templates enforced by least-privilege access and clear approval gates.

What stood out most to me was the mindset of proving resilience rather than assuming it on paper. With **AWS Fault Injection Service (FIS)**, teams can run controlled experiments—such as deliberately stopping a running container—to confirm that the system replaces it smoothly without disrupting users. When real incidents occur, monitoring and automation services work together to detect anomalies, trigger remediation workflows, and verify recovery.

#### 2. Multi-Account Isolation & Centralized Traffic Inspection
For large-scale organizations such as banks and financial platforms, separating business domains into dedicated AWS accounts helps contain the blast radius whenever an operational or security incident occurs.

Instead of duplicating firewalls inside every account and increasing maintenance overhead, network traffic is routed through **AWS Transit Gateway** into a centralized inspection VPC powered by **Gateway Load Balancer**. This keeps security policies consistent while simplifying monitoring and scaling across the organization.

#### 3. Practical High Availability Lessons from Interactive Scenarios
In the final interactive session, we examined whether an architecture equipped with standard redundancy components (multi-AZ networking, load balancing, auto scaling, and standby databases) truly holds up under real-world failures. Walking through single-instance outages, full Availability Zone failures, and subtle gray failures showed why defining **RTO**, **RPO**, and error budgets upfront is essential before choosing an architecture.

One memorable pitfall discussed was wiring an application's `/health` endpoint directly to a database query. When the database slows down briefly, the load balancer mistakes healthy application servers for failed ones and triggers mass instance termination, causing a cascading outage.

---

### 3. Attendance Photo

![AWS CloudOps & High Availability Attendance](/images/4-EventParticipated/4.2-Event2/event2_checkin.jpg)

---

### 4. Lessons Learned

* System resilience must be proven through controlled fault-injection tests rather than assumed from architecture diagrams.
* Keeping health checks lightweight and independent of downstream databases prevents cascading Auto Scaling failures during transient slowdowns.
