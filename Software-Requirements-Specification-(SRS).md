### **1.1 Purpose** 

The purpose of this document is to describe the requirements of ASPIRE, a web-based system for managing after-school learning centers. In many after-school centers, student records, attendance, worksheets and monthly fees are still kept on paper or in separate Excel files. This makes it hard for the center to keep track of everything, and parents usually do not know how their child is doing until they visit the center. 

ASPIRE solves this problem by bringing all of this work into one system. The main owner (Super Admin) can manage all the centers from one place. Each center has its own Center Admin who handles students, teachers, parents and fees for that center. Teachers can upload worksheets, give assignments, check submissions and take attendance. Students can see their assignments and upload their work, and parents can check their child’s progress, attendance and fee status from their own account. 

This document explains what the system will do and how it should work. Our team will use it as a guide while building and testing the system, so that everyone has the same understanding of what needs to be done. 

### **1.2 Intended Audience** 

This document is written for everyone who is involved in building, testing or using ASPIRE. Different people will read different parts of it, so the table below shows who the readers are and which parts are most useful for them. 


**Table 1.1:** Intended audience 

|**Reader**|**Why they will read it**|**Most useful parts**|
|---|---|---|
|Developers (frontend<br>and backend)|To understand what features they need to build<br>and how each user role should work.|Chapter 2, Chapter 3|
|Testers|To make test cases from the confirmation points<br>of each user story and check that the system<br>works correctly.|Section 3.1,<br>Section 3.2|
|Project Manager / Team<br>Lead|To plan the work, divide tasks among team<br>members and keep track of risks.|Section 1.4,<br>Section 1.5,<br>Appendix B|
|Course Instructor|To check and evaluate our project requirements.|Whole document|
|Center Owners and<br>Admins|To see if the system covers the needs of their<br>after-school center before using it.|Section 1.4,<br>Section 2.2|



### **1.3 Intended Use** 

Each reader of this document will use it in a different way. The main uses are given below: 

- **Developers** will use this document as a guide while building the system. Before starting any feature, they should read its user story and make sure the feature works the way it is written here. 

- **Testers** will use the confirmation points (C1, C2, ...) under each user story to make their test cases. Every confirmation point should have at least one test case. 

- **The Project Manager / Team Lead** will use the requirement IDs and priorities to decide which features to build first and to check the progress of the team. 

- **The Course Instructor** will use this document to check whether our requirements are clear, complete and testable. 

- **Center Owners and Admins** will read this document to check if the system matches how their center actually works, and give feedback before development is finished. 

If any requirement changes during the project, this document will be updated and the change will be written in the Revision History table. 

### **1.4 Product Scope** 

#### **1.4.1 Product Overview** 

ASPIRE is a web-based management system for after-school learning centers. One organization can run many centers (branches) from the same system, and each center’s data is kept separate from the others. 

At present, many after-school centers in Bangladesh manage their work using paper registers, notebooks and separate Excel sheets. Attendance is written on paper, worksheets are given by hand, and fees are tracked in a register. Because of this, it is hard for the owner to know what is happening in each branch, and parents have very little idea about their child’s progress or fee status. 

ASPIRE brings all of this into one place. The system has five types of users: Super Admin, Center Admin, Teacher, Student and Parent. Each user gets their own dashboard with only the features they need. The system covers student enrollment, worksheets and levels, assignments and grading, attendance, monthly fees, reports and in-app notifications. 

#### **1.4.2 Objectives and Goals** 

- **G1.** Allow the owner to manage all centers, staff and students from one system. 

- **G2.** Replace paper-based attendance with a quick digital attendance system for teachers. 

- **G3.** Let teachers upload worksheets, assign them to students and grade the submitted work online. 

- **G4.** Make monthly fee management easier by generating invoices automatically and tracking paid, unpaid and overdue fees. 

- **G5.** Give parents a simple way to check their child’s progress, attendance and fees at any time. 

- **G6.** Provide reports so the owner and center admins can make better decisions. 

#### **1.4.3 Benefits** 

- **For the owner:** A clear view of all centers, including revenue, attendance and student performance, without visiting each branch. 

- **For center admins:** Less paperwork and fewer mistakes in student records and fee collection. 

- **For teachers:** Less time spent on attendance and paper worksheets, and more time for teaching. 

- **For students:** All assignments and due dates in one place, so they do not miss any work. 

- **For parents:** Better trust in the center, because they can see their child’s progress and payments by themselves. 

#### **1.4.4 Out of Scope** 

The following features are **not** part of this version of ASPIRE: 

- Online fee payment through bKash, Nagad or cards. Payments are recorded by the admin after the parent pays at the center. 

- A separate mobile app. The system is a web application, but it can be used from a mobile browser. 

- Live online classes or video lessons. 

- SMS or email notifications. Only in-app notifications are included. 

- Self-registration by students or parents. Accounts are created by the admins.  


#### **1.4.5 Objectives and Goals** 

- **G1.** Allow the owner to manage all centers, staff and students from one system, without needing separate files for each branch. 

- **G2.** Replace paper attendance with digital attendance, so that a teacher can mark attendance for a full class in less than 2 minutes. 

- **G3.** Let teachers upload worksheets, assign them to students and grade the submitted work online, so that no paper worksheets need to be collected. 

- **G4.** Generate monthly fee invoices for all students of a center with one click, and show paid, unpaid and overdue fees clearly. 

- **G5.** Give parents 24/7 access to their child’s progress, attendance and fee status from their own account. 

- **G6.** Provide reports on revenue, attendance and student performance, so the owner and center admins can check how each center is doing at any time. 

#### **1.4.6 Benefits** 

ASPIRE supports the business goals of an after-school center in the following ways: 

- **Lower running cost:** Paper registers, printed worksheets and manual record keeping take a lot of time and money. With ASPIRE, most of this work is done online, so the center needs less paper and less admin staff time. 

- **Better fee collection:** The system generates monthly invoices automatically and shows which fees are unpaid or overdue. This helps the center follow up on late payments quickly, so less money is lost. 

- **Easy to open new branches:** The owner can add a new center and its admin from the same system. No new software or setup is needed, which makes it easier to grow the business to more locations. 

- **More trust from parents:** Parents can see their child’s progress, attendance and fees by themselves. When parents trust the center, they are more likely to keep their child enrolled and recommend the center to others. 

- **Better decisions:** Reports on revenue, attendance and student performance help the owner find weak centers or problems early, instead of finding out at the end of the month. 

#### **1.4.7 Out of Scope** 

The following features are **not** included in this version of ASPIRE. They may be added in future versions: 

- **Online fee payment:** Parents cannot pay through bKash, Nagad or cards inside the system. The admin records the payment after the parent pays at the center. 

- **Mobile app:** There is no separate Android or iOS app. ASPIRE is a web application, but it can be opened from a mobile browser. 


- **Live classes:** The system does not support live online classes or video lessons. 

- **SMS and email alerts:** Only in-app notifications are available. 

- **Self-registration:** Students and parents cannot create their own accounts. All accounts are created by the Super Admin or Center Admin. 

- **Parent submission:** Parents can view and download their child’s work, but cannot submit assignments for them. 

### **1.5 Risk Definitions** 

Before building the system, we listed the main things that could go wrong. For each risk, we gave a likelihood (how likely it is to happen) and an impact (how much damage it can cause). The last column shows which requirements in Chapter 3 are written to reduce that risk. 

**Table 1.2:** Risk register 

|**ID**|**Risk Description**|**Likelihood**|**Impact**|**Mitigated By**|
|---|---|---|---|---|
|R-01|Student, fee or attendance data<br>is lost because the server<br>crashes or the database gets<br>damaged.|Low|High|NFR-03|
|R-02|Someone guesses or steals a<br>user’s password and logs into<br>their account.|Medium|High|FR-01, NFR-04,<br>NFR-05, NFR-06|
|R-03|A user sees data they should not<br>see, for example a Center<br>Admin seeing another center’s<br>students, or a parent seeing<br>another child’s records.|Medium|High|FR-22|
|R-04|Monthly fees are generated<br>twice for the same student, or a<br>payment is recorded against the<br>wrong invoice.|Medium|High|FR-15|
|R-05|A teacher marks attendance<br>wrongly and it cannot be<br>corrected, so parents get wrong<br>information.|Medium|Medium|FR-13|
|R-06|Students upload very large files<br>or wrong file types, which fills<br>up the server storage or causes<br>errors.|High|Medium|FR-11, NFR-07|


|**ID**|**Risk Description**|**Likelihood**|**Impact**|**Mitigated By**|
|---|---|---|---|---|
|R-07|An admin deletes a center,<br>student or teacher by mistake,<br>and all related records are lost.|Medium|High|NFR-10|
|R-08|The system is very slow or does<br>not load on weak mobile<br>internet, which is common in<br>Bangladesh.|High|Medium|NFR-01, NFR-02|
|R-09|The server goes down during<br>busy hours, such as at month<br>end when fees are collected.|Low|High|NFR-08|
|R-10|Parents and some teachers are<br>not comfortable with<br>technology and find the system<br>hard to use.|Medium|Medium|NFR-09|



**Likelihood / Impact scale: Low** = unlikely or minor effect, **Medium** = may happen or causes some trouble, **High** = likely to happen or causes serious loss of data, money or trust. 


#### **CHAPTER 2** 

## **Overall Description** 

_Describe what you will build. Is it a new product, an update to an existing product, or an add-on? Explain why you are building it and who it is for. Describe how the software interacts with hardware or other software._ 

**Product perspective:** ASPIRE: After-School Program Integrated Resource & Education System is a _new / updated / add-on_ product that . . . 



<!-- Start of picture text -->
System context diagram goes here<br><!-- End of picture text -->

**Figure 2.1:** System context diagram 

### **2.1 User Classes and Characteristics** 

_Define who will use the product and how. Include primary and secondary users, and a separate buyer if the buyer is not a user._ 

**Table 2.1:** User classes 

|**User Class**|**Type**|**Characteristics**|
|---|---|---|
|User class 1|Primary|Frequency of use, technical expertise, key tasks.|
|User class 2|Secondary||
|Administrator|Secondary||
|Buyer / Client|Non-user|Purchases or sponsors the product.|


### **2.2 User Needs** 

**Table 2.2:** User needs 

|**ID**|**User Class**|**Need**|
|---|---|---|
|UN-01|User class 1|State the need in the user’s own terms.|
|UN-02|User class 2||



### **2.3 Operating Environment** 

**Table 2.3:** Operating environment 

|**Component**|**Specification**|
|---|---|
|Hardware|Devices, sensors, embedded platforms.|
|Client platforms|e.g. Android 10+, iOS 15+, latest Chrome / Firefox / Safari.|
|Server|e.g. Linux VPS, Node.js 20 LTS, PostgreSQL 16.|
|Third-party services|Payment gateway, SMS, maps, cloud storage.|
|Network|Minimum connectivity requirements.|



### **2.4 Constraints** 

**CON-1 Schedule:** The system shall be delivered by DD/MM/YYYY. 

**CON-2 Budget:** . . . 

**CON-3 Technology:** . . . 

**CON-4 Regulatory:** . . . 

### **2.5 Assumptions** 

_List factors that could affect your ability to fulfil the requirements, and assumptions that could turn out to be false._ 

**Table 2.4:** Assumptions 

|**ID**|**Assumption**|**Impact if False**|
|---|---|---|
|A-01|Users have a smartphone with internet ac-|Offline / SMS mode required.|
||cess.||
|A-02|||


#### **CHAPTER 3** 

## **Requirements** 

### **3.1 Functional Requirements** 

_Write each functional requirement in User Story format with a confirmation part. Every confirmation must be testable. Group stories by module. “Traces to” links each story to a user need (UN) or risk (R)._ 

**Table 3.1:** Priority definitions 

|**Priority**|**Meaning**|
|---|---|
|High|Must be in the first release; the product fails without it.|
|Medium|Should be in the first release; a workaround exists.|
|Low|Desirable; can be deferred to a later release.|



#### **3.1.1 Module 1: User Account Management** 

**FR-01 User registration** Priority: **High** | Traces to: **UN-01** 

**As a** new user, 

**I want** to register with my phone number and a password, 

**so that** I can access the system’s features. 

##### **CONFIRMATION (Acceptance Criteria)** 

- **C1.** Confirm that a user can register with a valid phone number and a password of at least 8 characters. 

- **C2.** Confirm that registration with an already-registered phone number shows an error. 

- **C3.** Confirm that an OTP is sent and the account is activated only after it is verified. 

**FR-02 User login** 

Priority: **High** | Traces to: **UN-01, R-02** 

**As a** registered user, 

**I want** to log in with my credentials, **so that** I can use my account securely. 

##### **CONFIRMATION (Acceptance Criteria)** 

- **C1.** Confirm that valid credentials log the user in and open the dashboard. 

- **C2.** Confirm that invalid credentials show a generic error message. 

- **C3.** Confirm that the account is locked for 15 minutes after 5 consecutive failed attempts. 


#### **3.1.2 Module 2: Module Name** 

|**FR-03**<br>**Story title**|Priority: **Medium**<br>||Traces to: **UN-02**|
|---|---|---|
|**As a**_role_,|||
|**I want**_to perform an action_,<br>**so that**_I get a benefit_.|||
|**CONFIRMATION (Acceptance Criteria)**|||
|**C1.** Confirm that . . .|||



### **3.2 Non-Functional Requirements** 

_State each requirement with a measurable target and a verification method (Test, Inspection, Analysis, Demonstration)._ 

#### **3.2.1 Performance Requirements** 

**Table 3.2:** Performance requirements 

|**ID**|**Requirement**|**Target**|**Verification**|
|---|---|---|---|
|NFR-01|API responses for core actions shall be fast.|_≤_500 ms (p95)|Load test|
|NFR-02|The system shall support concurrent users.|500 concurrent|Load test|



#### **3.2.2 Safety Requirements** 

**Table 3.3:** Safety requirements 

|**ID**|**Requirement**|**Related Risk**|**Verification**|
|---|---|---|---|
|NFR-03|Describe the safety requirement.|R-01|Inspection|



#### **3.2.3 Security Requirements** 

**Table 3.4:** Security requirements 

|**ID**|**Requirement**|**Related Risk**|**Verification**|
|---|---|---|---|
|NFR-04|Passwords shall be stored using a salted hash|R-02|Inspection|
||(bcrypt/argon2).|||
|NFR-05|All client–server traffic shall use TLS 1.2 or higher.|R-02|Test|
|NFR-06|Data shall be backed up daily with 30-day retention.|R-01|Demonstration|


#### **3.2.4 Software Quality Attributes** 

**Table 3.5:** Quality attributes 

|**ID**|**Attribute**|**Requirement**|**Verification**|
|---|---|---|---|
|NFR-07|Reliability|99% uptime per month.|Analysis|
|NFR-08|Usability|A new user completes registration in under 3 min-|Test|
|||utes.||
|NFR-09|Maintainability|Modular code; documented API (OpenAPI).|Inspection|
|NFR-10|Portability|Runs on Android and iOS from one codebase.|Demonstration|


#### **APPENDIX A** 

## **Glossary and Abbreviations** 

**Table A.1:** Glossary 

|**Term**|**Definition**|
|---|---|
|SRS|Software Requirements Specification|
|FR|Functional Requirement|
|NFR|Non-Functional Requirement|
|UN|User Need|
|OTP|One-Time Password|
|p95|95th percentile: 95% of requests complete within the stated time|



### **References** 

- [1] IEEE Std 830-1998, _IEEE Recommended Practice for Software Requirements Specifications_ . 

- [2] ISO/IEC/IEEE 29148:2018, _Systems and software engineering — Life cycle processes — Requirements engineering_ . 

Draft 

Page 12 of 13 

Independent university bangladesh 

Software Requirements Specification **ASPIRE: After-School Program Integrated Resource & Education System** 

SRS-ASPIRE-001 Version 1.0 

#### **APPENDIX B** 

## **Requirements Traceability Matrix** 

_Every user need and risk must map to at least one requirement, and every requirement to at least one test case. Gaps in this table indicate missing requirements or tests._ 

**Table B.1:** Traceability matrix 

|**Req. ID**|**Title**|**Source**|**Test Case(s)**|**Status**|
|---|---|---|---|---|
|FR-01|User registration|UN-01|TC-01 – TC-03|Proposed|
|FR-02|User login|UN-01, R-02|TC-04 – TC-06|Proposed|
|FR-03|Story title|UN-02|TC-07|Proposed|
|NFR-04|Password hashing|R-02|TC-20|Proposed|
|NFR-05|TLS encryption|R-02|TC-21|Proposed|
|NFR-06|Daily backup|R-01|TC-22|Proposed|

