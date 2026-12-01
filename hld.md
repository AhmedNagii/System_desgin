# Design a URL Shortener (HLD)

---

## Part 1: Requirements

### 1. Functional Requirements

| # | Requirement | Description |
|---|-------------|-------------|
| FR1 | Create short link | user should be able to convert link to a shorter one  |
| FR2 | User Authentication | user should be able to create an account |
| FR3 | Save user history| users can save links they converted earlier  |
| FR4 | search and filter  | user can search and filter his list of urls|
| FR5 | custom alias| user can customize the link |

### 2. Non-Functional Requirements

| # | Requirement | Measurable target | Why it matters |
|---|-------------|-------------------|----------------|
| NFR1 | redirect link time | 100ms | it is one of the main functionality we provide to the user needs to take reasonable time frame|
| NFR2 | website main page loading | 1s max| important for irregular users to avoid losing them to other competitors|
| NFR3 | availability | 99.9% | it main part of the service that the user can use the link at any time expected to work  |
| NFR4 |Scalability / Throughput | Handle 4,000 read RPS average and 12,000 read RPS at peak| |
| NFR5 | | | |


---


### Assumptions
- New URLs: 100M / month
- Read:Write ratio: 100:1
- Record size: ~500 bytes
- Retention: 5 years
- Seconds per month: ___

### 1. Requests per Second

**Write RPS**
```
100M / (30 days × 24 h × 3600 s) = 38.5
```

**Read RPS**
```
38.5 × 100 = 3800
```

**Peak traffic (optional, e.g. ×2 or ×3):** ___

### 2. Storage (5 years)

```
Total URLs = 100M × 12 × 5 = 6B 
Storage    = 6B  × 500 bytes = 3 TB
```

**Source(s) I used for the record size / research:** 

### 3. Bandwidth

**Incoming (writes)**
```
38.5 × 500 bytes =  19.25 KB/s
```

**Outgoing (reads)**
```
3800 × 500 bytes = 1,900 KB/s
```
---

## Part 3: High Level Design

### 1. HLD Diagram
![alt text](<Screenshot 2026-12-01 185630.png>)
<!-- Insert diagram here -->

### 2. Request Flows

**Create short URL**
![alt text](<Screenshot 2026-12-01 185634.png>)
**Redirect**
![alt text](<Screenshot 2026-12-01 185644.png>)
### 3. Component Roles

| Component | Role |
|-----------|------|
| load balancer | maintain 99.9 avalibalety and balance the load between the servers  |
| App server| it will have our business logic and rules |
| Auth service| Authenticate user from third party services (ex:google)|
| cache| cache the most requested urls and recent request for faster response |
| database| save user accounts and their data|
| Message Queue| Handle request load to avoid losing requests or users spike usages|
| worker| handle all the operation that does not impact the user directly like clean unused data delete expired data etc...|


## Part 4: Design Questions

### 1. How will you generate unique short codes (hash vs counter vs pre-generated keys)? What are the trade-offs?

**Answer:**
I will use counter 

**Justification / Trade-offs:**
easy to maintenance  we can use centralized operation to avoid duplicate between servers like each server could use range of numbers or has unique increment like odd and even numbers 

trade offs predictable / we can use secrets to be less impactful also if server is stopped we can lose the counter in this case we can be maintained last updated counter in different place from the server 

---

### 2. SQL or NoSQL for storage, and why?
 
**Answer:**   NoSQL

**Justification / Trade-offs:**

easy to scale we do not have complex relations also The schema is flexible for optional columns 

---

### 3. Where does caching fit, and what eviction policy would you use?

**Answer:** the caching should fit in the app server 

**Justification:**

We need to check if the short link is available in the cache before check the database we can keep it update after each hit and we have an expiry date should be invalidate after the expiry data is no longer requested

---

### 4. What is the single point of failure in your design, and how do you remove it?

**Answer:** Load Balancer and database

**How to remove it:**

load balancer we can have (Active-Passive) if one fail the other should be active 
database we can have a replica in case the main one is failed