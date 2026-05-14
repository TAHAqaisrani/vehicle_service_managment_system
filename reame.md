Viewed index.css:1-29

The **Vehicle Management System** is designed with a multi-role workflow that manages the entire lifecycle of a vehicle repair, from the initial booking to the final delivery.

### 🚗 Roles & Responsibilities

#### 1. **Service Advisor (The Coordinator)**
The Advisor acts as the bridge between the Customer and the Workshop. Their major responsibilities include:
*   **Job Card Creation**: Converting a customer's booking into a formal "Job Card."
*   **Inspection**: Conducting the initial vehicle inspection and adding preliminary notes.
*   **Resource Management**: Assigning a specific **Technician** to the job and selecting the appropriate **Service Package**.
*   **Cost Estimation**: Providing the customer with an estimated cost for the repairs.
*   **Approval Flow**: Reviewing jobs returned by technicians and moving them to the "Ready for Pickup" or "Delivered" stage.

#### 2. **Technician (The Specialist)**
The Technician is responsible for the actual mechanical work and status reporting:
*   **Work Execution**: Performing the repairs specified in the job card.
*   **Real-time Updates**: Updating the status of the job (e.g., *In Service*, *Waiting for Parts*).
*   **Logging**: Adding detailed "Work Notes" for every step taken, which the customer can see in their timeline.
*   **Communication**: Using the **"Return to Advisor"** status when work is completed or if they encounter an issue that requires the advisor's intervention.

#### 3. **Admin (The Supervisor)**
The Admin has high-level oversight and manages the platform's infrastructure:
*   **Personnel Management**: Creating and managing accounts for Advisors and Technicians.
*   **Business Settings**: Managing the available Service Packages and their base prices.
*   **System Overview**: Monitoring all active job cards, bookings, and financial totals across the center.
*   **Data Integrity**: Deleting or correcting records if errors occur.

#### 4. **Customer (The User)**
The Customer interacts with the system to get their vehicle serviced:
*   **Booking**: Scheduling a service appointment through their dashboard.
*   **Real-time Tracking**: Watching the "Repair Timeline" to see exactly what stage their vehicle is in.
*   **Transparency**: Reading technician notes and viewing the breakdown of estimated vs. actual costs.
*   **History**: Accessing past service records and downloading invoices.

---

### 🔄 The Standard Workflow (The "Flow")

1.  **Booking**: A **Customer** submits a booking with their vehicle details and reported issues.
2.  **Reception**: The **Service Advisor** sees the booking and creates a **Job Card**. They assign a **Technician** and set an initial estimated cost.
3.  **Repair Phase**: The **Technician** picks up the job from their queue. They update the status to *In Service*. Every time they save a note, a "Repair Log" is created.
4.  **Collaboration**: If the Technician needs parts, they set the status to *Waiting for Parts*. Once finished, they click **"Return to Advisor"**.
5.  **Completion**: The **Service Advisor** reviews the technician's work, updates the *Actual Cost*, and sets the status to *Ready for Pickup*.
6.  **Delivery**: When the customer arrives, the Advisor marks the job as *Delivered*, and an **Invoice** is finalized.
7.  **Real-time Feedback**: Throughout this entire process, the **Customer** can refresh their dashboard to see the progress reflected on their **Live Timeline**.