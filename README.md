<p align="center">
<img src="https://i.imgur.com/Clzj7Xs.png" alt="osTicket logo"/>
</p>

# osTicket Support Ticket Lifecycle Tutorial

## Scenario-Based Tutorial: Online Banking System Outage

This tutorial demonstrates the **full lifecycle of a support ticket in osTicket** using a **realistic problem scenario involving an Online Banking system outage**.

---

## 📌 Scenario Overview

**Problem:**
Customers are unable to log in to the Online Banking system. Some users report error messages, while others experience timeouts.

**Impact:**

* Multiple users affected
* Business-critical service disruption
* Requires fast response and escalation

---

## 1️⃣ Ticket Creation (User Perspective)

### User Action

1. The user navigates to the osTicket portal:

```
http://localhost/osTicket
```

2. The user logs in
3. The user selects the **Help Topic:**

* **Business Critical Outage**, or something else. 

4. The user fills in the ticket details:

* **Subject:** Unable to Access Online Banking
* **Description:** Customers cannot log in to online banking. Error displayed during authentication.

5. The user submits the ticket

<img width="1742" height="1459" alt="image" src="https://github.com/user-attachments/assets/88fadb1d-3531-4850-844f-f67f35f0d89d" />

### Result

* Ticket is created with a unique Ticket ID
* Ticket status is set to **Open**
* Ticket is routed to the appropriate department

---

## 2️⃣ Ticket Routing and Assignment

  1. Sign in to the agent portal to see the ticket we created as `Ken`

     <img width="1960" height="776" alt="image" src="https://github.com/user-attachments/assets/c8329afb-8615-4818-8f27-20fd2866f411" />

     <img width="2057" height="1106" alt="image" src="https://github.com/user-attachments/assets/8ce60722-17fe-4e5a-a652-a13a2f4d5aa2" />

### Automatic Routing

Based on the Help Topic:

* **Department:** Support
* **Priority:** High
* **SLA Applied:** Sev-A (1 Hour, 24/7)

  <img width="2119" height="931" alt="image" src="https://github.com/user-attachments/assets/40e31d81-19dc-446f-bb63-b36eecdf78ca" />


### Assignment

1. Ticket is assigned to **John (Support Agent)**
2. Ticket is also assigned to the **Online Banking Team**

Assigning the ticket to a team ensures that **multiple agents across departments** can view and collaborate on the issue if needed.

<img width="1921" height="610" alt="image" src="https://github.com/user-attachments/assets/91834b61-c96b-4aa5-9af0-afc0b86279ae" />


---


## 3️⃣ Agent Initial Response

### Agent Actions

1. John reviews the ticket details
2. John responds to the user acknowledging the issue

**Public Response Example:**

> We are aware of the online banking access issue and are actively investigating. We will provide updates shortly.

<img width="2129" height="1341" alt="image" src="https://github.com/user-attachments/assets/34e7022d-78de-45f2-b053-147510326cf9" />


3. John adds an **internal note**:

> Possible authentication service outage. Investigating backend systems.

<img width="2017" height="484" alt="image" src="https://github.com/user-attachments/assets/f019dd51-3b60-48aa-ac11-9badb1dd91a8" />

---

## 4️⃣ Ticket Escalation to SysAdmins

### Reason for Escalation

* Issue impacts a critical business service
* Requires server and authentication system access

### Escalation Steps

1. Ticket is transferred to the **SysAdmins Department**
2. Ticket is reassigned to **Jane (SysAdmin Agent)**
3. Ticket remains under **Sev-A SLA**

---

## 5️⃣ Investigation and Resolution

### SysAdmin Actions

1. Jane reviews logs on the authentication server
2. Discovers the authentication service is stopped
3. Restarts the service and verifies connectivity
4. Confirms users can now log in successfully

### Ticket Update

**Public Response Example:**

> The issue was identified as a stopped authentication service. The service has been restored, and online banking access is now available.

---

## 6️⃣ Ticket Resolution

### Resolution Steps

1. Jane marks the ticket as **Resolved**
2. Resolution notes are added to the ticket history
3. User is notified automatically via email

---

## 7️⃣ Ticket Closure

### Closure Conditions

* User confirms successful login
* No further issues reported

### Final Status

* Ticket is marked **Closed**
* SLA response time is recorded
* Ticket is archived for auditing and reporting

---

## 📊 Ticket Lifecycle Summary

| Stage       | Description                 |
| ----------- | --------------------------- |
| Open        | Ticket submitted by user    |
| Assigned    | Ticket assigned to Support  |
| Escalated   | Transferred to SysAdmins    |
| In Progress | Issue actively investigated |
| Resolved    | Service restored            |
| Closed      | Ticket lifecycle complete   |

---

## 🎯 Learning Objectives

By completing this tutorial, you will understand:

* How real-world outages are handled in osTicket
* How Help Topics and SLAs affect ticket priority
* When and why to escalate tickets
* How documentation and communication are maintained

---

## 🧪 Suggested Lab Activity

1. Create a test user
2. Submit an Online Banking outage ticket
3. Assign and escalate the ticket
4. Add internal notes and public responses
5. Resolve and close the ticket

This exercise simulates a **real enterprise help desk workflow**.

---

**System:** osTicket Help Desk
**Tutorial Type:** Scenario-Based Ticket Lifecycle
