# Acceptance Criteria (Kaam Pura Hone Ki Shartein) - Umiya Decoration (UD)

Is document me bataya gaya hai ki koi bhi feature kab **"Done" (Pura)** mana jayega. Tester aur developer is checklist ko follow karenge.

---

## 1. Login Page (Pravesh Screen)

- [ ] **AC-1.1:** Login page par sirf 2 input fields hone chahiye: `Email` aur `Password`, aur ek `Login` button.
- [ ] **AC-1.2:** Agar user galat email ya galat password daale, to screen par red message aana chahiye: *"Invalid email or password"*. Page crash nahi hona chahiye.
- [ ] **AC-1.3:** Sahi email aur password daalne par user bina kisi delay ke Calendar Dashboard page par pahunche.
- [ ] **AC-1.4:** Dashboard ke top/sidebar me `Logout` button hona chahiye. Logout dabane par user wapas login page par chala jaye aur back button dabane par bina login dashboard na khule.
- [ ] **AC-1.5:** Database me pehle se seeded user account (jaise `admin@umiyadecoration.com`) se login successful hona chahiye.

---

## 2. Material CRUD (Godown Ka Saman)

- [ ] **AC-2.1 (Add Material):**
  - Form me `Material Name` aur `Total Quantity` enter karke "Save" dabane par naya saman list me judna chahiye.
  - Empty name ya quantity negative (-1) daalne par form submit nahi hona chahiye.
- [ ] **AC-2.2 (View List):**
  - Materials page par ek table dikhegi jisme: Item ID/Sr.No, Name, Total Quantity aur Action buttons (Edit/Delete) honge.
- [ ] **AC-2.3 (Edit Material):**
  - "Edit" button dabane par modal/form me purani details pre-filled aani chahiye.
  - Quantity update karke "Update" dabane par list me nayi quantity turant dikhni chahiye.
- [ ] **AC-2.4 (Delete Material):**
  - "Delete" button dabane par confirmation pop-up aana chahiye: *"Kya aap sach me ye item delete karna chahte hain?"*.
  - Confirm karne par item table se gayab ho jana chahiye.

---

## 3. Order Management (Order Banana Aur Dekhna)

- [ ] **AC-3.1 (Form Fields):**
  - Order form me ye mandatory fields hone chahiye:
    - Client Name (Text)
    - Client Phone (Numbers)
    - Event Date (Date Picker)
    - Venue (Text)
    - Material Selector (Dropdown + Quantity input)
- [ ] **AC-3.2 (Multiple Materials):**
  - Manager ek order me "Add More Material" button dabakar 1 se zyada items jod sake (jaise 50 Chairs + 2 Stage Sofas).
- [ ] **AC-3.3 (Order Save):**
  - Sabhi details bharne ke baad "Save Order" dabane par success message aana chahiye aur order database me save hona chahiye.
- [ ] **AC-3.4 (Order List):**
  - Orders list page par aane wale sabhi booked orders date-wise sorted dikhne chahiye.

---

## 4. Smart Warnings (Date Overlap Aur Stock Shortage Check)

### Scenario A: Date Overlap Warning
- [ ] **AC-4.1:** 
  - **Maan lo (Given):** Date `25-Nov-2026` par pehle se ek order "Ramesh Bhai Wedding" booked hai.
  - **Jab (When):** Manager naya order banate waqt wahi date `25-Nov-2026` select karta hai.
  - **To (Then):** Screen par turant ek **Yellow Warning Box** aana chahiye:
    > *"Dhyan dein! Is date par pehle se 'Ramesh Bhai Wedding' ka order booked hai."*

### Scenario B: Material Shortage Warning
- [ ] **AC-4.2:** 
  - **Maan lo (Given):** Godown me total "VIP Sofa" = **5** available hain.
  - Pehle se booked order me **3** VIP Sofa lage hue hain.
  - **Jab (When):** Naye order me usi date ke liye manager **3** VIP Sofa add karta hai (Total requirement = 3 + 3 = 6).
  - **To (Then):** Screen par ek **Red Alert Box** aana chahiye:
    > *"Warning: 'VIP Sofa' kam pad raha hai! Godown me sirf 5 hain, jabki is date ki total requirement 6 hai (Shortage: 1)."*

### Scenario C: Warning ke Baad Bhi Order Save (Manager Override)
- [ ] **AC-4.3:** 
  - Warning aane par form freeze ya block nahi hoga.
  - Manager ko do options milenge:
    1. **"Change Details"** (Date ya quantity change karne ke liye).
    2. **"Proceed Anyway"** (Warning ignore karke save karne ke liye).
  - "Proceed Anyway" dabane par order successfully save ho jana chahiye.

---

## 5. Calendar View (Mahine Ka Schedule)

- [ ] **AC-5.1:** Calendar page par current month ka calendar (Monday to Sunday grid) display hona chahiye.
- [ ] **AC-5.2:** Jis date par koi order hai, us date cell ke andar ek **Pill Icon / Badge** dikhna chahiye (jaise `Wedding - Sharma`).
- [ ] **AC-5.3:** Agar ek hi date par 2 orders hain, to dono ke alag-alag pills dikhne chahiye.
- [ ] **AC-5.4:** Pill par click karne par ek popup modal khulna chahiye jisme:
  - Event Name / Client Name
  - Phone Number
  - Venue
  - Required Materials aur unki quantity
- [ ] **AC-5.5:** Calendar me "Previous Month" aur "Next Month" ke buttons se mahina aage-piche karne par sahi dates aur unke orders load hone chahiye.

---

## 6. Multi-Tenant Foundation (Data Security)

- [ ] **AC-6.1:** Jab user login kare, to system session me uska `organization_id` save hona chahiye.
- [ ] **AC-6.2:** Materials aur Orders query karte waqt sirf wahi data aana chahiye jiska `organization_id` user ke organization se match kare.
- [ ] **AC-6.3:** Agar future me test ke liye ek aur organization create kiya jaye (e.g., "Maruti Decoration"), to "Umiya Decoration" ke user ko Maruti Decoration ka koi bhi saman ya order nahi dikhna chahiye.
