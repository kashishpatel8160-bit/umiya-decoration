# User Flows - Umiya Decoration (UD)

Is document me bataya gaya hai ki event manager app ke sath step-by-step kaise interact karega.

---

## Flow 1: Login Flow (App Me Ghusna)

**Maksad:** User ka surakshit tareeqe se system me login hona.

```
[Start]
   │
   ▼
[Browser me App Open Karo]
   │
   ▼
[Login Screen Dikhayi Degi]
   │
   ▼
[Email & Password Enter Karo]
   │
   ├──▶ [Galat Details?] ──▶ [Error Message: "Invalid email or password"] ──▶ [Wapas Try Karo]
   │
   └──▶ [Sahi Details?] ──▶ [Session Create Hoga] ──▶ [Redirect to Calendar Dashboard]
```

### Steps:
1. Manager ko admin se email aur password milta hai.
2. Manager app open karta hai aur credentials enter karta hai.
3. Sahi details par manager seedha main Calendar Dashboard par pahunchta hai.

---

## Flow 2: Material / Inventory Setup Flow (Godown Ka Saman Add Karna)

**Maksad:** Apne godown ka saara saman system me register karna taaki aage orders me use ho sake.

```
[Dashboard / Sidebar]
   │
   ▼
["Materials" Page Par Click Karo]
   │
   ▼
[Material List Table Dikhayi Degi]
   │
   ▼
["+ Add Material" Button Dabao]
   │
   ▼
[Popup / Form Khulega]
   │
   ▼
[Enter Karo: Naam (jaise 'Sofa Stage 3 Seater'), Total Quantity (jaise '4')]
   │
   ▼
["Save" Button Dabao]
   │
   ▼
[System Data Save Karega & List Refresh Hogi] ──▶ [Material List me Naya Item Dikh Jayega]
```

### Actions:
- **Edit:** Kisi item ke samne "Edit" dabakar quantity ya naam badal sakte hain.
- **Delete:** Agar koi item toot gaya ya bech diya to "Delete" dabakar hata sakte hain (confirmation mangega).

---

## Flow 3: Order Booking & Smart Conflict Flow (Naya Order Book Karna)

**Maksad:** Event ka naya order banana, clash check karna aur material reserve karna.

```
[Start Order Booking]
   │
   ▼
["Orders" Page par jao ya Calendar se "New Order" dabao]
   │
   ▼
[Order Form Bharo: Client Name, Phone, Venue, Event Date]
   │
   ▼
[Add Materials: List se select karo aur quantity enter karo]
   │
   ▼
[System Background Check Chalaega]:
   │
   ├──▶ Case A: Koi Clash Nahi Hai (Date Free, Stock Sufficient)
   │       └──▶ Direct "Save Order" Button Ready
   │
   ├──▶ Case B: Date Overlap Mili (Same date pe pehle se order hai)
   │       └──▶ Yellow Alert: "Warning! Is date par pehle se [Client X] ka order hai"
   │
   └──▶ Case C: Material Shortage Mili (Dono order milakar stock kam pad raha hai)
           └──▶ Red Alert: "Warning! [Item Name] kam pad raha hai. Need: 6, Available: 4"
   │
   ▼
[Manager Decision]:
   ├──▶ Cancel / Change Date / Change Material
   └──▶ Proceed Anyway (Agar manager bahar se rent pe le sakta hai)
   │
   ▼
["Confirm & Save Order"]
   │
   ▼
[Order Saved! Calendar aur Order List me Add Ho Jayega]
```

---

## Flow 4: Calendar Tracking Flow (Schedule Aur Bookings Check Karna)

**Maksad:** Ek nazar me pure mahine ka schedule dekhna ki kaunse din kitne events hain.

```
[Calendar Screen Open Karo]
   │
   ▼
[Monthly Calendar View Dikhayi Dega]
   │
   ▼
[Date Cell me Pill Icons Dikhenge (e.g. "Sharma Wedding", "Patel Birthday")]
   │
   ▼
[Manager Kisi Pill Par Click Karega]
   │
   ▼
[Side Drawer / Popup Khulega Jisme Details Dikhegi]:
   - Client ka Naam aur Phone
   - Venue (Kahan event hai)
   - Timings
   - Kaun-kaun sa saman (materials) book hai
   │
   ▼
[Options: "Edit Order" ya "Close"]
```

---

## Flow 5: Order Update ya Cancel Flow (Saman Free Karna)

**Maksad:** Agar event postpone ho jaye ya cancel ho jaye to dates aur material free karna.

```
[Order List ya Calendar se Order Select Karo]
   │
   ▼
["Edit" ya "Cancel Order" Dabao]
   │
   ├──▶ [Agar Edit Kiya]: Dates ya Material badle -> Naya Conflict Check hoga -> Save
   │
   └──▶ [Agar Cancel Kiya]: Confirmation popup aayega -> "Yes, Cancel"
                                 │
                                 ▼
                     [Order Status: Cancelled]
                                 │
                                 ▼
             [Calendar se Pill Hat Jayegi, Stock Free Ho Jayega]
```
