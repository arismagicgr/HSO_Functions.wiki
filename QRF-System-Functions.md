# Γενικές οδηγίες

Το QRF System είναι ένα σύνολο από functions που έχουν ως σκοπό την αυτοματοποίηση κλήσης QRF ("ενισχύσεις") από την ΑΙ και συγκεκριμένα από τα **groups** της ΑΙ.      
       
       
To QRF System, βασίστηκε κυρίως στον [Group Event Handler τύπου `"EnemyDetected"`](https://community.bistudio.com/wiki/Arma_3:_Event_Handlers#EnemyDetected) (_**ΕΗ**_) ο οποίος, εκτελεί τον κώδικά του όταν κάποιo **group** αποκτήσει "γνώση" για κάποιο εχθρικό unit ή όχημα (η εντολή [knowsAbout](https://community.bistudio.com/wiki/knowsAbout) επιστρέφει τιμή μεγαλύτερη ή ίση του `1.5`).       

Όταν συμβεί κάτι τέτοιο, ο ΕΗ, εκτελεί έναν κώδικα που κάνει κάποιους ελέγχους και αν οι έλεγχοι είναι "θετικοί", τότε καλεί το function που θα ενεργοποιήσει τη διαδικασία κλήσης QRF ( [HSO_fnc_callQRF](https://github.com/arismagicgr/HSO_Functions/wiki/QRF-System-Functions-%5BWIP%5D#hso_fnc_callqrf) ) και _**αφαιρεί τον ΕΗ από το group ώστε να μην μπορέσει να εκτελεστεί πάλι**_.       
> [!IMPORTANT]     
> Η μεταβλητή που χρησιμοποιείται για να γίνει έλεγχος αν μπορεί εκ νέου να προστεθεί καινούριος ΕΗ στο group αυτό (`"HSO_QRFEnemyDetectedEHID"`), **ΔΕΝ** διαγράφεται. Για να προστεθεί καινούριος ΕΗ στο group αυτό, θα πρέπει πρώτα να διαγραφεί η μεταβλητή αυτή, είτε με κάποια εντολή (π.χ. `_group setVariable ["HSO_QRFEnemyDetectedEHID", nil, true];` ) είτε με την χρήση του [HSO_fnc_removeGrpFromQRFSystem](https://github.com/arismagicgr/HSO_Functions/wiki/QRF-System-Functions-%5BWIP%5D#hso_fnc_removegrpfromqrfsystem) (στο μέλλον, θα προστεθεί και function που θα κάνει "reset" ένα group).      


To [HSO_fnc_callQRF](https://github.com/arismagicgr/HSO_Functions/wiki/QRF-System-Functions-%5BWIP%5D#hso_fnc_callqrf) ξεκινάει με μία "αναμονή"/suspension ( [sleep](https://community.bistudio.com/wiki/sleep) ) για χρόνο που έχει περαστεί ως παράμετρος. Ο λόγος που συμβαίνει αυτό, είναι για να γίνει μία "αδρή" προσομοίωση του χρόνου που χρειάζεται κάποιος να αντιδράσει και να ξεκινήσει μία κλήση σε βοήθεια μέσω (σταθμού) ασυρμάτου, και να δώσει στους παίκτες την δυνατότητα να εξουδετερώσουν όλα τα units του group που θα καλέσει QRF. Για να επιτευχθεί αυτό, το function, ελέγχει το αν υπάρχει έστω και ένα "ζωντανό" ( [alive](https://community.bistudio.com/wiki/alive) ) unit και αν υπάρχει, κάνει έλεγχο αν δεν είναι σε κατάσταση "incapacitated" έστω και ένα από τα "ζωντανά" units. Αν ισχύουν αυτές οι προϋποθέσεις, τότε το QRF Group γίνεται spawn από το [HSO_fnc_spawnQRF](https://github.com/arismagicgr/HSO_Functions/wiki/QRF-System-Functions-%5BWIP%5D#hso_fnc_spawnqrf), αν πάλι όλα τα "ζωντανά" units είναι σε κατάσταση "incapacitated", τότε το function ξεκινάει από την αρχή όλα τα βήματα (μαζί με την αναμονή).      

Το [HSO_fnc_spawnQRF](https://github.com/arismagicgr/HSO_Functions/wiki/QRF-System-Functions-%5BWIP%5D#hso_fnc_spawnqrf) με τη σειρά του, διαλέγει ένα σημείο από τα πιθανά που υπάρχουν στην κατάλληλη δεξαμενή (που έχει δημιουργηθεί με το [HSO_fnc_registerHelper](https://github.com/arismagicgr/HSO_Functions/wiki/Compiler-Functions#hso_fnc_registerhelper) και "δημιουργεί" εκεί ένα QRF Group με σύσταση που έχει αποθηκευτεί στη "δεξαμενή" που έχει δημιουργηθεί με το [HSO_fnc_groupCompiler](https://github.com/arismagicgr/HSO_Functions/wiki/Compiler-Functions#hso_fnc_groupcompiler). Τέλος, προσθέτει στο QRF Group που μόλις δημιουργήθηκε ένα waypoint τύπου `Seek & Destroy (SAD)` στη θέση του group leader του group που κάλεσε QRF. Το QRF Group, φτάνοντας στο σημείο του waypoint, "προστίθεται" στο Dynamic Simulation System (αν αυτό είναι ενεργό στην αποστολή) για να μειωθεί η κατανάλωση πόρων σε περίπτωση που δεν υπάρχουν παίκτες στην κατάλληλη ακτίνα.     
       


### Απαραίτητες ενέργειες για την χρήση του QRF System:
1. Δημιουργία "δεξαμενής" (pool) με "συνθέσεις"/compositions για τα QRF groups που θα "δημιουργούνται" από το QRF System.
2. Δημιουργία "δεξαμενής" (pool) με τα πιθανά σημεία που θα γίνονται "spawn" τα QRF Groups που θα "δημιουργεί" το QRF System.
3. Να κάνει "αρχικοποιήσει"/"ενεργοποιήσει"/initialization τα groups που θα μπορούν να καλέσουν QRFs.

### Βήμα 1ο: Δημιουργία "δεξαμενής" (pool) με "συνθέσεις"/compositions για τα QRF Groups.
Αυτό επιτυγχάνεται με την χρήση του [HSO_fnc_groupCompiler](https://github.com/arismagicgr/HSO_Functions/wiki/Compiler-Functions#hso_fnc_groupcompiler). Τοποθετείτε ένα αντικείμενο τύπου `Game Logic` και σε αυτό συγχρονίζεται τουλάχιστον ένα unit από όσα groups θέλει ο χρήστης να αποθηκεύσει στη δεξαμενή. Τα groups αποθηκεύονται αυτούσια, με τη σύνθεσή τους μέχρι και το inventory των unit τους. Στο `init` box/field του `Game Logic` αντικειμένου, καλείται το [HSO_fnc_groupCompiler](https://github.com/arismagicgr/HSO_Functions/wiki/Compiler-Functions#hso_fnc_groupcompiler). Τα units, τα groups και το `Game Logic` αντικείμενο θα διαγραφούν αυτόματα κατά την εκκίνηση της αποστολής. Με τον τρόπο αυτό, μπορούν να δημιουργηθούν περισσότερες της μίας "δεξαμενές" αλλά στα functions που διαχειρίζονται την κλήση QRF, θα μπορεί να περαστεί μόνο μία δεξαμενή.

### Βήμα 2ο: Δημιουργία "δεξαμενής" (pool) με τα πιθανά σημεία για spawning των QRF Groups.
Ο χρήστης/mission maker θα πρέπει να τοποθετήσει στα σημεία που θέλει να λειτουργούν ως πιθανά spawn positions για τα QRF Groups, από ένα `Game Logic` αντικείμενο και στο `init` box/field του να καλέσει το [HSO_fnc_registerHelper](https://github.com/arismagicgr/HSO_Functions/wiki/Compiler-Functions#hso_fnc_registerhelper). Όπως και για το 1ο βήμα, μπορούν να δημιουργηθούν περισσότερες της μίας "δεξαμενές" αλλά στα functions που διαχειρίζονται την κλήση QRF, θα μπορεί να περαστεί μόνο μία δεξαμενή.

### Βήμα 3ο: "Αρχικοποίηση"/"Eνεργοποιήσει"/Ιnitialization των groups.
Αυτό πρακτικά μπορεί να επιτευχθεί με διάφορους τρόπους. Μερικοί από τους οποίους είναι οι εξής:
1. Χρήση του [HSO_fnc_initQRFSystem](https://github.com/arismagicgr/HSO_Functions/wiki/QRF-System-Functions-%5BWIP%5D#hso_fnc_initqrfsystem), κατά προτίμηση στο [initServer.sqf](https://community.bistudio.com/wiki/Event_Scripts#initServer.sqf)
2. Χρήση του [HSO_fnc_initQRFSystemForPreplacedGrp](https://github.com/arismagicgr/HSO_Functions/wiki/QRF-System-Functions-%5BWIP%5D#hso_fnc_initqrfsystemforpreplacedgrp), επίσης κατά προτίμηση στο [initServer.sqf](https://community.bistudio.com/wiki/Event_Scripts#initServer.sqf), αν θα υπάρχουν τοποθετημένα ήδη στον editor groups.
3. Χρήση του [HSO_fnc_callQRFEH](https://github.com/arismagicgr/HSO_Functions/wiki/QRF-System-Functions-%5BWIP%5D#hso_fnc_callqrfeh) στο `init` box/field του κάθε **group**.
4. Με συνδυασμούς των παραπάνω.    

- Ο **3**ος τρόπος, δίνει πολύ μεγαλύτερη ευελιξία στην παραμετροποίηση, μιας και σε κάθε group μπορούν να περαστούν διαφορετικές παράμετροι, σε αντίθεση με του τρόπους **1** και **2**. Παρ' όλα αυτά, καθίστατε δύσχρηστο σε περίπτωση που υπάρχουν πολλά groups τοποθετημένα στον editor.   
- Οι τρόποι **1** και **2** (και ειδικά ο **1**), είναι μέθοδοι που αυτοματοποιούν τη διαδικασία και διευκολύνουν την "ανάπτηξη" και τη ροή της αποστολής αλλά στερούνται κάποιου βαθμού παραμετροποίησης ανάμεσα στα groups μιας και για όλα τα groups, ισχύουν οι ίδιες παράμετροι.    
> [!NOTE]
> Ο τρόπος **1** είναι ο κύριος τρόπος χρήσης του QRF System σύμφωνα με τον "κατασκευαστή" του συστήματος.   

# Functions
## `HSO_fnc_callQRFEH`
Το function αυτό, προσθέτει έναν [Group Event Handler](https://community.bistudio.com/wiki/Arma_3:_Event_Handlers#Group_Event_Handlers) (EH) τύπου [`"EnemyDetected"`](https://community.bistudio.com/wiki/Arma_3:_Event_Handlers#EnemyDetected) σε ένα group και αποτελεί ένα από τα "κεντρικά" functions του QRF System. Ο EH "πυροδοτείται" όταν το group αναγνωρίζει κάποιον εχθρό και ο κώδικάς του, καλεί το [HSO_fnc_callQRF](https://github.com/arismagicgr/HSO_Functions/wiki/QRF-System-Functions-%5BWIP%5D#hso_fnc_callqrf) και αμέσως μετά, αφαιρεί τον ΕΗ από το group ώστε το group να μην μπορεί να καλέσει QRF δεύτερη φορά.

### Παράμετροι

| Παράμετρος |                  Τύπος                    | Default τιμή    | Περιγραφή   |
|:----------:|:-----------------------------------------:|:---------------:|:-----------:|
| _0: group_ | `group`, `object`  | `grpNull` | To group στο οποίο θα "προσκολληθεί" ο Event Handler.|
| _1: delay_ |                `number`                   | `["alertTimeParam", 15] call BIS_fnc_getParamValue`|Ο χρόνος σε δευτερόλεπτα που θα καθηστερήσει να γίνει η κλήση του QRF Group. Παράμετρος που χρησιμοποιείται από το [HSO_fnc_callQRF](https://github.com/arismagicgr/HSO_Functions/wiki/QRF-System-Functions-%5BWIP%5D#hso_fnc_callqrf) function. |
| _2: position_| `"string"`|`"HSO_QRFSpawnPositions"`|Το όνομα της global μεταβλητής που έχει δημιουργηθεί από το [HSO_fnc_registerHelper](https://github.com/arismagicgr/HSO_Functions/wiki/Compiler-Functions#hso_fnc_registerhelper) και στην οποία έχουν αποθηκευτεί τα objects που αποτελούν πιθανές τοποθεσίες από τις οποίες θα γίνουν spawn τα QRF Group(s). Παράμετρος που χρησιμοποιείται από το [HSO_fnc_spawnQRF](https://github.com/arismagicgr/HSO_Functions/wiki/QRF-System-Functions-%5BWIP%5D#hso_fnc_spawnqrf) function.|
|_3: QRFGroups_|`"string"`|`"HSO_QRFGroups"`|Το όνομα της global μεταβλητής όπου έχουν αποθηκευτεί τα δεδομένα από τα πιθανά QRF Groups με την χρήση του [HSO_fnc_groupCompiler](https://github.com/arismagicgr/HSO_Functions/wiki/Compiler-Functions#hso_fnc_groupcompiler). Παράμετρος που χρησιμοποιείται από το [HSO_fnc_spawnQRF](https://github.com/arismagicgr/HSO_Functions/wiki/QRF-System-Functions-%5BWIP%5D#hso_fnc_spawnqrf) function.|
|_4: closestQRF_|`boolean`|`true`|Παράμετρος που καθορίζει αν το QRF Group θα γίνει spawn στην κοντινότερη στον group leader του _group_ πιθανή τοποθεσία QRF Spawn Position ή θα επιλεχθεί κάποια τυχαία. Παράμετρος που χρησιμοποιείται από το [HSO_fnc_spawnQRF](https://github.com/arismagicgr/HSO_Functions/wiki/QRF-System-Functions-%5BWIP%5D#hso_fnc_spawnqrf) function.|
|_5: canCall_|`number`|`["canCallQRFParam", 1] call BIS_fnc_getParamValue`|Παράμετρος που καθορίζει αν το QRF Group που θα γίνει spawn, θα έχει τη δυνατότητα να καλέσει και αυτό με τη σειρά του άλλο QRF Group (ουσιαστικά αν το παρόν function, εκτελεστεί και για το QRF Group). Παράμετρος που χρησιμοποιείται από το [HSO_fnc_spawnQRF](https://github.com/arismagicgr/HSO_Functions/wiki/QRF-System-Functions-%5BWIP%5D#hso_fnc_spawnqrf) function.|

### Παραδείγματα χρήσης
`[this, 10, "spawnPos", "QRF_Groups", true, 1] call HSO_fnc_callQRFEH;` χρήση στο init field/box του group στον 3den Editor.    
`[_unit, 20, "possibleSpawnPos", "groups", false, 0] call HSO_fnc_callQRFEH;`

<details>

<summary>Λεπτομέρειες/Πληροφορίες</summary>

- Το function μπορεί να πάρει ως παράμετρο _group_ και κάποιο unit. Σε αυτή την περίπτωση, ο κώδικας του, "παίρνει" το group του unit αυτού.
- Το function εκτελείται μόνο στο machine που το group είναι local. Αυτό αποσκοπεί στο να αποφευγχθεί η προσθήκη περισσοτέρων του ενός ΕΗ και δίνει μία καλύτερη λειτουργία του function σε multiplayer και Dedicated Server "περιβάλλον".
- Ο κώδικας κάνει έλεγχο για προηγούμενη προσθήκη ΕΗ στο ίδιο group και σε περίπτωση που έχει προστεθεί, σταματάει η εκτέλεση του function. Κύριος λόγος για αυτό είναι η απόφυγη της προσθήκης δεύτερου ΕΗ με την εκτέλεση του [HSO_fnc_initQRFSystem](https://github.com/arismagicgr/HSO_Functions/wiki/QRF-System-Functions-%5BWIP%5D#hso_fnc_initqrfsystem) και του [HSO_fnc_initQRFSystemForPreplacedGrp](https://github.com/arismagicgr/HSO_Functions/wiki/QRF-System-Functions-%5BWIP%5D#hso_fnc_initqrfsystemforpreplacedgrp).
- H χρήση ΕΗ, κάνει τον κώδικα πολύ αποτελεσματικό γιατί αποφεύγει την ανάγκη για κώδικα που θα ελέγχει τις συνθήκες περιοδικά.
- To ID του ΕΗ, αποθηκεύεται στο namespace του group στη μεταβλητή `"HSO_EnemyDetectedEHID"` σε περίπτωση που χρειαστεί για διαγραφή του ΕΗ σε δεύτερο χρόνο (πριν την κλήση QRF από το group όπου και διαγράφεται ο ΕΗ από τον ίδιο του τον κώδικα).
- Αν η παράμετρος _canCall_ δεν πάρει τιμή από τον χρήστη, ψάχνει για μία mission parameter με τίτλο `"canCallQRFParam"` και σε περίπτωση που δεν υπάρχει, τότε παίρνει την τιμή `1`.
- Ομοίως για την παράμετρο _delay_, σε περίπτωση που δεν οριστεί κάποια τιμή από τον χρήστη, το function ψάχνει να βρει μία mission parameter με τίτλο `"alertTimePara"` και σε περίπτωση που δεν βρει, παίρνει αυτόματα την τιμή `15`.
- Στον κώδικα του EH, γίνεται έλεγχος για την τιμή της μεταβλητής `"canCallQRF"` που βρίσκεται στο namespace του group, η οποία έχει προεπιλεγμένη την τιμή `true` (`<group> getVariable ["canCallQRF", true]`). Αν αυτή η τιμή πάρει τιμή `false` το _group_ δεν θα μπορεί να κάνει κλήση QRF ακόμη και αν αναγνωρίσει κάποιον εχθρό. Η αλλαγή της τιμής της μεταβλητής αυτής σε `false` **_δεν διαγράφει τον EH, ούτε τη μεταβλητή που έχει αποθηκευμένο το ID του_**, οπότε, σε περίπτωση που τεθεί πάλι σε `true`, το _group_ θα μπορεί πάλι άμεσα να καλέσει QRF. O λόγος που δημιουργήθηκε αυτή η μεταβλητή (και ο έλεγχός της) είναι, για να δώσει στον χρήστη πιο άμεσο τρόπο ελέγχου της δυνατότητας κλήσης QRF από κάποιο group, χωρίς την χρήση κάποιου function, κατά τη διάρκεια της αποστολής (_runtime_).

</details>


## `HSO_fnc_callQRF`
To function αυτό, ξεκινάει τον κώδικά του με μία "αναμονή" (suspension, [sleep](https://community.bistudio.com/wiki/sleep) ) για χρόνο που έχει οριστεί, ώστε να δωθεί στους παίκτες η δυνατότητα να εξουδετερώσουν τα μέλη του group που τους αναγνώρισε ώστε να μην γίνει κλήση QRF. Αμέσως μετά, κάνει έλεγχο για το αν υπάρχουν "ζωντανά" μέλη του group και αν υπάρχει έστω και ένα, εξετάζει αν είναι "unconscious". Σε περίπτωση που είναι unconscious, ξεκινάει πάλι από την αρχή όλη τη διαδικασία. Αν είναι έστω και ένα μέλος ζωντανό και όχι unconscious, τότε εκτελεί το [HSO_fnc_spawnQRF](https://github.com/arismagicgr/HSO_Functions/wiki/QRF-System-Functions-%5BWIP%5D#hso_fnc_spawnqrf) function και ολοκληρώνεται.


### Παράμετροι

| Παράμετρος |                  Τύπος                    | Default τιμή    | Περιγραφή   |
|:----------:|:-----------------------------------------:|:---------------:|:-----------:|
| _0: group_ | `group` | `grpNull`| Το group που θα γίνει ο έλεγχος αν έχει ζωντανά και θα "κάνει την κλήση" της QRF.|
| _1: delay_ | `number`| `["alertTimeParam", 15] call BIS_fnc_getParamValue`|Ο χρόνος σε δευτερόλεπτα που θα καθηστερήσει να γίνει η κλήση του QRF Group ώστε να δοθεί η δυνατότητα στους παίκτες να εξουδετερώσουν τα units που ανήκουν στο group με σκοπό να αποτρέψουν την κλήση QRF.|
| _2: position_| `"string"`|`"HSO_QRFSpawnPositions"`|Το όνομα της global μεταβλητής που έχει δημιουργηθεί από το [HSO_fnc_registerHelper](https://github.com/arismagicgr/HSO_Functions/wiki/Compiler-Functions#hso_fnc_registerhelper) και στην οποία έχουν αποθηκευτεί τα objects που αποτελούν πιθανές τοποθεσίες από τις οποίες θα γίνουν spawn τα QRF Group(s). Παράμετρος που χρησιμοποιείται από το [HSO_fnc_spawnQRF](https://github.com/arismagicgr/HSO_Functions/wiki/QRF-System-Functions-%5BWIP%5D#hso_fnc_spawnqrf) function.|
|_3: QRFGroups_|`"string"`|`"HSO_QRFGroups"`|Το όνομα της global μεταβλητής όπου έχουν αποθηκευτεί τα δεδομένα από τα πιθανά QRF Groups με την χρήση του [HSO_fnc_groupCompiler](https://github.com/arismagicgr/HSO_Functions/wiki/Compiler-Functions#hso_fnc_groupcompiler). Παράμετρος που χρησιμοποιείται από το [HSO_fnc_spawnQRF](https://github.com/arismagicgr/HSO_Functions/wiki/QRF-System-Functions-%5BWIP%5D#hso_fnc_spawnqrf) function.|
|_4: closestQRF_|`boolean`|`true`|Παράμετρος που καθορίζει αν το QRF Group θα γίνει spawn στην κοντινότερη στον group leader του _group_ πιθανή τοποθεσία QRF Spawn Position ή θα επιλεχθεί κάποια τυχαία. Παράμετρος που χρησιμοποιείται από το [HSO_fnc_spawnQRF](https://github.com/arismagicgr/HSO_Functions/wiki/QRF-System-Functions-%5BWIP%5D#hso_fnc_spawnqrf) function.|
|_5: canCall_|`number`|`["canCallQRFParam", 1] call BIS_fnc_getParamValue`|Παράμετρος που καθορίζει αν το QRF Group που θα γίνει spawn, θα έχει τη δυνατότητα να καλέσει και αυτό με τη σειρά του άλλο QRF Group (ουσιαστικά αν το [HSO_fnc_callQRFEH](https://github.com/arismagicgr/HSO_Functions/wiki/QRF-System-Functions-%5BWIP%5D#hso_fnc_callqrfeh), εκτελεστεί για το QRF Group). Παράμετρος που χρησιμοποιείται από το [HSO_fnc_spawnQRF](https://github.com/arismagicgr/HSO_Functions/wiki/QRF-System-Functions-%5BWIP%5D#hso_fnc_spawnqrf) function.|


### Παραδείγματα χρήσης
`[this, 10, "spawnPos", "QRF_Groups", true, 1] spawn HSO_fnc_callQRF;`       


<details>     

<summary>Λεπτομέρειες/Πληροφορίες</summary>

- To function **πρέπει** να εκτελεστεί σε scheduled environment, να κληθεί δηλαδή με την εντολή [spawn](https://community.bistudio.com/wiki/spawn) και όχι με την εντολή [call](https://community.bistudio.com/wiki/call).
- To function έχει φτιαχτεί ώστε να χρησιμοποιείται "εσωτερικά" από το QRF System αλλά μπορεί να χρησιμοποιηθεί και σε κάποιο script για την "δημίουργία" QRF Group από κάποιο κώδικα. π.χ. στον κώδικα κάποιου trigger.
- Το function όταν καλείται, ξεκινάει τον κώδικά του με μία "αναμονή"/suspension για χρόνο που ορίζεται από την παράμετρο `delay` για να δωθεί ο χρόνος στους παίκτες να εξουδετερώσουν **όλα** τα units του group ώστε να αποτρέψουν την κλήση QRF.
- Μετά το πέρας της "αναμονής", ο κώδικας του function, ελέγχει αν υπάρχουν "ζωντανά" units που ανήκουν στο group και αν υπάρχει έστω και ένα, συνεχίζει ελέγχοντας αν είναι σε κατάσταση "incapacitated". Σε περίπτωση που δεν υπάρχουν "ζωντανά" units μετά την "αναμονή", ο κώδικας σταματάει και δεν υπάρχει κλήση QRF.
- Σε περίπτωση που **όλα** τα "ζωντανά" units του group είναι σε κατάσταση "incapacitated", τότε ξανάκαλείται το function και ξεκινάει όλη η διαδικασία από την αρχή ("αναμονή", έλεγχος για "ζωντανά" units και έλεγχος για "incapacitated" units). Σκοπός αυτής της επανάληψης όλου του ελέγχου, είναι η πιθανότητα κάποιο από τα "incapacitated" units να "επανέθουν" από αυτή την κατάσταση σε μία λειτουργική και να μπορέσουν ουσιαστικά να καλέσουν QRF (κάτι που μπορεί για παράδειγμα να συμβεί με την χρήση του ACE3 Medical System). Αυτό δημιουργεί την ανάγκη, οι παίκτες να σιγουρευτούν πως έχουν εξουδετερώσει πλήρως όλα τα μέλη του group για να είναι σίγουροι πως δεν θα κληθεί QRF.
- Τέλος, αν υπάρχει έστω και ένα ζωντανό και όχι "incapacitated" unit μετά το πέρας του χρόνου "αναμονής" του κώδικα, γίνεται κλήση QRF με την χρήση του [HSO_fnc_spawnQRF]() function και ο κώδικας ολοκληρώνεται.
- Αν η παράμετρος _canCall_ δεν πάρει τιμή από τον χρήστη, ψάχνει για μία mission parameter με τίτλο `"canCallQRFParam"` και σε περίπτωση που δεν υπάρχει, τότε παίρνει την τιμή `1`.
- Ομοίως για την παράμετρο _delay_, σε περίπτωση που δεν οριστεί κάποια τιμή από τον χρήστη, το function ψάχνει να βρει μία mission parameter με τίτλο `"alertTimePara"` και σε περίπτωση που δεν βρει, παίρνει αυτόματα την τιμή `15`.


</details>


## `HSO_fnc_spawnQRF`
To function αυτό, είναι υπεύθυνο για την "δημιουργία" του QRF Group, για την εύρεση του σημείου που θα γίνει spawn το QRF Group αλλά και για τη δημιουργία του Waypoint του QRF Group. 

### Παράμετροι

| Παράμετρος |                  Τύπος                    | Default τιμή    | Περιγραφή   |
|:----------:|:-----------------------------------------:|:---------------:|:-----------:|
| _0: group_ | `group` | `grpNull` | To group που έκανε την κλήση QRF. |
| _1: position_| `"string"`|`"HSO_QRFSpawnPositions"`|Το όνομα της global μεταβλητής που έχει δημιουργηθεί από το [HSO_fnc_registerHelper](https://github.com/arismagicgr/HSO_Functions/wiki/Compiler-Functions#hso_fnc_registerhelper) και στην οποία έχουν αποθηκευτεί τα objects που αποτελούν πιθανές τοποθεσίες από τις οποίες θα γίνουν spawn τα QRF Group(s).|
|_2: QRFGroups_|`"string"`|`"HSO_QRFGroups"`|Το όνομα της global μεταβλητής όπου έχουν αποθηκευτεί τα δεδομένα από τα πιθανά QRF Groups με την χρήση του [HSO_fnc_groupCompiler](https://github.com/arismagicgr/HSO_Functions/wiki/Compiler-Functions#hso_fnc_groupcompiler).|
|_3: closestQRF_|`boolean`|`true`|Παράμετρος που καθορίζει αν το QRF Group θα γίνει spawn στην κοντινότερη στον group leader του _group_ πιθανή τοποθεσία QRF Spawn Position ή θα επιλεχθεί κάποια τυχαία.|
|_4: canCall_|`number`|`["canCallQRFParam", 1] call BIS_fnc_getParamValue`|Παράμετρος που καθορίζει αν το QRF Group που θα γίνει spawn, θα έχει τη δυνατότητα να καλέσει και αυτό με τη σειρά του άλλο QRF Group (ουσιαστικά αν το [HSO_fnc_callQRFEH](https://github.com/arismagicgr/HSO_Functions/wiki/QRF-System-Functions-%5BWIP%5D#hso_fnc_callqrfeh), εκτελεστεί για το QRF Group).|

### Παραδείγματα χρήσης
`[group player, "QRFSpawnPositions", "QRFGroupData", true, 1] call HSO_fnc_spawnQRF;`    
`[this, "HSO_QRFSpawnPosVar", "HSO_QRFGroupData", false, 0] call HSO_fnc_spawnQRF;`, από init box/field κάποιου group.   

<details>     

<summary>Λεπτομέρειες/Πληροφορίες</summary>

- Αυτό το function χρησιμοποιείται κυρίως εσωτερικά στο QRF System αλλά μπορεί να χρησιμοποιηθεί και μεμονομένα, αρκεί να "περαστούν" παράμετροι των οποίων οι μεταβλητές θα περιέχουν τα απαραίτητα στοιχεία που χρειάζεται το function (κυρίως η 2η και 3η παράμετρος που δημιουργούνται από την εκτέλεση άλλων functions μπορεί να αποτελέσει "πρόβλημα").
- To function πρώτα απ' όλα, επιλέγει όλα τα πιθανά spawn positions στα οποία δεν υπάρχει κάποιος παίκτης σε απόσταση **μικρότερη των 200 μέτρων** (αυτό είναι hardcoded για την ώρα αλλά είναι στα "σχέδια" να αλλάξει και να γίνει και αυτή η παράμετρος "παραμετροποιήσιμη" από τον mission maker/administrator/χρήστη).
- Αν η παράμετρος _closestQRF_ έχει πάρει την τιμή `true`, τότε το function επιλέγει το κοντινότερο πιθανό spawn position (από αυτά που δεν έχουν παίκτες σε ακτίνα 200 μέτρων) στον group leader που κάλεσε QRF για να χρησιμοποιηθεί ως spawn position για το QRF Group.
- Το QRF Group δημιουργείται σύμφωνα με στοιχεία που έχουν αποθηκευτεί σε global μεταβλητή με την χρήση του [HSO_fnc_groupCompiler](https://github.com/arismagicgr/HSO_Functions/wiki/Compiler-Functions#hso_fnc_groupcompiler) (_QRFGroups_). Επιλέγεται ένα τυχαίο group από αυτά που έχουν αποθηκευτεί στην εν λόγο μεταβλητή και δημιουργείται ένα καινούριο group του οποίου το [side](https://community.bistudio.com/wiki/side) είναι ίδιο με το [side](https://community.bistudio.com/wiki/side) του _group_ που κάλεσε το QRF.
- To function, μετά την δημιουργία του QRF Group, δημιουργεί για αυτό, ένα waypoint τύπου [**Seek & Destroy (SAD)**](https://community.bistudio.com/wiki/Waypoints#Seek_&_Destroy), με Behaviour `"AWARE"`, ταχύτητα κίνησης του QRF Group `"NORMAL"` και το [Combat Mode](https://community.bistudio.com/wiki/Combat_Modes) `"YELLOW"`. Τέλος στον κώδικα που εκτελείται όταν ολοκληρώνεται το waypoint, ενεργοποιείται το Dynamic Simulation για το QRF Group ώστε αν είναι ενεργό το [Dynamic Simulation System](https://community.bistudio.com/wiki/Arma_3:_Dynamic_Simulation), να προστεθεί το QRF Group στα monitored groups του συστήματος ώστε να εξοικονομηθούν πόροι.
- Αν η παράμετρος _canCall_ δεν πάρει τιμή από τον χρήστη, ψάχνει για μία mission parameter με τίτλο `"canCallQRFParam"` και σε περίπτωση που δεν υπάρχει, τότε παίρνει την τιμή `1`.


</details>


## `HSO_fnc_initQRFSystemForPreplacedGrp`
Αυτό το function ουσιαστικά, εκτελεί το [HSO_fnc_callQRFEH](https://github.com/arismagicgr/HSO_Functions/wiki/QRF-System-Functions-%5BWIP%5D#hso_fnc_callqrfeh) για όλα τα groups που είναι ήδη "ενεργά" όταν εκτελείται το function. Ισχύουν όλοι οι περιορισμοί που ισχύουν για το [HSO_fnc_callQRFEH](https://github.com/arismagicgr/HSO_Functions/wiki/QRF-System-Functions-%5BWIP%5D#hso_fnc_callqrfeh) function.

### Παράμετροι

| Παράμετρος |                  Τύπος                    | Default τιμή    | Περιγραφή   |
|:----------:|:-----------------------------------------:|:---------------:|:-----------:|
| _0: affectedSides_ | `array` | `[east, independent]` | Array που περιέχει τις [sides](https://community.bistudio.com/wiki/side) των οποίων τα groups το function θα επηρεάσει.|
| _1: delay_ |`number`| `["alertTimeParam", 15] call BIS_fnc_getParamValue`|Ο χρόνος σε δευτερόλεπτα που θα καθηστερήσει να γίνει η κλήση του QRF Group. Παράμετρος που χρησιμοποιείται από το [HSO_fnc_callQRF](https://github.com/arismagicgr/HSO_Functions/wiki/QRF-System-Functions-%5BWIP%5D#hso_fnc_callqrf) function. |
| _2: position_| `"string"`|`"HSO_QRFSpawnPositions"`|Το όνομα της global μεταβλητής που έχει δημιουργηθεί από το [HSO_fnc_registerHelper](https://github.com/arismagicgr/HSO_Functions/wiki/Compiler-Functions#hso_fnc_registerhelper) και στην οποία έχουν αποθηκευτεί τα objects που αποτελούν πιθανές τοποθεσίες από τις οποίες θα γίνουν spawn τα QRF Group(s). Παράμετρος που χρησιμοποιείται από το [HSO_fnc_spawnQRF](https://github.com/arismagicgr/HSO_Functions/wiki/QRF-System-Functions-%5BWIP%5D#hso_fnc_spawnqrf) function.|
|_3: QRFGroups_|`"string"`|`"HSO_QRFGroups"`|Το όνομα της global μεταβλητής όπου έχουν αποθηκευτεί τα δεδομένα από τα πιθανά QRF Groups με την χρήση του [HSO_fnc_groupCompiler](https://github.com/arismagicgr/HSO_Functions/wiki/Compiler-Functions#hso_fnc_groupcompiler). Παράμετρος που χρησιμοποιείται από το [HSO_fnc_spawnQRF](https://github.com/arismagicgr/HSO_Functions/wiki/QRF-System-Functions-%5BWIP%5D#hso_fnc_spawnqrf) function.|
|_4: closestQRF_|`boolean`|`true`|Παράμετρος που καθορίζει αν το QRF Group θα γίνει spawn στην κοντινότερη στον group leader του _group_ πιθανή τοποθεσία QRF Spawn Position ή θα επιλεχθεί κάποια τυχαία. Παράμετρος που χρησιμοποιείται από το [HSO_fnc_spawnQRF](https://github.com/arismagicgr/HSO_Functions/wiki/QRF-System-Functions-%5BWIP%5D#hso_fnc_spawnqrf) function.|
|_5: canCall_|`number`|`["canCallQRFParam", 1] call BIS_fnc_getParamValue`|Παράμετρος που καθορίζει αν το QRF Group που θα γίνει spawn, θα έχει τη δυνατότητα να καλέσει και αυτό με τη σειρά του άλλο QRF Group (ουσιαστικά αν το παρόν function, εκτελεστεί και για το QRF Group). Παράμετρος που χρησιμοποιείται από το [HSO_fnc_spawnQRF](https://github.com/arismagicgr/HSO_Functions/wiki/QRF-System-Functions-%5BWIP%5D#hso_fnc_spawnqrf) function.|

### Παραδείγματα χρήσης
`[[east], 15, "HSO_QRFSpawnPos", "HSO_QRFGroups", false, false] call HSO_fnc_initQRFSystemForPreplacedGrp;`    


<details>

<summary>Λεπτομέρειες/Πληροφορίες</summary>

- Το function εκτελείται μόνο στον Server.
- Επηρεάζει όλα τα groups των _affectedSides_.
- Πριν καλέσει το [HSO_fnc_callQRFEH](https://github.com/arismagicgr/HSO_Functions/wiki/QRF-System-Functions-%5BWIP%5D#hso_fnc_callqrfeh) πραγματοποιεί τους παρακάτω ελέγχους και αν κάποιο από τα παρακάτω ισχύει, τότε **δεν** προσθέτει ΕΗ στο group:
    - Αν το group περιέχει παίκτες.
    - Αν το group έχει ήδη ΕΗ.
    - Αν το group έχει "σημανθεί" ώστε να μην συμπεριληφθεί στο QRF System (`<group> getVariable ["includeGrpToQRFSystem", true]`)
- Αν η παράμετρος _canCall_ δεν πάρει τιμή από τον χρήστη, ψάχνει για μία mission parameter με τίτλο `"canCallQRFParam"` και σε περίπτωση που δεν υπάρχει, τότε παίρνει την τιμή `1`.
- Ομοίως για την παράμετρο _delay_, σε περίπτωση που δεν οριστεί κάποια τιμή από τον χρήστη, το function ψάχνει να βρει μία mission parameter με τίτλο `"alertTimePara"` και σε περίπτωση που δεν βρει, παίρνει αυτόματα την τιμή `15`.


</details>


## `HSO_fnc_initQRFSystem`
Αυτό το function ουσιαστικά "ξεκινάει" το QRF System προσθέτοντας έναν [Mission EH τύπου `"GroupCreated"`](https://community.bistudio.com/wiki/Arma_3:_Mission_Event_Handlers#GroupCreated) που εκτελεί το [HSO_fnc_callQRFEH](https://github.com/arismagicgr/HSO_Functions/wiki/QRF-System-Functions-%5BWIP%5D#hso_fnc_callqrfeh) για κάθε group που δημιουργείται και πληρεί τις προϋποθέσεις που θέτουν οι παράμετροι και ισχύουν για το QRF System.

### Παράμετροι

| Παράμετρος |                  Τύπος                    | Default τιμή    | Περιγραφή   |
|:----------:|:-----------------------------------------:|:---------------:|:-----------:|
| _0: affectedSides_ | `array` | `[east, independent]` | Array που περιέχει τις [sides](https://community.bistudio.com/wiki/side) των οποίων τα groups το function θα επηρεάσει.|
| _1: affectPrePlacedGroups_ | `boolean` | `true`| Παράμετρος που αν πάρει την τιμή `true`, τότε το function καλεί [HSO_fnc_initQRFSystemForPreplacedGrp](https://github.com/arismagicgr/HSO_Functions/wiki/QRF-System-Functions-%5BWIP%5D#hso_fnc_initqrfsystemforpreplacedgrp) για τις [sides](https://community.bistudio.com/wiki/side) που "περιέχονται" στην παράμετρο _affectedSides_.|
| _2: delay_ |`number`| `["alertTimeParam", 15] call BIS_fnc_getParamValue`|Ο χρόνος σε δευτερόλεπτα που θα καθηστερήσει να γίνει η κλήση του QRF Group. Παράμετρος που χρησιμοποιείται από το [HSO_fnc_callQRF](https://github.com/arismagicgr/HSO_Functions/wiki/QRF-System-Functions-%5BWIP%5D#hso_fnc_callqrf) function. |
| _3: position_| `"string"`|`"HSO_QRFSpawnPositions"`|Το όνομα της global μεταβλητής που έχει δημιουργηθεί από το [HSO_fnc_registerHelper](https://github.com/arismagicgr/HSO_Functions/wiki/Compiler-Functions#hso_fnc_registerhelper) και στην οποία έχουν αποθηκευτεί τα objects που αποτελούν πιθανές τοποθεσίες από τις οποίες θα γίνουν spawn τα QRF Group(s). Παράμετρος που χρησιμοποιείται από το [HSO_fnc_spawnQRF](https://github.com/arismagicgr/HSO_Functions/wiki/QRF-System-Functions-%5BWIP%5D#hso_fnc_spawnqrf) function.|
|_4: QRFGroups_|`"string"`|`"HSO_QRFGroups"`|Το όνομα της global μεταβλητής όπου έχουν αποθηκευτεί τα δεδομένα από τα πιθανά QRF Groups με την χρήση του [HSO_fnc_groupCompiler](https://github.com/arismagicgr/HSO_Functions/wiki/Compiler-Functions#hso_fnc_groupcompiler). Παράμετρος που χρησιμοποιείται από το [HSO_fnc_spawnQRF](https://github.com/arismagicgr/HSO_Functions/wiki/QRF-System-Functions-%5BWIP%5D#hso_fnc_spawnqrf) function.|
|_5: closestQRF_|`boolean`|`true`|Παράμετρος που καθορίζει αν το QRF Group θα γίνει spawn στην κοντινότερη στον group leader του _group_ πιθανή τοποθεσία QRF Spawn Position ή θα επιλεχθεί κάποια τυχαία. Παράμετρος που χρησιμοποιείται από το [HSO_fnc_spawnQRF](https://github.com/arismagicgr/HSO_Functions/wiki/QRF-System-Functions-%5BWIP%5D#hso_fnc_spawnqrf) function.|
|_6: canCall_|`number`|`["canCallQRFParam", 1] call BIS_fnc_getParamValue`|Παράμετρος που καθορίζει αν το QRF Group που θα γίνει spawn, θα έχει τη δυνατότητα να καλέσει και αυτό με τη σειρά του άλλο QRF Group (ουσιαστικά αν το παρόν function, εκτελεστεί και για το QRF Group). Παράμετρος που χρησιμοποιείται από το [HSO_fnc_spawnQRF](https://github.com/arismagicgr/HSO_Functions/wiki/QRF-System-Functions-%5BWIP%5D#hso_fnc_spawnqrf) function.|

### Παραδείγματα χρήσης
`[[east, independent], false, 20, "HSO_QRFPositions", "HSO_QRFGroupData", true, true] call HSO_fnc_initQRFSystem;`    
`[[east, independent], true, 15, "QRFPos", "QRFGrp", true, true] call HSO_fnc_initQRFSystem;`      


<details>

<summary>Λεπτομέρειες/Πληροφορίες</summary>

- Εκτελείται μόνο στον Server.
- Προσθέτει έναν [Mission EH τύπου `"GroupCreated"`](https://community.bistudio.com/wiki/Arma_3:_Mission_Event_Handlers#GroupCreated) που εκτελεί κώδικα που ελέγχει αν θα πρέπει να προστεθεί ένας ΕΗ σε κάθε group που δημιουργείται κατά τη διάρκεια της αποστολής, από τη στιγμή που θα εκτελεστεί αυτό το function.
- Αν η παράμετρος _affectPreplacedGrp_ πάρει τιμή `true`, τότε, το function αυτό, στο τέλος του κώδικά του, καλεί/εκτελεί και το [HSO_fnc_initQRFSystemFroPreplacedGrp](https://github.com/arismagicgr/HSO_Functions/wiki/QRF-System-Functions-%5BWIP%5D#hso_fnc_initqrfsystemforpreplacedgrp) για τις [sides](https://community.bistudio.com/wiki/side) που έχουν δηλωθεί στην παράμετρο _affectedSides_.
- Αυτό το function, δημιουργήθηκε κυρίως για να εκτελείται στο [initServer.sqf](https://community.bistudio.com/wiki/Event_Scripts#initServer.sqf) ώστε να ενεργοποιεί εξ' αρχής της αποστολής όλο το QRF System, χωρίς την ανάγκη να εκτελούνται ξεχωριστά άλλα functions. Σκοπός του είναι να απλοποιηθεί η διαδικασία ενεργοποίησης και χρήσης του QRF System.
- Μπορεί να εκτελεστεί περισσότερες από μία φορές. Η λογική "πίσω" από αυτό, είναι να περαστούν διαφορετικές παράμετροι για κάθε [side](https://community.bistudio.com/wiki/side).
- To ID του ΕΗ, αποθηκεύεται σε μία global μεταβλητή τύπου `array` με το όνομα `HSO_QRFGroupCreatedEHID` στο `missionNamespace`. Η μεταβλητή αυτή περιέχει ένα array το οποίο με τη σειρά του περιέχει arrays της μορφής `["GroupCreated", _id]` για κάθε [Mission EH τύπου `"GroupCreated"`](https://community.bistudio.com/wiki/Arma_3:_Mission_Event_Handlers#GroupCreated) που δημιουργεί αυτό το function.
- Αν η παράμετρος _canCall_ δεν πάρει τιμή από τον χρήστη, ψάχνει για μία mission parameter με τίτλο `"canCallQRFParam"` και σε περίπτωση που δεν υπάρχει, τότε παίρνει την τιμή `1`.
- Ομοίως για την παράμετρο _delay_, σε περίπτωση που δεν οριστεί κάποια τιμή από τον χρήστη, το function ψάχνει να βρει μία mission parameter με τίτλο `"alertTimePara"` και σε περίπτωση που δεν βρει, παίρνει αυτόματα την τιμή `15`.


</details>


## `HSO_fnc_terminateQRFSystem`
Αυτό το function, τερματίζει το QRF System διαγράφοντας τους [Mission Event Handlers τύπου `"GroupCreated"`](https://community.bistudio.com/wiki/Arma_3:_Mission_Event_Handlers#GroupCreated) και τον [Event Handler τύπου `"EnemyDetected"`](https://community.bistudio.com/wiki/Arma_3:_Event_Handlers#EnemyDetected) από τα groups, όπως και να διαγράφει τις μεταβλητές που "κρατούν" τα ID αυτών στα αντίστοιχα namespaces (`HSO_QRFGroupCreatedEHID` και `"HSO_QRFEnemyDetectedEHID"` αντίστοιχα).

### Παράμετροι

| Παράμετρος |                  Τύπος                    | Default τιμή    | Περιγραφή   |
|:----------:|:-----------------------------------------:|:---------------:|:-----------:|
| _0: affectedSides_ | `array` | `[west, east, independent, civilian]` | Array με τις [sides](https://community.bistudio.com/wiki/side) των οποίων τα groups θα "επηρεάσει" το function.|

### Παραδείγματα χρήσης
`[[east,independent]] call HSO_fnc_terminateQRFSystem;`
`[[independent]] call HSO_fnc_terminateQRFSystem;`

<details>

<summary>Λεπτομέρειες/Πληροφορίες</summary>

- Το function διαγράφει όλους του [Mission Event Handlers τύπου `"GroupCreated"`](https://community.bistudio.com/wiki/Arma_3:_Mission_Event_Handlers#GroupCreated) των οποίων τα IDs περιέχονται στην global μεταβλητή `HSO_GroupCreatedEHID`
- Διαγράφει επίσης και τον [Event Handler τύπου `"EnemyDetected"](https://community.bistudio.com/wiki/Arma_3:_Event_Handlers#EnemyDetected) και την μεταβλητή που περιέχει το ID του (`"HSO_QRFEnemyDetectedEHID"`) από το namespace του group, για κάθε group των [sides](https://community.bistudio.com/wiki/side) που έχουν περαστεί ως τιμές στην μεταβλητή _affectedSides_.

</details>

## `HSO_fnc_removeGrpFromQRFSystem`

Το function αυτό, "αφαιρεί" το group που περνάτε ως argument στο function, από το QRF System, αφαιρώντας τον [Event Handler τύπου `"EnemyDetected"`](https://community.bistudio.com/wiki/Arma_3:_Event_Handlers#EnemyDetected) και διαγράφοντας την μεταβλητή που περιέχει το ID (`"HSO_QRFEnemyDetectedEHID"`)του από το namespace του group.

### Παράμετροι

| Παράμετρος |                  Τύπος                    | Default τιμή    | Περιγραφή   |
|:----------:|:-----------------------------------------:|:---------------:|:-----------:|
| _0: group_ | `group` | `grpNull` | Το group που θα αφαιρεθεί από το QRF System.|

### Παράδειγμα χρήσης
`[this] call HSO_fnc_removeGrpFromQRFSystem;`    
`[group (cursorTarget)] call HSO_fnc_removeGrpFromQRFSystem;`     
`[group _unit] call HSO_fnc_removeGrpFromQRFSystem;`    

<details>

<summary>Λεπτομέρειες/Πληροφορίες</summary>

- To function αυτό, αφαιρεί τον [Event Handler τύπου `"EnemyDetected"`](https://community.bistudio.com/wiki/Arma_3:_Event_Handlers#EnemyDetected) από το _group_ που παιρνάτε ως παράμετρος στο function, όπως και διαγράφει την μεταβλητή που έχει αποθηκευμένο το ID του Event Handler (`"HSO_QRFEnemyDetectedEHID"`) στο `namespace` του _group_.

</details>

# Χρήσιμες μεταβλητές     

### `<group> setVariable ["canCallQRF", <boolean>];`
Αυτή η μεταβλητή, ελέγχει αν ένα group μπορεί να καλέσει ή όχι QRF ακόμη και αν έχει "ενεργό" Event Handler. Δημιουργήθηκε για να δώσει την δυνατότητα στους χρήστες του QRF System να απενεργοποιούν τη δυνατότητα κάποιου group να καλεί QRF κατά τη διάρκεια της αποστολής, με έναν απλό τρόπο, χωρίς τη χρήση κάποιου function, απλά αλλάζοντας την τιμή μιας μεταβλητής στο namespace του group.     


### `<group> getVariable ["HSO_QRFEnemyDetectedEHID", ["EnemyDetected", <ID>]];`
Σε αυτή τη μεταβλητή είναι αποθηκευμένο το ID του [Group Event Handler τύπου `"EnemyDetected"`](https://community.bistudio.com/wiki/Arma_3:_Event_Handlers#EnemyDetected) που προσθέτει στο group το [HSO_fnc_callQRFEH](https://github.com/arismagicgr/HSO_Functions/wiki/QRF-System-Functions#hso_fnc_callqrfeh). Αυτή η μεταβλητή επίσης, χρησιμοποιείται στον έλεγχο που κάνει το ίδιο function για να δει αν έχει προστεθεί στο group αυτό ΕΗ σαν αυτόν που προσθέτει το function. Σε περίπτωση που η μεταβλητή αυτή **δεν** είναι `nil` ( [isNill](https://community.bistudio.com/wiki/isNil) ), τότε, το function **δεν** προσθέτει τον ΕΗ και τερματίζει.