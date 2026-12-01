# Product Requirements Document (PRD) - Umiya Decoration (UD)

## 1. Project Overview (Project ka Parichay)
**Umiya Decoration (UD)** ek simple web application hai jo event decorators aur event managers ke liye banayi ja rahi hai. 
Iska main maksad event manager ke daily kaam ko aasan banana hai — jaise unke godown me kitna material (stock) bacha hai, kitne orders book hue hain, kis date pe kaunsa material kahan use ho raha hai, aur calendar par sab kuch saaf dikhana..

---

## 2. Problem Statement (Asli Problem Kya Hai?)
Event decoration business me aksar ye problems aati hain:
1. **Date Clash:** Ek hi date par 2 ya usse jyada events book ho jaate hain aur manager ko baad me pata chalta hai.
2. **Material Shortage:** Same date pe 2 events me same decoration material (jaise mandap setup, lights, sofa, flowers) chahiye hota hai, lekin godown me utna stock nahi hota. Isse last moment par client ke samne image kharab hoti hai.
3. **Manual / Diary Ka Jhanjhat:** Diary ya notebook me hisaab rakhne se stock update nahi rehta aur bhool hone ke chances rehte hain.
4. **Calendar View Na Hona:** Mahine bhar ka schedule ek nazar me dekhna mushkil hota hai.

---

## 3. Product Goals (Is App Ka Maksad)
- **Central Stock Tracker:** Godown ka har item system me listed rahe aur current quantity pata rahe.
- **Smart Order Booking:** Naya order lete waqt system automatically check karega ki us date pe koi clash to nahi hai.
- **Advance Warning:** Agar date overlap ho ya material kam pad raha ho, to turant manager ko screen pe warning dikhaye.
- **Calendar View:** Pura mahina calendar par dikhe, jisme dates ke upar colored pills me orders dikhein.
- **Multi-Tenant Ready:** Abhi "Umiya Decoration" ke liye banega, par future me dusre decoration businesses (jaise "Maruti Decoration") ke liye bhi bina naya code likhe alag account banaya ja sake.

---

## 4. Target Users (Ye App Kaun Use Karega?)
- **Primary User:** Event Decorator / Event Business Owner / Manager jo orders book karta hai aur godown ka saman manage karta hai.
- **System Admin:** Wo person jo naya organization/client setup karega aur unhe login credentials dega.

---

## 5. Core Features (Mukhya Features)

### 5.1. Simple Login (Pravesh)
- Super simple login page hoga jahan User apna Email aur Password daal kar login karega.
- Registration page public nahi hoga; pehle se database me entry karke credentials client ko diye jayenge.

### 5.2. Material / Stock Management (Godown Ka Saman)
- Har material ka naam aur total available quantity add karne ki suvidha.
- Items ko edit karna (jaise naya saman khareeda to quantity badhana).
- Item delete karna (agar saman kharab ho gaya ya dispose kar diya).
- Sabhi materials ki list dekhna.

### 5.3. Order Management (Order Lena Aur Manage Karna)
- Naya order create karna:
  - Client ka Naam, Mobile number, Event Venue (jagah).
  - Event Start Date aur End Date.
  - Kaun-kaun sa material kitni quantity me is event me lagega.
- Saved orders ki list dekhna aur status check karna.

### 5.4. Smart Warnings (Alert System)
- **Warning 1 - Date Overlap:** Agar naye order ki date kisi purane booked order se takra rahi hai, to system warning dega: *"Dhyan dein! Is date par pehle se order booked hai."*
- **Warning 2 - Stock Shortfall:** Agar date overlap ho rahi hai aur dono orders ka milakar koi material stock se zyada chahiye, to system warning dega: *"Alert! Is date par [Item Name] kam pad raha hai. Required: X, Available: Y."*
- Manager warning dekh kar bhi decide kar sakta hai ki bahar se rent pe laakar order lena hai ya cancel karna hai.

### 5.5. Calendar Dashboard (Mahine Ka Schedule)
- Ek clean calendar view dikhega.
- Jis date par order booked hoga, wahan date box me **Pill Icon / Badge** dikhega (jaise `Wedding - Sharma ji`).
- Pill par click karne se us din ke saare orders aur material ki details open ho jayengi.

### 5.6. Multi-Tenant Ready Architecture (Bhavishya Ki Taiyari)
- Har record (User, Material, Order) ke sath ek `organization_id` juda hoga.
- Abhi ke liye default organization "Umiya Decoration" rahega. Future me jab "Maruti Decoration" aayega, to unka data alag rahega aur aapas me mix nahi hoga.

---

## 6. Non-Goals (Abhi Version 1 Me Kya Nahi Hoga)
- Online customer payment gateway ya online customer self-booking abhi nahi hoga.
- Complex GST invoice generation v1 me nahi hoga.
- Automated SMS / WhatsApp notification v1 me nahi hoga (future scope).

---

## 7. Success Metrics (Kamyabi Kaise Measure Hogi?)
- Date clash ya material short hone ki wajah se zero failed events.
- Diary likhne ka time 80% kam ho jana.
- Event manager ko 5 second ke andar pata chal jana ki kisi particular date pe material free hai ya nahi.
