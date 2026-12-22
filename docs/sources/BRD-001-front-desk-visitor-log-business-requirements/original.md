# Business Requirements Document: Front Desk Visitor Log

| | |
|---|---|
| Document | BRD-FDVL |
| Version | 1.0 |
| Status | Approved for planning |
| Business owner | Head of Facilities, Brightfield Technologies |
| Prepared by | Product Owner, Internal Tools |

## 1. Background

Brightfield Technologies receives 40 to 80 visitors a day at its main office: candidates, client representatives, vendors and delivery staff. Today the reception desk records visitors in a paper register. The register is hard to read, cannot be searched, and in last quarter's fire drill the floor wardens could not tell who was still in the building. The facilities team also spends about half a day each month typing the register into a spreadsheet for the security audit.

The company wants a simple web application on the reception PC that replaces the paper register.

## 2. Objectives

1. Replace the paper visitor register at the main office reception.
2. Know at any moment which visitors are inside the building.
3. Give the facilities team a searchable visit history and an audit export without retyping.
4. Keep check-in fast enough that a queue does not form at reception.

## 3. Users

| User | Description |
|---|---|
| Receptionist | Staff at the front desk. Checks visitors in and out throughout the day. Not technical. |
| Facilities administrator | Maintains the list of employees who can receive visitors, and reviews visit history for audits. |
| Host | An employee a visitor comes to meet. Does not use the application in this phase; is chosen by the receptionist. |

## 4. Business requirements

### 4.1 Maintain the list of hosts

The facilities administrator shall be able to add an employee as a host, with the employee's full name, department, work email and desk phone extension.

### 4.2 Keep the host list current

The facilities administrator shall be able to edit a host's details and deactivate a host who has left the company or moved office. A deactivated host shall no longer be offered at check-in, but their past visits shall remain in the history under their name.

### 4.3 Find hosts quickly

The facilities administrator shall be able to see all hosts in a list, search it by name or department, and choose whether deactivated hosts are shown.

### 4.4 Check a visitor in

The receptionist shall be able to check a visitor in by recording the visitor's full name, company (optional), mobile number, purpose of visit (Interview, Meeting, Delivery, Maintenance or Other) and the host they are visiting. The host is chosen from the active hosts by typing part of their name. The check-in time is recorded automatically.

### 4.5 Visitor badge number

Each check-in shall be given a badge number that is unique for that day, in the form `V-` followed by a three-digit sequence starting at `V-001` each day. The badge number shall be shown clearly on screen after check-in so the receptionist can write it on the paper badge.

### 4.6 See who is in the building

The receptionist shall see, on the main screen, every visitor currently checked in, with badge number, visitor name, company, host and how long they have been inside. The list shall be ordered with the longest-staying visitor first, and shall show the total number of visitors inside.

### 4.7 Check a visitor out

The receptionist shall be able to check a visitor out from the list of visitors in the building, with one confirmation. The check-out time is recorded automatically, and the visitor leaves the list.

### 4.8 Visitors who never checked out

Visitors still checked in at the end of the day are often people who left without returning their badge. The receptionist shall be able to see these separately and check them out, and their record shall show that the check-out was recorded late.

### 4.9 Visit history

The facilities administrator shall be able to see past visits, filtered by a date range, host, purpose of visit or visitor name, with check-in time, check-out time and duration for each.

### 4.10 Audit export

The facilities administrator shall be able to download the visits shown in the history, with the filters applied, as a CSV file that opens correctly in Microsoft Excel.

## 5. Non-functional requirements

### 5.1 Speed of check-in

A receptionist who knows the visitor's details shall be able to complete a check-in in under 30 seconds. Each screen shall respond in under one second with up to two years of visit history (about 40,000 visits).

### 5.2 Ease of use

The application shall be usable by a receptionist after a five-minute walkthrough, on a 1366×768 or larger screen, with the keyboard alone for the check-in form.

### 5.3 Data protection

Visitor mobile numbers are personal data. They shall be visible on screen only to the facilities administrator and the receptionist, and shall not appear in application logs.

### 5.4 Availability

The application is needed during office hours, 08:00 to 20:00 on working days. Short maintenance outside those hours is acceptable.

## 6. Scope

### 6.1 In scope

The main office reception, one reception PC, the users in section 3.

### 6.2 Out of scope for this phase

- Signing in to the application. The reception PC is on the internal office network and is locked when unattended.
- Notifying hosts by email, SMS or chat.
- Pre-registration of visitors by hosts.
- Badge or label printing.
- Other office locations.
- A mobile app.

## 7. Assumptions and constraints

1. The facilities team will enter the initial list of about 150 hosts by hand.
2. The IT department will provide hosting on the internal network.
3. The application must follow the company's technical standards, described in the accompanying technical design document.

## 8. Success measures

1. The paper register is retired within two weeks of go-live.
2. At the next fire drill, the list of visitors inside is produced in under one minute.
3. The monthly audit export takes under five minutes.
