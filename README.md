# WhatsApp Pay — Business Analysis Case Study

*Prepared by: Akash Das*

<img width="772" height="465" alt="Image" src="https://github.com/user-attachments/assets/176b15c8-1b3d-4071-9577-c1aab2fb5ef2" />


---

## Table of Contents

1. [Overview](#overview)
2. [Advantages of WhatsApp Pay](#advantages-of-whatsapp-pay)
3. [Business Objective](#business-objective)
4. [Business Analysis Core Concept Model (BACCM)](#business-analysis-core-concept-model-baccm)
5. [Task 1: Identifying Stakeholders](#task-1-identifying-stakeholders)
6. [Task 2: Identify Risks – Strategy Analysis](#task-2-identify-risks--strategy-analysis)
7. [Task 3: SWOT Analysis](#task-3-swot-analysis-for-whatsapp-pay-feature)
8. [Task 4: Transition State of WhatsApp Pay](#task-4-transition-state-of-whatsapp-pay)
9. [AS-IS & Future Process Map](#5-as-is--future-process-map-using-flowchart)
10. [Scope of WhatsApp Pay Feature](#6-scope-of-the-whatsapp-pay-feature)
11. [Main Features to be Developed](#7-main-features-to-be-developed)
12. [In-Scope & Out-Scope](#8-in-scope--out-scope-of-the-software)
13. [Business Requirements](#9-business-requirements--functional-and-non-functional)
14. [Wireframes](#10-wireframes-for-the-whatsapp-pay-feature)

---

## Overview

WhatsApp is a messaging and Voice over IP (VoIP) service owned by Facebook. It allows users to send text and voice messages, make voice and video calls, and share images, documents, and other media. WhatsApp runs on mobile devices but is also accessible from desktop computers. WhatsApp has over 2 billion users worldwide as of today. It has become the primary means of electronic communication in multiple countries across multiple continents, including Latin America, the Indian subcontinent, and large parts of Europe and Africa.

Today across the globe people are moving to digital payment services such as Google Pay, PayPal, and others. Mobile wallets are in massive demand. The transaction value of the global mobile payments market was USD 3714.5 billion in 2019 and is expected to reach USD 12,407.5 billion by 2025, registering a CAGR of 23.8%. WhatsApp being one of the leading mobile messaging apps wants to get a slice of this growing digital payment market.

WhatsApp has decided to take the plunge into this digital payment market. They have launched a new feature namely, **WhatsApp Payments** to be known as **WhatsApp Pay** in Brazil in June 2020. WhatsApp promises to disrupt the global digital payments ecosystem with WhatsApp Pay.

WhatsApp will integrate the customer's debit card or credit card into their app. That is; while chatting with your peers, you can transfer the money to them. There will be no separate app that the customers need to download to access this payment feature. This feature would be provided to users as an update in the existing WhatsApp messaging app. The user can use WhatsApp Pay feature by updating the WhatsApp messaging app.

They are banking on the fact that the popularity of WhatsApp and the sheer number of WhatsApp users (2 billion) will be an added advantage over other payment apps. Now, they have launched the feature in Brazil, and it will be followed by a launch in India and then the rest of the world.

---

## Advantages of WhatsApp Pay

- Easy peer to peer payments. You can send money to your family, friends, or relatives all through WhatsApp.
- Users need not go to the bank or use wallets, bank apps, or NEFT to transfer money.
- It will be a one-click payment.
- Easy and user-friendly interface of WhatsApp would make digital payments seamless and there will be no need to enter details at multiple page loads.

---

## Business Objective

WhatsApp has decided to take the plunge into this digital payment market. They have launched a new feature namely, WhatsApp Payments to be known as WhatsApp Pay in Brazil in June 2020. WhatsApp promises to disrupt the global digital payments ecosystem with WhatsApp Pay.

**Business objectives by senior management:**

- Have at least **1 million users** use WhatsApp Pay feature within the first **3 months** of launch.
- Over **1 year** of its launch have **30% of user base** using WhatsApp Pay.

---

## Business Analysis Core Concept Model (BACCM)

| Concept | Description |
|---|---|
| **Need** | Today across the globe people are moving to digital payment services such as Google Pay, PayPal, and others. Mobile wallets are in massive demand. WhatsApp being one of the leading mobile messaging apps wants to get a slice of this growing digital payment market. |
| **Change** | WhatsApp needs a transformation to allow users to send and receive hassle-free and user-friendly money transactions in addition to the existing communication. WhatsApp customers are required to make payments without having to download any additional software. The same app can handle messaging, voice/video calls, and payments with only some updates installed. |
| **Solution** | WhatsApp should create a good user-friendly, scalable and secure payment solution without making any difference to the current functionalities. |
| **Context** | WhatsApp customers, Bank (debit card provider & credit card providers), WhatsApp Management, Developers, IT Department — update for providing the new easy, secure and scalable features. |
| **Value** | Customers will get a Secure, Scalable and user-friendly smart payment facility in an existing application. WhatsApp can increase their customer base by adding the new features. |
| **Stakeholders** | **External:** WhatsApp Users, Bank/Debit/Credit card providers, UPI/Payment service providers, Reserve Bank, NPCI & Other Government Authorities (TRAI, Police etc.), Domain SME. **Internal:** Project Manager, Programmers, Implementation Team – IT, Tester, Operational Support, Help Desk, Business Analyst. |

<img width="764" height="819" alt="Image" src="https://github.com/user-attachments/assets/5dda9218-0880-4018-8a93-abe21b0b0153" />

---

## Task 1: Identifying Stakeholders

| Stakeholder | Roles & Responsibility |
|---|---|
| **End Users** | Existing or new WhatsApp app user who will use the proposed payment feature along with other features like text and voice messages, voice and video calls, and sharing images/documents. |
| **Sponsor** | Meta Platforms Inc (formerly Facebook Inc) — authorizes work to be performed and controls budget and scope. |
| **Customers** | WhatsApp division will use products/services produced by the Business Analyst and have contractual or moral rights that the enterprise is obliged to meet. |
| **Regulator** | Reserve Bank of India through NPCI regulates the UPI settlements platform where the proposed WhatsApp Pay feature must be compliant. |
| **Supplier** | **Banks:** User holds the bank account identified by UPI platform via the 10-digit cellular number registered with the bank. **Debit Card Provider:** Checks authenticity of credentials, account balance, and approves/disapproves transfer. **Credit Card Provider:** Checks authenticity, performs credit check, and approves/disapproves transfer. |
| **Business Analyst** | Responsible and accountable for the execution of business analysis activities. |
| **Project Manager** | Responsible for managing the work required to deliver a solution that meets business needs, balancing scope, budget, schedule, resources, quality, and risk. |
| **Domain SME** | Any individual with in-depth knowledge of a topic relevant to the business need or solution scope. |
| **Implementation SME** | Any stakeholder with specialized knowledge regarding the implementation of one or more solution components. |
| **Tester** | Responsible for determining how to verify the solution meets requirements, conducting verification, and minimizing risk of defects or failures. |
| **Operational Support** | Responsible for day-to-day management and maintenance of a system or product. |

**Stakeholder Onion Diagram:**

<img width="970" height="632" alt="Image" src="https://github.com/user-attachments/assets/d25db08c-8357-45e2-98e7-fa08064819bf" />

**Stakeholder summary:**
- **Customer Supplier Regulator and Others** — Customers (Owner), Suppliers (Banks, Debit card provider, Credit card provider), Regulator (Government, Indian Police force, TRAI, NPCI etc.)
- **End users, help desk, and others** — whose work changes when the solution is delivered.
- **Sponsors, executives, domain SMEs** — Sponsors (Facebook / META), Domain SME.
- **Business Analyst, Implementation Support, Operational Support, Tester, Project Manager.**

---

## Task 2: Identify Risks – Strategy Analysis

![Risk Strategy Diagram](images/image3.png)

- Considering the WiFi security — how secure is it to set up WhatsApp payments.
- How secure the Bank Account and the WhatsApp Pay handshaking protocol while transferring money from Bank Account to WhatsApp to complete the WhatsApp transaction.
- What to do if someone hasn't received the WhatsApp payment you sent?
- Because WhatsApp is primarily known as a social networking application, users may be hesitant to use it for payment.
- Competitors may provide numerous more features that the WhatsApp social networking application may not be able to provide.
- People will uninstall this basic app if money transfers aren't convenient and seamless.
- It may be tough to keep it up to date with current trends and future requirements in both the money transfer and social media sectors, which could result in consumer unhappiness.
- WhatsApp Pay application details must not share all the bank details of a customer.

---

## Task 3: SWOT Analysis for WhatsApp Pay Feature

| | Strengths | Weaknesses | Opportunities | Threats |
|---|---|---|---|---|
| **WhatsApp Pay SWOT** | Large customer database; Best technologies; Increased brand image; One application with multiple usages | Data Privacy; No offline usage; Need to adhere to financial standards; Internet data dependency | Continuous technology upgradation; Attracting more active customers; Increased brand image | Data security concerns; Data compliance issues with governance body; Regular innovation required |

---

## Task 4: Transition State of WhatsApp Pay

![Transition State Diagram](images/image4.png)

### Current State

- WhatsApp has over **2 billion users** worldwide as of today.
- It has become the primary means of electronic communication in multiple countries across multiple continents, including Latin America, the Indian subcontinent, and large parts of Europe and Africa.
- WhatsApp currently provides Text, Media, Voice and Video services to users globally.
- Today across the globe people are moving to digital payment services. Mobile wallets are in massive demand. So, WhatsApp needs to leverage its huge user base globally for money transactions, which will result in huge revenue.
- Hence, WhatsApp launched a feature in the existing app called **WhatsApp Pay** in Brazil alone.

### Future State

- WhatsApp will launch the Payment application in **India**.
- If WhatsApp Pay is a success in India, then WhatsApp will launch this new Pay feature to **the rest of the world**.

---

## 5. AS-IS & Future Process Map (Using Flowchart)

### AS-IS Process Map

![AS-IS Process Map](images/image5.png)

### Future Process Map

![Future Process Map](images/image6.png)

---

## 6. Scope of the WhatsApp Pay Feature

### Context Diagram for the WhatsApp Pay Feature

![Context Diagram](images/image7.png)

---

## 7. Main Features to be Developed

- Bank details – Credit card, Debit card details and QR codes can be updated in the application.
- User friendly & no need of entering details in multiple forms.
- Customers need access to add / update / modify / delete options for bank details in this system.
- Regulators — All the process and data should be visible to the team whenever required for checking the security and quality.
- Easy peer to peer payments.
- Users need not go to the bank or use wallets, bank apps, or NEFT to transfer money.
- It will be a one-click payment.

---

## 8. In-Scope & Out-Scope of the Software

### 8.1 In-Scope Requirements

- User sign up / sign in
- Adding bank account details
- Link debit/credit card details
- Setting up security pin to open the app & bank transactions
- Generating OTP for transaction confirmation
- Payment status notifications
- Payment transactions history reports
- Enabling QR code transactions
- Support multiple languages
- Enable the access to governing bodies for transactions
- Feedback submission
- Improved usability and scalability

### 8.2 Out-Of-Scope Requirements

- Non-registered users
- E-commerce feature will not be available
- Future interface options
- No wallet is in place; transactions will happen only through banks

---

## 9. Business Requirements – Functional and Non-Functional

### Business Requirements

- Have at least **1 million users** use WhatsApp Pay feature within the first **3 months** of launch.
- Over **1 year** of its launch **30% of user base** using WhatsApp Pay.

### Stakeholder Requirements

- **WhatsApp Management** – Need to append their customer base.
- **WhatsApp Customers** – Need a secure and user-friendly function to do the payment.
- **Bank, NPCI & Other Debit/Credit Card Providers** – Need to connect and give access to required data.
- **Help Desk** – Need access to customer data for checking feedback, quality, issues, errors etc.

### 9.1 Functional Business Requirements

- User Account registration and update bank details.
- Synchronize the account details with WhatsApp Pay payment receive or transfer system.
- Payment receives or send synchronization could happen through Direct Account Pay (Via Debit Card) or Valid Credit Card.
- Under the Settings menu, the user may access the Payment Account Details.
- Enable the users to revise their debit or credit card data in Payment Account Details; if a user wishes, they can erase their credit card information.
- To add new card information, click Add and fill out the form with the account holder's name, account number, IFSC code, and card validity term.
- The user's information would then be transferred to the bank's system, confirming and authenticating the user's card information. After obtaining authentication, the user's card will be linked to their WhatsApp account.
- Only users with at least one legitimate card connected to their WhatsApp account can make digital payments, and the transfer is limited to the WhatsApp user's contacts.
- Payment options in Different Methods — Payment in Chat Screen and Payment with QR Code.
- Enable customers to update feedback.
- Enable customers to generate the report.

### 9.2 Non-Functional Business Requirements

- The system should be expandable to accommodate more users.
- The system must be safe & maintain data security in transit and at rest — all transaction information should be end-to-end encrypted.
- The system performance should be within acceptable bounds. Scalability & Performance: Scalable for Different Languages.
- Compliance: NPCI & Reserve Bank compliances and policy.

---

## 10. Wireframes for the WhatsApp Pay Feature

![Wireframe 1](images/image8.png)

![Wireframe 2](images/image9.png)

![Wireframe 3](images/image10.png)

![Wireframe 4](images/image11.png)

![Wireframe 5](images/image12.png)

![Wireframe 6](images/image13.png)

---

*THANK YOU*
