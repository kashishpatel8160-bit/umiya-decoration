# Software Requirements Specification (SRS) - Umiya Decoration (UD)

## 1. Introduction (Parichay)

### 1.1 Purpose (Uddeshya)
Is document ka uddeshya "Umiya Decoration (UD)" web application ke sare functional aur technical requirements ko aasan bhasha me define karna hai. Isse developers, testers, aur project owner sabhi ek hi page par rahenge.


### 1.2 System Scope (System Ka Dayra)
Ye application ek internal business tool hai jo decoration managers ko inventory (material stock) track karne, orders book karne, dates ke clash check karne aur calendar view dekhne me madad karti hai.

---

## 2. User Roles & Permissions (User Ke Types)

| Role | Kaun Hoga? | Kya Kar Sakta Hai? |
| :--- | :--- | :--- |
| **Super Admin / DB Admin** | Technical Person | Database me direct entry karke new organization aur unka user email/password banayega. |
| **Business Manager (Client)** | Umiya Decoration ka owner/manager | Login karega, materials add/edit karega, orders banayega, warnings dekhega aur calendar check karega. |

---

## 3. Functional Requirements (App Kya-Kya Karegi)

### Module 1: Login & Authentication (Surakshit Pravesh)
- **FR-1.1:** System me ek login form hoga jahan `Email` aur `Password` daalna hoga.
- **FR-1.2:** Galat email ya password par saaf error message aayega ("Invalid email or password").
- **FR-1.3:** Sahi login hone par user seedha Dashboard / Calendar page par redirect ho jayega.
- **FR-1.4:** Logout button par click karne se session safely band ho jayega.
- **FR-1.5:** Koi public sign-up ya register page nahi hoga. Credentials backend/database se issue honge.

### Module 2: Material / Inventory Management (Godown Ka Hisaab)
- **FR-2.1 (Add Material):** Manager naya material add kar sakega:
  - Material Name (jaise "Red Carpet", "Stage Sofa", "Fairy Lights 50m")
  - Total Quantity (Kitne pieces/units godown me available hain)
  - Unit (jaise Pieces, Meters, Sets - optional simple field)
- **FR-2.2 (View Materials):** Manager ek table me saare materials aur unki total quantity dekh sakega.
- **FR-2.3 (Edit Material):** Kisi bhi material ka naam ya quantity update kar sakega.
- **FR-2.4 (Delete Material):** Jo material ab use me nahi hai use delete kar sakega.

### Module 3: Order Management (Event Order Booking)
- **FR-3.1 (Create Order):** Manager naya order form bhar sakega:
  - Client Name (Grahak ka naam)
  - Client Phone (Mobile number)
  - Event Name / Type (jaise Birthday, Wedding, Reception)
  - Event Start Date & Time
  - Event End Date & Time
  - Venue Address (Kahan event hona hai)
  - Materials Required: Dropdown se material select karega aur kitni quantity chahiye wo enter karega (multiple materials add kar sakta hai).
- **FR-3.2 (Order List):** Saare orders ek list me dikhenge jisme client name, date, aur venue dikhega.
- **FR-3.3 (Order Details):** Kisi bhi order par click karke usme kaunse materials booked hain wo dekha ja sakega.
- **FR-3.4 (Edit/Cancel Order):** Order details update ki ja sakegi ya order cancel kiya ja sakega.

### Module 4: Conflict & Warning System (Clash Check Logic)
- **FR-4.1 (Date Overlap Check):**
  - Jab manager naya order create ya edit karega, system check karega: *Kya is selected date range me pehle se koi confirmed order exist karta hai?*
  - Agar haan, to ek **Yellow Warning Box** dikhayega:
    > "Dhyan dein: Is date par pehle se [Order Name/Client Name] ka order schedule hai."
- **FR-4.2 (Material Shortage Check):**
  - Agar date overlap ho rahi hai, to system check karega:
    $$\text{Total Required} = \text{Existing Orders me Booked Quantity} + \text{Naye Order ki Required Quantity}$$
  - Agar $\text{Total Required} > \text{Godown me Available Quantity}$, to system ek **Red Alert Box** dikhayega:
    > "Warning: [Material Name] kam pad raha hai! Godown me sirf [X] available hai, jabki total requirement [Y] hai."
- **FR-4.3 (Soft Block vs Hard Block):** Manager warning dekhne ke baad bhi chahe to "Proceed Anyway" dabakar order save kar sakta hai (kyunki kabhi kabhi decorators bahar se rent par samaan manage kar lete hain).

### Module 5: Calendar View (Mahine Ka Dashboard)
- **FR-5.1:** Ek clean monthly calendar view show hoga.
- **FR-5.2:** Jis date par order booked hoga, us din ke cell me ek **Pill / Badge** dikhega jisme event name ya client name likha hoga.
- **FR-5.3:** Pill par click karte hi ek simple popup/modal khulega jisme order ki details aur booked materials dikhenge.
- **FR-5.4:** Month change karne ke liye Next/Previous buttons honge.

### Module 6: Multi-Tenant Foundation (Data Alag Rakhne Ki Vyavastha)
- **FR-6.1:** Database me har table me `organization_id` column hoga.
- **FR-6.2:** "Umiya Decoration" ke login se sirf Umiya ka material aur orders dikhenge.
- **FR-6.3:** Future me jab naya client (jaise "Maruti Decoration") banaya jayega, unka data Umiya Decoration ko kabhi nahi dikhega.

---

## 4. Simple Data Model (Data Kaise Save Hoga)

1. **Organization (Vyapar):**
   - `id`, `name` (jaise "Umiya Decoration"), `created_at`
2. **User (Manager):**
   - `id`, `organization_id`, `email`, `password_hash`, `name`
3. **Material (Saman):**
   - `id`, `organization_id`, `name`, `total_quantity`, `unit`
4. **Order (Event):**
   - `id`, `organization_id`, `client_name`, `client_phone`, `event_type`, `venue`, `start_date`, `end_date`, `notes`
5. **OrderItem (Order me kaunsa saman):**
   - `id`, `order_id`, `material_id`, `quantity_required`

---

## 5. Non-Functional Requirements (Performance & Security)
- **Simplicity:** Screen par koi confusing technical buttons nahi honge. Bhasha aur labels aasan honge.
- **Speed:** Warning calculation aur calendar load hone me 1-2 second se zyada time nahi lagna chahiye.
- **Mobile Friendly:** Web app mobile phone aur laptop dono ke screen par theek se dikhni chahiye, kyunki manager aksar field par rehta hai.
- **Reliability:** Data loss nahi hona chahiye; order save hone par confirmation message aana chahiye.
