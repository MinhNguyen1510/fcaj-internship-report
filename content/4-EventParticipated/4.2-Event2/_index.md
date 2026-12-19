---
title: "AWS CloudOps, Resilience & High Availability Tech Talk"
date: 2026-12-14
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

> **Theme:** Build, Break, Heal (CloudOps), Multi-Account Inspection VPC & Advanced High Availability on AWS

* **Event Name:** AWS CloudOps, Resilience & High Availability Tech Talk (First Cloud AI Journey)
* **Date Attended:** 14/12/2026
* **Venue:** AWS Vietnam Office, Bitexco Financial Tower, District 1, Ho Chi Minh City
* **Speakers:** Phúc Khang (Cloud Mastery FPT), Đỗ Hoàng Hiếu, and FCAJ Mentors
* **Role:** Attendee

---

### 1. Objectives for Attending

* Learn how modern teams move beyond traditional CloudOps using **Build, Break, Heal** and **AWS Fault Injection Service (FIS)**.
* Understand how multi-account AWS environments centralize traffic inspection using **Transit Gateway** and **Gateway Load Balancer (GWLB)**.
* Practice analyzing real-world High Availability (HA) failure scenarios—especially **single-AZ outages**, **gray failures**, and **health-check anti-patterns**.

---

### 2. Key Technical Sessions & Takeaways

#### A. Build, Break, Heal — Beyond Traditional CloudOps on AWS (Speaker: Phúc Khang)
* **Build (Standardize):** Use self-service golden paths (Backstage → GitHub Actions → Terraform → ECR, ALB, Fargate) with Least Privilege, Human Approval, and Audit Trails.
* **Break (Prove Resilience):** Resilience is not assumed—it is proven safely. Using **AWS FIS** to stop 1 ECS task behind an ALB verifies steady-state behavior and automatic replacement.
* **Heal (Self-Healing Loop):** `Detect` (CloudWatch Alarm) → `Decide` (EventBridge + Step Functions) → `Act` (Lambda + SSM Automation) → `Verify` (Health checks + SLO).

![Build, Break, Heal Title](/images/4-EventParticipated/4.2-Event2/slide_01.jpg)
![Break with AWS FIS](/images/4-EventParticipated/4.2-Event2/slide_02.jpg)
![Self-Healing Architecture](/images/4-EventParticipated/4.2-Event2/slide_03.jpg)
![One Architecture Overview](/images/4-EventParticipated/4.2-Event2/slide_04.jpg)
![Key Takeaways](/images/4-EventParticipated/4.2-Event2/slide_05.jpg)

#### B. Multi-Account Architecture & Inspection VPC with GWLB
* **Account Isolation:** Enterprises separate workloads into dedicated AWS accounts (`Mobile App`, `Payments`, `Fraud`, `Lending`, `Data`) to limit blast radius.
* **Centralized Firewall Inspection:** **Transit Gateway** routes traffic into an Inspection VPC where a **Gateway Load Balancer (GWLB)** distributes flows across multiple firewall appliances cleanly.

![Multi-Account Isolation](/images/4-EventParticipated/4.2-Event2/slide_06.jpg)
![GWLB Inspection VPC](/images/4-EventParticipated/4.2-Event2/slide_07.jpg)

#### C. Mini Game: Sập hay Sống? Advanced High Availability on AWS (Speaker: Đỗ Hoàng Hiếu)
* **Having HA Components ≠ Surviving an AZ Loss:** Even with 2-AZ VPCs, ALB, Auto Scaling, RDS Multi-AZ, and Route 53, systems face three levels of failure—from stopping 1 instance, to losing an entire AZ, to **gray failures** that still pass basic health checks.
* **HA Math (RTO, RPO, SLO & MTTR):** Define **RTO** (max recovery time), **RPO** (max acceptable data loss), **SLO** (availability target, e.g., 99.9% = 43.2 minutes error budget per 30 days), and focus on reducing **MTTR**.
* **Health-Check Anti-Pattern:** Never make `/health` query the database! If the DB slows down for 20 minutes, `/health` fails on every EC2 instance, causing Auto Scaling to terminate healthy app servers needlessly.

![Sập hay Sống Title](/images/4-EventParticipated/4.2-Event2/slide_08.jpg)
![HA Failure Levels](/images/4-EventParticipated/4.2-Event2/slide_09.jpg)
![RTO, RPO, SLO & Error Budget](/images/4-EventParticipated/4.2-Event2/slide_10.jpg)
![Health Check Anti-Pattern](/images/4-EventParticipated/4.2-Event2/slide_11.jpg)

---

### 3. Personal Reflection

This session connected directly with my **Chaos Testing** work on our team project: seeing how AWS FIS proves resilience in production, how self-healing pipelines use EventBridge + Step Functions + Lambda, and why careful health-check design prevents cascading outages gave me practical insights I can apply immediately.
