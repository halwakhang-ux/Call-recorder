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
- Background shor kam karne ke liye app **noise suppressor, echo canceller
  aur automatic gain control** on rakhti hai, taake pankhay/traffic ki awaz
  kam ho aur dono awazein saaf sunai dein.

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
3. **"WhatsApp ke liye Accessibility on karo"** dabao. Settings khulegi,
   wahan **Installed apps** (ya Downloaded apps) mein ja kar
   **"WhatsApp Call Detect"** ko on kar do.
   Ye sirf WhatsApp call ki screen pehchanta hai, messages nahi parhta.
4. **"Battery settings kholo"** se app ki battery **Unrestricted** kar do,
   taake Motorola call ke waqt app band na kar de.
5. Bas. Ab ek test call karke dekho, recording Recordings tab mein
   nazar aayegi.

## Ek zaroori baat

Call record karna har jagah qanooni tor par ek jaisa nahi hota.
Ye app apne personal use ke liye hai, dusray ki ijazat ke baghair
recording share karne se pehle soch lena.
