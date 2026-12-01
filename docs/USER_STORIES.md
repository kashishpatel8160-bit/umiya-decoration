# User Stories - Umiya Decoration (UD)

Is document me saare features ko Event Manager (User) ke nazariye se likha gaya hai.

Format:
> **Ek [User Role] ke roop me,**  
> **Mujhe [kya suvidha chahiye],**  
> **Taaki [mera kya fayda ho ya konsi problem solve ho].**

---

## Epic 1: Login & Suraksha (Authentication)

### US-1.1: Direct Login
- **Story:** Ek **Event Manager** ke roop me,  
  Mujhe apne email aur password se login karne ki suvidha chahiye,  
  **Taaki** sirf meri team hi mere business ka confidential data dekh sake.




### US-1.2: Safe Logout
- **Story:** Ek **Event Manager** ke roop me,  
  Mujhe kaam khatam hone ke baad 1-click me logout karne ka option chahiye,  
  **Taaki** koi dusra person mera account galti se access na kar sake.

---

## Epic 2: Material / Stock Management (Godown Ka Hisaab)

### US-2.1: Samaan Add Karna
- **Story:** Ek **Event Manager** ke roop me,  
  Mujhe apne godown ka naya saman (naam aur total pieces/quantity) add karne ki suvidha chahiye,  
  **Taaki** mujhe pata rahe ki mere paas kul kitna stock hai.

### US-2.2: Samaan Ki List Dekhna
- **Story:** Ek **Event Manager** ke roop me,  
  Mujhe ek hi jagah par saare materials aur unki available quantity ki list dekhni hai,  
  **Taaki** mujhe bar-bar godown ja kar physical check na karna pade.

### US-2.3: Stock Update (Edit) Karna
- **Story:** Ek **Event Manager** ke roop me,  
  Mujhe kisi material ki quantity badhane ya ghatane ka option chahiye,  
  **Taaki** jab main naya saman khareedu ya koi saman purana ho jaye to system me sahi count rahe.
  

### US-2.4: Kharab Samaan Delete Karna
- **Story:** Ek **Event Manager** ke roop me,  
  Mujhe bekar ya scrap ho chuke items ko delete karne ki suvidha chahiye,  
  **Taaki** meri material list clean aur updated rahe.

---

## Epic 3: Order Management (Event Booking)

### US-3.1: Naya Order Create Karna
- **Story:** Ek **Event Manager** ke roop me,  
  Mujhe customer ka naam, phone number, event date, venue aur required saman select karke order save karne ka form chahiye,  
  **Taaki** diary me likhe bina sari details system me store ho jayein.

### US-3.2: Order Me Multiple Samaan Jodna
- **Story:** Ek **Event Manager** ke roop me,  
  Mujhe ek hi order me alag-alag tarah ke materials unki quantity ke sath jodane ka option chahiye (jaise: 100 Chairs, 1 Stage, 10 Halogen Lights),  
  **Taaki** event ka pura decoration setup ek hi order me record ho sake.

### US-3.3: Purane Orders Ki List Dekhna
- **Story:** Ek **Event Manager** ke roop me,  
  Mujhe aane wale aur purane sabhi orders ki list dekhne ki suvidha chahiye,  
  **Taaki** main customer se baat karte waqt unka order fatafat dhoondh saku.

---

## Epic 4: Smart Warnings (Clash Aur Shortage Se Bachav)

### US-4.1: Same Date Overlap Alert
- **Story:** Ek **Event Manager** ke roop me,  
  Jab main naya order create karu aur usi date par pehle se koi dusra event booked ho, to mujhe screen par turant yellow warning dikhni chahiye,  
  **Taaki** mujhe pehle se pata chal jaye ki us din 2 jagah kaam chalega aur main double-booking se satark rahu.

### US-4.2: Material Shortage Alert
- **Story:** Ek **Event Manager** ke roop me,  
  Agar kisi date par 2 events ki requirement milakar mere godown stock se zyada ho rahi ho, to mujhe red color me saaf warning dikhni chahiye ki kaunsa saman kitna kam pad raha hai,  
  **Taaki** main last moment ki afra-tafri se bach saku aur pehle se bahar se rent par arrangement kar saku.

### US-4.3: Alert ke Baad Bhi Order Save Karna (Override)
- **Story:** Ek **Event Manager** ke roop me,  
  Warning dekhne ke baad bhi mujhe "Proceed Anyway" karke order book karne ka haq chahiye,  
  **Taaki** agar main bahar se saman laane ka jugaad kar sakta hu to mera customer haath se na nikle.

---

## Epic 5: Calendar Dashboard (Schedule View)

### US-5.1: Monthly Calendar Par Orders Dekhna
- **Story:** Ek **Event Manager** ke roop me,  
  Mujhe ek visual calendar view chahiye jahan har date par booked orders pill/badge ke roop me dikhein,  
  **Taaki** mujhe ek nazar me pata chale ki kaunsi dates busy hain aur kaunsi dates khali hain.

### US-5.2: Calendar Pill Se Quick Details Dekhna
- **Story:** Ek **Event Manager** ke roop me,  
  Jab main calendar ke kisi order pill par click karu to mujhe turant us event ke client aur saman ki details dikhein,  
  **Taaki** mujhe order dhoondhne ke liye alag se page search na karna pade.

---

## Epic 6: Multi-Tenant Readiness (Future Expansion)

### US-6.1: Alag Organization Ka Data Secure Rehna
- **Story:** Ek **Business Owner** ke roop me,  
  Mujhe chahiye ki mere "Umiya Decoration" ka stock aur orders kisi dusri agency (jaise "Maruti Decoration") ko na dikhe,  
  **Taaki** mera business data private aur safe rahe.
