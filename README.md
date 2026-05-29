# Nutanix Certified Professional – Unified Storage (NCP-US v6.5) Free Sample Questions

Prepare for the **Nutanix Certified Professional – Unified Storage** exam with these **free practice questions** covering key topics tested on the real exam.
*Need more? [Get the full question bank](https://mockingowl.com/exams/nutanix/ncp-us-v6-5/).*

## Sample Questions

### Question 1

What is the binary image extension of File Analytics?

- A) ISO
- B) QCOW2
- C) JSON
- D) VMDK

<details>
<summary>Click to reveal answer</summary>

**Answer: B) QCOW2**
</details>

---

### Question 2

An existing Objects bucket was created for backups with these requirements:

WORM policy of one year -

Versioning policy of one year -

Lifecycle policy of three years -
A recent audit has reported a compliance failure. Data that should be retained for three years has been deleted prematurely.
How should the administrator resolve the compliance failure within Objects?

- A) Recreate a new bucket with the retention policy of three years
- B) Modify the existing bucket versioning policy from one year to three years
- C) Create a tiering policy to store deleted data on cold storage for three years
- D) Modify the existing bucket WORM policy from one year to three years

<details>
<summary>Click to reveal answer</summary>

**Answer: D) Modify the existing bucket WORM policy from one year to three years**
</details>

---

### Question 3

Which Nutanix Unified Storage capability allows for monitoring usage for all Files deployments globally?

- A) Files Manager
- B) Data Lens
- C) Nutanix Cloud Manager
- D) File Analytics

<details>
<summary>Click to reveal answer</summary>

**Answer: B) Data Lens**
</details>

---

### Question 4

An administrator is tasked with creating an Objects store with the following settings:
Medium Performance (around 10,000 requests per second)
10 TiB capacity

Versioning disabled -

Hosted on an AHV cluster -
Immediately after creation, the administrator is asked to change the name of Objects store.
How will the administrator achieve this request?

- A) Delete and recreate a new Objects store with the updated name
- B) The Objects store can only be renamed if hosted on ESXi
- C) Enable versioning and then rename the Objects store, disable versioning
- D) Update the name of the Objects store by using a CORS XML file

<details>
<summary>Click to reveal answer</summary>

**Answer: A) Delete and recreate a new Objects store with the updated name**
</details>

---

### Question 5

Which action is required to allow the deletion of file server audit data in Data Lens?

- A) Update the data retention period
- B) Configure the audit trail target
- C) Enable the File Server
- D) Disable the File Server

<details>
<summary>Click to reveal answer</summary>

**Answer: D) Disable the File Server**
</details>

---

### Question 6

An administrator is having difficulty enabling Data Lens for a file server.
What is the most likely cause of this issue?

- A) The file server is in a Protection Domain
- B) SSR is enabled on the file server
- C) The file server has been cloned
- D) The file server has blacklisted file types

<details>
<summary>Click to reveal answer</summary>

**Answer: C) The file server has been cloned**
</details>

---

### Question 7

An administrator needs to protect a Files cluster with unique policies for different shares.
How should the administrator meet this requirement?

- A) Create a protection domain in the Data Protection view in Prism Element
- B) Configure data protection policies in File Server view in Prism Element
- C) Create a protection domain in the Data Protection view in Prism Central
- D) Configure data protection policies in Files view in Prism Central

<details>
<summary>Click to reveal answer</summary>

**Answer: C) Create a protection domain in the Data Protection view in Prism Central**
</details>

---

### Question 8

Which two platforms are currently supported for Smart Tiering? (Choose two.)

- A) Google Cloud Storage
- B) Azure Blob
- C) AWS Standard
- D) Wasabi

<details>
<summary>Click to reveal answer</summary>

**Answer: B) Azure Blob and D) Wasabi**
</details>

---

### Question 9

An administrator created a bucket for an upcoming project where internal users as well as an outside consultant will be uploading data via Object Browser. The administrator needs to provide both internal and consultant access to the same bucket.
The organization would like to prevent internal access to the consultant, based on their security policy.
Which two items are required to fulfill this requirement? (Choose two.)

- A) Generate access keys using third-party software
- B) Install third-party software for bucket access to all users
- C) Configure Directory Services under the Access Keys section
- D) Generate access keys based on directory and email-based users

<details>
<summary>Click to reveal answer</summary>

**Answer: C) Configure Directory Services under the Access Keys section and D) Generate access keys based on directory and email-based users**
</details>

---

### Question 10

What are two network requirements for a four-node FSVM deployment? (Choose two.)

- A) Five available IP addresses on the Storage network
- B) Four available IP addresses on the Storage network
- C) Four available IP addresses on the Client network
- D) Five available IP addresses on the Client network

<details>
<summary>Click to reveal answer</summary>

**Answer: A) Five available IP addresses on the Storage network and C) Four available IP addresses on the Client network**
</details>

---

### Question 11

An administrator has performed an AOS upgrade, but noticed that the compression on containers is not happening.
What is the delay before compression begins on the Files container?

- A) 30 minutes
- B) 60 minutes
- C) 12 hours
- D) 24 hours

<details>
<summary>Click to reveal answer</summary>

**Answer: B) 60 minutes**
</details>

---

### Question 12

Life Cycle Manager must have compatible versions of which two components before installing or upgrading Files? (Choose two.)

- A) Acropolis Operating System
- B) File Server Module
- C) Active Directory Services
- D) Nutanix Cluster Check

<details>
<summary>Click to reveal answer</summary>

**Answer: A) Acropolis Operating System and B) File Server Module**
</details>

---

### Question 13

What is a prerequisite for deploying Smart DR?

- A) Requires one-to-many shares
- B) The primary and recovery file servers must have the same domain name
- C) Open TCP port 7515 on all client network IPs (uni-directionally on the source and recovery file servers)
- D) The Files Manager must have at least three file servers

<details>
<summary>Click to reveal answer</summary>

**Answer: B) The primary and recovery file servers must have the same domain name**
</details>

---

### Question 14

What process is initiated when a share is protected for the first time?

- A) local snapshot is created for the share
- B) remote snapshot is created for the share
- C) The share is created on the recovery site with a similar configuration
- D) Share data movement is started to the recovery site

<details>
<summary>Click to reveal answer</summary>

**Answer: D) Share data movement is started to the recovery site**
</details>

---

### Question 15

An administrator has discovered that File server services are down on a cluster.
Which service should the administrator investigate for this issue?

- A) cassandra
- B) insights_collector
- C) minerva_nvm
- D) sys_stats_server

<details>
<summary>Click to reveal answer</summary>

**Answer: C) minerva_nvm**
</details>

---

## Practice Simulation

Test yourself under real exam conditions with a timed practice test:

▶️ [**Launch NCP-US v6.5 Practice Simulator**](https://mockingowl.com/exams/nutanix/ncp-us-v6-5/practice-test/)

## Full Question Bank

Ready to pass? Get the complete exam with hundreds of questions, detailed explanations, and performance tracking:

📦 [**Purchase Full NCP-US v6.5 Exam**](https://mockingowl.com/exams/nutanix/ncp-us-v6-5/)

---

*NCP-US v6.5 practice test, Nutanix unified storage, NCP-US exam, Nutanix storage certification, Nutanix NCP-US*
