# TripOps - Complete Features Documentation

## 1. User Authentication (Login System) ⭐ `landing.php`

### Database Schema (`tripops_db.sql`)
```
users: id (PK), name, email (UNIQUE), password (255 hashed), profile_pic
```

### Signup (`POST[\"signup\"]`)
```
1. Password validation: ≥8 chars + [A-Z] + [\\W_]
2. Check duplicate: SELECT id FROM users WHERE email=?
3. Hash: `password_hash($raw, PASSWORD_DEFAULT)` (bcrypt)
4. INSERT users(name, email, password)
5. Auto-login: $_SESSION[user, user_id, profile_pic]
```

### Login (`POST[\"login\"]`)
```
1. SELECT id,name,password,profile_pic WHERE email=?
2. Verify: `password_verify($input, $hash)`
3. $_SESSION[user, user_id, profile_pic]
```

**Security**: Prepared statements, bcrypt, `htmlspecialchars()`.  
**UI**: JS modals. **Extras**: Profile upload, password change, logout.

---

## 2. Trip Creation / Itinerary Generator ⭐ `trip_dashboard.php` + `itinerary.php`

### Trip Tables
```
trips: id, host_id, destination_slug, title, invite_code, dates, status
trip_members: trip_id, user_id, role (host/member)
trip_messages: chat
trip_budget, trip_payments
```

### Create Trip (`POST[\"create_trip\"]`)
```
Solo → Form → INSERT trips → $_SESSION[created_trip_id]
Group: md5(time())[:6] invite_code → host in trip_members
10-day limit: strtotime('+9 days')
Join: POST invite_code → INSERT member
```

### Itinerary AI (`itinerary.php`)
```
1. $total_days = date diff
2. attractions/experiences/restaurants FROM DB
3. Auto-plan per day:
   Breakfast → 2 Attractions → Lunch → 2 Experiences → Dinner
4. $_SESSION[editable_plan] → Drag-drop + PDF (jsPDF)
```

**Chat**: Real-time `trip_messages`.

---

## 3. Expense Split (Group) ⭐ `trip_dashboard.php`

```
Host: total_cost → split = total / members
POST update_budget (locked after payments)

Payment Sim: Card form → JS validate → 2.5s fake loader → 
INSERT trip_payments(status='verified')
UI: Paid/Pending badges per member
```

---

## 4. Weather API (Real 🔥) ⭐ `destination_details.php`

```php
$apiKey = \"b99c39ca3a2621f4a47c6008b4904806\";
file_get_contents(\"https://api.openweathermap.org/data/2.5/weather?q={city}&units=metric&appid=$apiKey\");
```
**Display**: Icon, temp, feels_like, humidity, wind (live).

---

## 5. Booking Simulation ⭐ `trip_dashboard.php`

**Fake Flow**:
```
1. Modal: 16-digit card, MM/YY, CVV
2. JS: Regex validation + expiry check
3. Loader → POST process_fake_payment → verified status
```
**Constraints**: 10 days max, no past dates.

**External**: `route-and-rest-main/booking-page.html`

---

## 6. Smart Packing Assistant 🎒 `smart.php`

```
Profile: purpose, gender, budget, laundry → smart_packing_profiles
Rules engine: climate(cold/hot), multipliers → 50+ items
Checklist: AJAX checkboxes → progress bar
Custom add/remove
```

## Flow Diagram
```
landing.php (Auth/Login) 
↓
destination_details.php (Weather/Details)
↓ ?place=slug
trip_dashboard.php (Trip Create/Join/Budget/Pay)
├── itinerary.php (AI Plan + PDF)
└── smart.php (Packing List)
```

## Security & Notes
✅ Prepared statements everywhere  
✅ Real OpenWeather API  
❌ Hardcoded API key  
❌ No CSRF tokens  
❌ Demo payments only  

**Test**: `http://localhost/harsha/landing.php` → Login → Destinations → Create Trip!

