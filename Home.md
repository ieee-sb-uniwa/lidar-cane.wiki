## Kana Fotilo
Σύντομη περιγραφή: Το **Kana Fotilo** είναι ένα έξυπνο ραβδί για άτομα με μειωμένη όραση που συνδυάζει LIDAR, IR, ToF, IMU, GPS και ενεργητική καθοδήγηση.

---

## Περιεχόμενα
1. Περίληψη  
2. Συστατικά (Hardware)  
3. Αισθητήρες & Λειτουργίες  
4. Διεπαφή χρήστη & Ειδοποιήσεις
5. Εξωτερική Πλοήγηση
6. Σχεδιάγραμμα

---

## 1. Περίληψη
Το Kana fotilo είνα ένα ραβδί που θα επιτρέπει σε άτομα με ελάχιστη ικανότητα όρασης να μετακινηθούν στο χώρο χωρίς βοήθεια. Οι ψηφιακοί αισθητήρες που περιέχει σε συνδυασμό με το σχεδιασμό του σαν κλασσικό ραβδί, ο χρήστης θα μπορεί να περιηγηθεί στο χώρο αυτόνομα.

---

## 2. Συστατικά (Hardware)
| Συστατικό | Περιγραφή / Σημειώσεις |
|------------|--------------------------|
| **LIDAR** (RPLIDAR C1) | Σάρωση 360° για εμπόδια και μέτρηση απόστασης/βάθους. |
| **IR sensor** | Ανίχνευση κενών/επιφανειών σε κοντινή εμβέλεια. |
| **Time-of-Flight (ToF)** | Ανίχνευση εμποδίων σε επίπεδο κεφαλής/ύψους. |
| **IMU** | Πρόβλεψη κατεύθυνσης/ροπής και ανίχνευση κλίσης/πτώσης. |
| **GPS module** | Πλοήγηση από Α → Β (συνδυασμός με OpenStreetMap). |
| **Servo motor** | Aισθητήρια καθοδήγηση για ένδειξη ασφαλέστερης κατεύθυνσης. |
| **Buzzer & Ηχείο** | Buzzer για άμεσες προειδοποιήσεις, ηχείο για φωνητική καθοδήγηση. |
| **Επεξεργαστής** | Raspberry Pi 5 |

---

## 3. Αισθητήρες & Λειτουργίες
- **LIDAR:** Σκανάρει το περιβάλλον, χωρίζει τον χώρο σε τομείς και εντοπίζει εμπόδια.  
- **IR:** Ειδοποιεί για κενά και εμπόδια.  
- **ToF:** Ελέγχει εμπόδια σε ύψος κεφαλής.
- **IMU:** Υπολογίζει κατεύθυνση/στάση και βοηθά στην πλοήγηση χωρίς GPS.  
- **GPS + OSM:** Για εξωτερικές διαδρομές, χρήση OpenStreetMap API για δρομολόγηση.

---

## 4. Διεπαφή χρήστη & Ειδοποιήσεις
- **Buzzer:** Άμεσος ήχος σε επικίνδυνα εμπόδια.  
- **Φωνητικές οδηγίες:** Φωνητικές εντολές.
- **Servo:** Καθοδήγηση στο χώρο μέσω του servo.
- **App:** Επιλογή προορισμού.

---

## 5. Εξωτερική πλοήγηση
Για πλοήγηση Α→Β χρησιμοποιούμε:
- GPS module για γενική θέση.  
- OpenStreetMap για δρομολόγηση.  
- IMU για προσδιορισμό κατεύθυνσης.

---

## 6. Σχεδιάγραμμα

### Τελικό προϊόν

<img width="960" height="540" alt="Task 1" src="https://github.com/user-attachments/assets/b062c7f9-35b4-4704-bb27-bd2d259e07fc" />

* [Cane](https://github.com/ieee-sb-uniwa/lidar-cane/wiki/%CE%A1%CE%B1%CE%B2%CE%B4%CE%AF): είναι το σώμα του μπαστουνιού.
* [IMU](https://github.com/ieee-sb-uniwa/lidar-cane/wiki/IMU): αξελερόμετρο για εύρεση κατεύθυνσης.
* [IR sensor](https://github.com/ieee-sb-uniwa/lidar-cane/wiki/IR-Sensor): Αισθητήρας υπέρηθρων για εντοπισμό κενών.
* [Lidar](https://github.com/ieee-sb-uniwa/lidar-cane/wiki/Lidar): Αισθητήρας απόστασης.
* [Camera](https://github.com/ieee-sb-uniwa/lidar-cane/wiki/Camera): Για την αναγνώριση φαναριών.
* [Power circuit](https://github.com/ieee-sb-uniwa/lidar-cane/wiki/%CE%9A%CF%8D%CE%BA%CE%BB%CF%89%CE%BC%CE%B1-%CF%84%CF%81%CE%BF%CF%86%CE%BF%CE%B4%CE%BF%CF%83%CE%AF%CE%B1%CF%82): Κύκλωμα φόρτισης και τροφοδοσίας.
* [Raspberry pi](https://github.com/ieee-sb-uniwa/lidar-cane/wiki/Raspberry-pi): Επεξεργαστής.
* [Buzzer](https://github.com/ieee-sb-uniwa/lidar-cane/wiki/Buzzer): Ειδοποίηση για διάφορες καταστάσεις.
* [Servo](https://github.com/ieee-sb-uniwa/lidar-cane/wiki/Servo): Κατευθηντήριο μηχάνημα.
* [Vibration motor](https://github.com/ieee-sb-uniwa/lidar-cane/wiki/Vibration-motor): Δευτερεύον τρόπος ειδοποίησης.

### MVP

<img width="960" height="540" alt="Task 1(2)" src="https://github.com/user-attachments/assets/e1681c41-32f2-4ffb-af2c-20015a4a5614" />

