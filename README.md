# Mera Call Recorder

Arjun ki apni personal call recording app. Sirf apne phone ke liye hai,
Play Store par nahi jayegi.

## Ye app kya karti hai

- **SIM call** aaye ya jaye, call uthte hi recording khud shuru,
  call khatam hote hi band. Number bhi save hota hai.
- **WhatsApp call** ki screen pehchan kar recording khud shuru/band.
- Recording sirf call ke doran hoti hai. Background mein kuch nahi chalta,
  is liye **battery bohat kam lagti hai**.
- App **poori offline** hai. Internet permission hi nahi hai, data bilkul
  nahi lagega, recording phone se bahar nahi jati.
- Recordings ki list: tareekh, waqt, number, duration. Play, delete,
  share aur number se search sab hai.
- Settings: SIM/WhatsApp recording on-off, audio quality (halki/achi),
  purani recordings auto-delete (30/60/90 din).

## Awaz ke baare mein imaandar note

Android call ki awaz seedha record karne nahi deta, is liye recording
**mic se** hoti hai:

- **Aap ki apni awaz** hamesha saaf aayegi.
- **Dusray banday ki awaz** sab se saaf tab aayegi jab call **speaker** par ho.
  Kaan se laga kar baat karne par dusray ki awaz halki aa sakti hai.
- Halki awaz ko app khud uncha karti hai (gain/levelling) taake dusray
  banday ki halki awaz bhi sunai de.

## APK banane ke steps (GitHub se)

1. GitHub par ek naya **private** repository banao, naam maslan
   `mera-call-recorder`.
2. Is folder ki saari files us repository mein upload kar do
   (`.github` wala folder bhi, ye APK banata hai).
3. Repository mein upar **Actions** tab kholo.
4. Left side **Build APK** par click karo, phir **Run workflow** dabao.
5. Kuch minute mein build mukammal hoga. Us run ko kholo, neeche
   **Artifacts** mein `MeraCallRecorder-APK` milega, download kar lo.
6. Download ki hui zip kholo, andar `app-debug.apk` hai. Yehi app hai.

## Phone mein install karne ke steps (Motorola)

1. `app-debug.apk` phone mein bhejo (WhatsApp/USB, jese asaan lage).
2. File par tap karo. Agar phone pooche "is source se install karun?"
   to **Allow** kar do.
3. Play Protect rokay to "More details" > "Install anyway" dabao.
   Ye is liye hota hai kyun ke app Play Store se nahi aayi.

## Pehli dafa setup (app ke andar Guide tab hai)

1. App kholo, **Guide** tab mein jao.
2. **"Mic + Phone permissions do"** dabao aur sab Allow kar do.
3. **"Call Recorder Helper Accessibility ON karo (lazmi)"** dabao.
   Settings khulegi, wahan **Installed apps** (ya Downloaded apps) mein
   ja kar **"Call Recorder Helper"** ko ON kar do.
   **Ye sab se ahem step hai:** ye ON na ho to Android call ke doran
   mic ki awaz nahi deta aur recording khali/khamosh banti hai.
   Ye messages nahi parhta.
4. **"Battery settings kholo"** se app ki battery **Unrestricted** kar do,
   taake Motorola call ke waqt app band na kar de.
5. Bas. Ab ek test call karke dekho, recording Recordings tab mein
   nazar aayegi.

## Ek zaroori baat

Call record karna har jagah qanooni tor par ek jaisa nahi hota.
Ye app apne personal use ke liye hai, dusray ki ijazat ke baghair
recording share karne se pehle soch lena.

## v1.1 fix (awaz na aane ka masla)
Pehle VOICE_COMMUNICATION audio source use hota tha, call ke doran Android dusri app ko khamosh data deta hai, is liye recording banti thi lekin awaz nahi aati thi. Ab MIC source hai, pehle 1 second khamoshi check karke fallback (effects band / dusra source) hota hai, aur halki awaz par gain lagta hai. Guide tab mein "Test Recording (5 second)" button hai — bina call kiye mic test karne ke liye.

## v1.2 fix (khali/khamosh files ka asal ilaaj)
Android 10 ke baad call ke doran aam MIC source dusri app ko khamosh
(zero) data deta hai — file banti thi, awaz nahi aati thi. Asal rasta
ye hai: Accessibility service ON + foreground service + audio source
VOICE_RECOGNITION. Ab app yehi karti hai. Saath ye bhi theek kiya:
- Pehle 1 second khamoshi dekh kar source badalna band (call uthte hi
  koi bolta nahi, app ghalat source par chali jati thi). Ab Android ka
  apna "silenced" signal check hota hai.
- Echo canceller / noise suppressor hataye (woh speaker wali dusray
  banday ki awaz mita dete thay), gain 2.5 guna kar diya.
- Sample rate hamesha 16 kHz (VOICE_RECOGNITION ka asal rate).
- Agar phir bhi poori recording khamosh ho to file ke naam par
  "(awaz nahi aayi)" lag jata hai aur notification wajah batati hai.
- Atka hua recording flag (app kill honay par) khud saaf ho jata hai.
