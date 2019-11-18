# 1.Πως μπορώ να κάνω login στην εφαρμογή μέσω Facebook 
# 2.Πως μπορώ να πάρω τα events του χρήστη απο το Facebook

Η υλοποίηση γίνεται κυρίως μέσω το SDK απο το Facebook  

1. Το facebook εχει πολυ εύκολο και γρήγορο τρόπο για να κάνεις log in με χρήση αυτού. http://microsoft.github.io/winsdkfb/auth/?fbclid=IwAR3lhiPCsALSASvTV4USUoe7i6z2UhrtAq 6ICebHeQtAtacL_OiX1o9Kz8o στο παραπάνω link έχει πληροφορίες για την υλοποίηση το log in και μερικές εξτρα πληροφορίες για κάποια basic informations του χρήστη. 
 
στο επόμενο link έχει πληροφορίες για την υλοποίηση και το png για το button https://developers.facebook.com/docs/facebook-login/web/login-button/ 
 
θα υπάρχουν διαφοροποιήσεις ανάλογα αν θα γίνει desktop app, android app η web 

2. "user_events : Requires ​ App Review ​ . 
Grants an app permissions to read-only access to the ​Events​ a person is a host of or has RSVPed to. This permission is restricted to a limited set of partners and usage requires prior approval by Facebook."
και το λινκ απο εκει που το βρήκα είναι αυτο https://developers.facebook.com/docs/facebook-login/permissions#reference-user_events η υλοποίηση όμως είναι μέσα απο αυτα https://developers.facebook.com/docs/graph-api/reference/event/ 