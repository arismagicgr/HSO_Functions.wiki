## `HSO_fnc_unitCompiler`

Αυτό το function, αντιγράφει τα `className` και `loadout` των μονάδων ΑΙ (units) που είναι "συγχρονισμένα"/"συνδεδεμένα" με κάποιο αντικείμενο και τα αποθηκεύει σε ένα Hash Map με το `className` ως "κλειδί" και το `loadout` ως τιμή για κάθε μονάδα. Τέλος αποθηκεύει το Hash Map αυτό σε μία **global** μεταβλητή για χρήση από άλλα functions (όπως το `HSO_fnc_applyLoadout`) αλλά και ανεξάρτητη χρήση και διαγράφει όλες τις "συγχρονισμένες" μονάδες όπως και το αντικείμενο στο οποίο "συγχρονίστηκαν" αυτές.    

### **Παράμετροι**
|Παράμετρος|Τύπος|Default τιμή|Περιγραφή|
|:--------:|:---:|:----------:|:-------:|
|_0: logic_|`object`|`objNull`|Το αντικείμενο στο οποίο θα συγχρονιστούν οι μονάδες.|
|_1: variableName_|`"string"`|`"HSO_compiledUnits"`|Το όνομα της **global** μεταβλητής στην οποία θα αποθηκευτεί το Hash Map.|

### **Παραδείγματα χρήσης**     
`[this, "HSO_QRFUnits"] call HSO_fnc_unitCompiler;`     
`[unitCompilerLogic, "HSO_spawnUnitsLoadoutVariable"] call HSO_fnc_unitCompiler;`     

<details>

<summary>Λεπτομέρειες/Πληροφορίες</summary>

 - Η κύρια χρήση του είναι σε init field/box από Game Logic objects/"entities".
 - Εκτελείτε μόνο στον Server. Αυτό γίνεται για να αποφευγχθεί η εκτέλεση του function περισσότερες από 1 φορές και κάθε φορά που κάποιος παίκτης συνδέεται στον Server.
 - Η "κύρια ιδέα" αυτού του function είναι η συσχέτιση ενός `className` με ένα συγκεκριμένο `loadout`.
 - Η χρήση Hash Map βελτιστοποιεί την διαδικασία "συσχέτισης" `className`-`loadout`.
 - Το ίδιο το αντικείμενο _logic_, οι μονάδες και τα groups αυτών, διαγράφονται με το πέρας της εκτέλεσης του function.
 - Υπάρχει δυνατότα αλλαγής του ονόματος της μεταβλητής ώστε να μπορεί το function να δημιουργήσει πολλές "δεξαμενές" και διαφορετικές πιθανές συσχετίσεις `className`-`loadout` και να χρησιμοποιείται όποια χρειάζεται/θέλει ο mission maker σε κάθε περίσταση.
 - Σε κάθε Hash Map που δημιουργείται από την εκτέλεση του function, ο κάθε συνδυασμός `className`-`loadout` είναι **μοναδικός**. Σε περίπτωση που γίνει συσχέτιση κάποιου `loadout` με κάποιο `className` 2η φορά στο ίδιο Hash Map, η 2η συσχέτιση, αντικαθιστά την 1η (τρόπος λειτουργίας των Hash Maps).

</details>      


## `HSO_fnc_groupCompiler`
Το function αυτό συλλέγει και αποθηκεύει όλα τα στοιχεία ενός group (`className` και `loadout` για κάθε unit του group), τα αποθηκεύει σε ένα `array` και το `array` αυτό το αποθηκεύει σε ενα Hash Map, το οποίο με τη σειρά του αποθηκεύεται σε μία **global** μεταβλητή, ώστε να είναι διαθέσιμο για χρήση από άλλα functions, event handlers ή και ανεξάρτητα.

### **Παράμετροι**
|Παράμετρος|Τύπος|Default τιμή|Περιγραφή|
|:--------:|:---:|:----------:|:-------:|
|_0: logic_|`object`|`objNull`|Το αντικείμενο στο οποίο θα συγχρονιστούν οι μονάδες.|
|_1: variableName_|`"string"`|`"HSO_QRFGroups"`|Το όνομα της **global** μεταβλητής στην οποία θα αποθηκευτεί το Hash Map.|

### **Παραδείγματα χρήσης**   
`[this, "HSO_QRFGroups"] call HSO_fnc_groupCompiler;` Στο init field/box ενός Game Logic entity/object.   
`[QRFGroupCompiler, "HSO_groupsForQRF"] call HSO_fnc_groupCompiler;`.     


<details>

<summary>Λεπτομέρειες/Πληροφορίες</summary>

 - Η κύρια χρήση του είναι σε init field/box από Game Logic objects/"entities".
 - Εκτελείτε μόνο στον Server. Αυτό γίνεται για να αποφευγχθεί η εκτέλεση του function περισσότερες από 1 φορές και κάθε φορά που κάποιος παίκτης συνδέεται στον Server.
 - Το ίδιο το αντικείμενο _logic_, οι μονάδες και τα groups αυτών, διαγράφονται με το πέρας της εκτέλεσης του function.
 - Υπάρχει δυνατότα αλλαγής του ονόματος της μεταβλητής ώστε να μπορεί το function να δημιουργήσει πολλές "δεξαμενές" από group's data ώστε να χρησιμοποιείται όποια χρειάζεται/θέλει ο mission maker σε κάθε περίσταση.
 - Σε κάθε Hash Map που δημιουργείται από την εκτέλεση του function, ο κάθε συνδυασμός `className`-`loadout` είναι **μοναδικός**. Σε περίπτωση που γίνει συσχέτιση κάποιου `loadout` με κάποιο `className` 2η φορά στο ίδιο Hash Map, η 2η συσχέτιση, αντικαθιστά την 1η (τρόπος λειτουργίας των Hash Maps).  

</details>

## `HSO_fnc_applyLoadout`
Αυτό το function, παίρνει δεδομένα που έχει δημιουργήσει το `HSO_fnc_unitCompiler` function και ανάλογα με το `className` της μονάδας/unit στην οποία "εφαρμόζεται", "φορτώνει" το `loadout` που έχει συσχετιστεί με το `className` της μονάδας. Για περισσότερες λεπτομέρειες, δες στο wiki για το [HSO_fnc_unitCompiler](https://github.com/arismagicgr/HSO_Functions/wiki/Compiler-Functions#hso_fnc_unitcompiler).

### **Παράμετροι**
|Παράμετρος|Τύπος|Default τιμή|Περιγραφή|
|:--------:|:---:|:----------:|:-------:|
|_0: entity_|`group`, `object`|`grpNull`|Entity στο οποίο θα "εφαρμοστεί" το `loadout` που αντιστοιχεί στο `className` του. Σε περίπτωση που είναι τύπου `group`, θα γίνει η διαδικασία σε όλα τα units του group|
|_1: variableName_|`"string"`|`"HSO_compiledUnits"`|Όνομα μεταβλητής που θα χρησιμοποιηθεί για άντληση δεδομένων για συσχετισμένα ζεύγη `className`-`loadout`.|

### **Παραδείγματα χρήσης**
`[group player, "HSO_compiledUnits"] call HSO_fnc_applyLoadout;`      
`[group this, "HSO_QRFcompiledUnits"] call HSO_fnc_applyLoadout;`    
`[this, "HSO_enemyUnits"] call HSO_fnc_applyLoadout;"
`[_grp, "HSO_combatPatrolEnemyUnits"] call HSO_fnc_applyLoadout;` στον κώδικα ενός Mission Event Handler τύπου `"EntityCreated"` για μία Combat Patrol Game Mode αποστολή, ώστε κάθε εχθρικό unit που γίνεται spawn, να έχει συγκεκριμένο `loadout` που θα έχει ορίσει ο mission maker με την χρήση του [HSO_fnc_unitCompiler](https://github.com/arismagicgr/HSO_Functions/wiki/Compiler-Functions#hso_fnc_unitcompiler).     

<details>

<summary>Λεπτομέρειες/Πληροφορίες</summary>

 - Αυτό το function ουσιαστικά εξαρτάται από το [HSO_fnc_unitCompiler](https://github.com/arismagicgr/HSO_Functions/wiki/Compiler-Functions#hso_fnc_unitcompiler) function.
 - Μπορεί να χρησιμοποιηθεί για να "επιβάλλει" συγκεκριμένο `loadout` σε όλα τα units που θα γίνουν spawn ανεξαρτήτου μεθόδου.
 - Μπορεί να πάρει ως παράμετρο _entity_ είτε κάποιο unit, είτε κάποιο group. Σε περίπτωση που δωθεί ως παράμετρος group, τότε, το function εκτελείται για κάθε unit του group.

</details>



## `HSO_fnc_registerHelper`
Αυτό το function, προσθέτει το αντικείμενο στου οποίου το init field/box εκτελείται, σε ένα `array`, το οποίο, αποτελεί μία "δεξαμενή" αντικειμένων που έχουν σκοπό να χρησιμοποιηθούν για συγκεκριμένο σκοπό, π.χ. ως spawn positions για QRFs. To `array` αποθηκεύεται σε μία **global** μεταβλητή για να είναι διαθέσιμη σε άλλα functions ή οπουδήποτε αλλού.

### **Παράμετροι**
|Παράμετρος|Τύπος|Default τιμή|Περιγραφή|
|:--------:|:---:|:----------:|:-------:|
|_0: object_|`object`|`objNull`|Αντικείμενο το οποίο θα προστεθεί στο `array`.|
|_1: variableName_|`"string"`|`"HSO_QRFspawnPositions"`|Όνομα της **global** μεταβλητής που θα αποθηκευτεί το `array` με τα αντικείμενα.|

### **Παραδείγματα χρήσης**
`[this, "HSO_QRFSpawnPosition"] call HSO_fnc_registerHelper;`     
`[this, "randomWeaponCacheSpawnPosition"] call HSO_fnc_registerHelper;`


<details>

<summary>Λεπτομέρειες/Πληροφορίες</summary>

 - Η κύρια χρήση του είναι σε init field/box από Game Logic objects/"entities". Και αυτό γιατί αυτά τα αντικείμενα δεν είναι ορατά κατά τη διάρκεια του  παιχνιδιού. Παρ΄ όλα αυτά, μπορεί να εκτελεστεί σε οποιοδήποτε αντικείμενο, όπως π.χ. σε κάποια helper objects τα οποία μπορούν να οριστούν ως "αόρατα" και να απενεργοποιηθεί το simulation τους για να "κερδιθούν" πόροι.
 - Εκτελείτε μόνο στον Server. Αυτό γίνεται για να αποφευγχθεί η εκτέλεση του function περισσότερες από 1 φορές και κάθε φορά που κάποιος παίκτης συνδέεται στον Server.
 - Δεν είναι εφικτό να χρησιμοποιηθεί σε/με markers γιατί τα markers **δεν έχουν** init field/box ώστε να κληθεί αυτό το function από εκεί.
 - Εφόσον μπορεί το όνομα της μεταβλητής να τροποποιηθεί κατά βούληση κάθε φορά που εκτελείται αυτό το function, μπορούν να δημιουργηθούν πολλές "δεξαμενές" με αντικείμενα "helpers" που θα εξυπηρετούν διαφορετικούς σκοπούς.
</details>