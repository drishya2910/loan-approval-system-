# loan-approval-system-
A future-state Loan Application System (LAS) by translating operational inefficiencies within the existing loan origination lifecycle into structured business, functional, and non-functional requirements, enabling workflow automation, API-driven credit validation, and role-based governance.

**BUSINESS REQUIREMENT DOCUMENT **

Summary: Large financial firms handle several loan products, including personal, home, and business loans, across different branches and online platforms. Right now, the approval process is partly digital but still depends on manual reviews. This leads to delays, errors, and a bad customer experience. 
The Loan Application & Approval System (LAS) will bring all loan processing together, automate risk and credit checks, and simplify approvals. This will cut down processing time, boost customer satisfaction, and give management access to real-time reports. 

Business Objectives: 
1.	Reduce loan approval time from 7–15 days to 3–5 days. 
2.	Standardize loan processing across all branches and digital channels. 
3.	Improve customer experience by providing a centralized online portal. 
4.	Minimize manual errors and paperwork. 
5.	Provide management dashboards for reporting and compliance.
   
In-Scope:  
•	Online loan application portal for personal, home, and business loans. 
•	Digital document upload and verification. • Automated eligibility and credit checks. 
•	Workflow-based review: Relationship Manager → Credit Analyst → Risk Manager 
→ Approval Committee. 
•	Real-time status tracking for customers and account managers. 
•	Management dashboards and compliance reports. 
 
Out-of-Scope:  
•	Integration with external third-party systems not related to credit checks. 
•	Mobile app version (only web portal). 
•	Loan repayment management. 

Stakeholders 
Roles     	            Responsibility 
Customers(Borrowers)  -  Submit applications, track status 
Relationship Managers -	Assist customers, review initial application 
Credit Analysts 	   -   Perform automated risk and credit assessment 
Risk Managers 	   -     Approve/reject applications based on policies 
Approval Committee 	-    Final approval for high-value loans 
IT & Operations Team 	-  Maintain system, provide support 
 
High-Level Business Requirements 
ID 	Business Requirement Description 
1.	Customers must be able to submit loan applications online and at branches. 
2.	Customers must be able to upload required documents digitally. 
3.	The system must perform automated credit and eligibility checks. 
4.	Relationship Managers, Credit Analysts, and Risk Managers must review             applications according to workflow. 
5.	Customers and account managers must be able to track application status in real-time. 
6.	Management must have access to dashboards and reports for compliance and decision-making. 
 
Functional Requirements 
ID            Functional Requirement Description 
FR1.1 	The system shall allow secure login for all users. 
FR1.2 	The system shall provide a multi-channel application form    (web portal +   branch interface). 
FR2.1 	The system shall allow uploading of PDFs or images for required documents. 
FR3.1 	The system shall integrate with credit check APIs for automated validation. FR4.1 	The system shall route applications through the defined workflow:     
Relationship Manager → Credit Analyst → Risk Manager → Approval Committee. FR4.2 	The system shall notify users at each stage of the workflow. 
FR5.1 	The system shall update dashboards with current status: Pending, Under Review, Approved, Rejected. 
FR6.1 	The system shall generate weekly, monthly, and ad-hoc reports for management. 

Non-Functional Requirements 
•	System must be available 24/7. 
•	Web pages must load within 3 seconds. 
•	Data must be secure and comply with financial regulations. 
•	The system should handle up to 1,000 concurrent users. 
•	Audit trails must be maintained for all transactions. 

Assumptions & Constraints 
 Assumptions: 
•	Internet access is available for all users. 
•	Credit check APIs are functional and accessible. 
•	Users will receive training before system launch. 
Constraints: 
•	Only the web portal is in scope; mobile apps are excluded. 
•	Integration is limited to credit check APIs only. 
•	The system must comply with financial regulations 
 
Acknowledgement: 

Name 	 | 	Role 	  |	Date 

Drishya Thadani |  Business Analyst  | 23-Feb-2026 


AS-IS BUSINESS OF GLOBAL FINANCIAL SOLUTIONS: 

AS-IS PROCESS: 
•	Loan applications submitted manually or through partly digital systems 
•	Manual review by Relationship Manager → Credit Analyst → Risk Manager → Committee. 
•	Paper-based documentation and long approval time. 

To-Be Process (Future state with LAS system) 
•	Customer submits loan online (portal/branch). 
• 	Automated credit/eligibility check via APIs. 
•	Workflow-based routing (RM → CA → Risk manager → Committee). 
• 	Real-time status updates for customer & managers. 
•	Dashboards for compliance & reporting 
 
Business Requirement (BR)            
1.Customers must submit 
loan applications 
online. 
2.Customers must upload 
documents. 
3.System must perform 
automated credit 
checks.
4. Workflow reviews 
required. 
5. Real-time tracking 
required. 
6. Management must 
access reports.

Functional Requirement (FR) 
FR1.1 (Secure login) → ensures only authorized customers can log 
in and submit applications safely. 
FR1.2 (Multi-channel application form) → makes sure applications 
can be submitted both via the web portal and by staff at the branch 
interface.
FR2.1Customers can attach documents like ID proof, income proof, 
property papers, etc., directly into the system in PDF or image 
formats instead of paper submission. 
FR3.1 Instead of manual checks, the system connects with external 
credit bureau APIs to instantly validate the customer’s credit score, 
eligibility, and risk profile. 
FR4.1 (Workflow routing) → moves each application automatically 
from one role to the next (RM → Credit Analyst → Risk Manager 
→ Committee). 
FR4.2 (Notifications) → sends alerts (email/SMS/system message) 
to users at each stage so they know when action is required. 
FR5.1 A dashboard view updates instantly (Pending, Under Review, 
Approved, Rejected) so customers and managers don’t have to call 
or wait for updates. 
FR6.1The system generates weekly, monthly, and ad-hoc reports 
that help management check loan volumes, approval times, rejection 
reasons, and ensure regulatory compliance.

<img width="598" height="629" alt="image" src="https://github.com/user-attachments/assets/e9d0fef4-0831-41e6-96b9-b11e5f9ed919" />

<img width="397" height="905" alt="image" src="https://github.com/user-attachments/assets/9752307b-2d34-4c35-a91c-f4f22e30cb32" />

<img width="1394" height="536" alt="Screenshot (96)" src="https://github.com/user-attachments/assets/0b76f099-f277-471f-a9d3-8e5357b4e3c2" />

<img width="765" height="540" alt="2026-02-23 (5)" src="https://github.com/user-attachments/assets/1a0e9943-87af-4c9c-a419-2cdfbc0b1e00" />

<img width="494" height="364" alt="2026-02-23 (6)" src="https://github.com/user-attachments/assets/c2f800ce-a228-438c-816e-f6368f81b24e" />
