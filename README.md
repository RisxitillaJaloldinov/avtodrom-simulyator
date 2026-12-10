# Avtodrom simulyatori

O‘zbekistondagi haydovchilik guvohnomasi amaliy imtihoniga tayyorlanish uchun 3D mashq o‘yini. Avtodromdagi 12 ta mashq imtihondagi tartibda keladi, xatolar uchun jarima ballari avtomatik hisoblanadi, natijalar saqlanib boradi.

![O‘yindan ko‘rinish](docs/oyin.jpg)

## Qanday ochiladi

O‘yin brauzerda ochiladi: **https://risxitillajaloldinov.github.io/avtodrom-simulyator/**

Chrome yoki Edge tavsiya etiladi. PS4 pulti ham shu brauzerlarda ishlaydi.

## Menyu

![Menyu](docs/menyu.jpg)

1. **Mashina:** Nexia 3, Cobalt, Onix, Malibu yoki C toifa yuk mashinasi. Har birining o‘lchami va burilish radiusi real, maydon tanlangan mashinaga moslashadi.
2. **Rejim:** *To‘liq imtihon* (100 jarima ballda to‘xtaydi) yoki *Alohida mashq* (bitta mashqni maslahatlar bilan qayta-qayta mashq qilish).
3. **Uzatmalar qutisi:** *Mexanika* (imtihondagidek) yoki *Avtomat* (faqat gaz va tormoz).
4. **Boshqaruv:**
   - *Oddiy:* mufta o‘zi ishlaydi, dvigatel o‘chmaydi.
   - *Real:* muftani o‘zingiz bosasiz, xato qilsangiz dvigatel o‘chadi.

## PS4 pulti

![PS4 pulti tugmalari](docs/pult.svg)

| Tugma | Vazifasi |
|---|---|
| Chap stik | Rul |
| R2 | Gaz |
| L2 | Tormoz. Avtomat qutida to‘xtab, ushlab tursangiz orqaga yuradi |
| L1 / R1 | Chap / o‘ng burilish chirog‘i |
| ▲ / ▼ | Uzatma yuqoriga / pastga |
| ○ | Qo‘l tormozi |
| □ | Xavfsizlik kamari |
| △ | Avariya chirog‘i |
| ✕ | Mufta (faqat Real rejimda, bosib turiladi). Menyuda imtihonni boshlaydi |
| ◄ | Dvigatelni yoqish |
| ► yoki sensor panel | Kamera: orqadan, salondan (ko‘zgular bilan), tepadan |
| O‘ng stik | Atrofga qarash |
| Options / Share | Pauza / mashqni qayta boshlash |

Menyuda L1 va R1 bilan mashina tanlanadi. Pult USB yoki Bluetooth orqali ulanadi, istalgan tugmani bosganda o‘yin uni taniydi.

## Klaviatura

| Tugma | Vazifasi |
|---|---|
| W yoki ↑ | Gaz |
| S yoki ↓ | Tormoz (avtomatda to‘xtab ushlab tursangiz orqaga) |
| A D yoki ← → | Rul |
| E / Q | Uzatma yuqoriga / pastga |
| Probel | Qo‘l tormozi |
| Shift | Mufta (faqat Real rejimda) |
| K | Xavfsizlik kamari |
| Z / C | Chap / o‘ng burilish chirog‘i |
| X | Avariya chirog‘i |
| I | Dvigatelni yoqish |
| V | Kamerani almashtirish |
| [ va ] | Chapga / o‘ngga qarash |
| Esc | Pauza |
| R | Mashqni qayta boshlash (mashq rejimida) |
| Y | Pastdagi “Keyingi qadam” yordamchisini yoqish yoki o‘chirish |
| M | Ovoz |

## Joyidan qo‘zg‘alish

1. Kamarni taqing: □ yoki K.
2. 1-uzatmaga o‘tkazing (avtomatda D): ▲ yoki E.
3. Chap burilish chirog‘ini yoqing: L1 yoki Z.
4. Qo‘l tormozini tushiring: ○ yoki Probel.
5. Gaz bering: R2 yoki W. Real rejimda muftani (✕ yoki Shift) bosib turib uzatmani yoqasiz va gaz bilan birga sekin qo‘yib yuborasiz.

Mashina joyida turganda pastda **“Keyingi qadam”** yozuvi chiqadi va nima qilish kerakligini aytadi.

## 12 ta mashq

| № | Mashq | Nima qilish kerak |
|---|---|---|
| 1 | Start | Kamar, chap chiroq, 30 soniya ichida yurib ketish |
| 2 | Piyodalar o‘tish joyi | STOP chizig‘idan o‘tmay to‘xtash va 3 soniya kutish |
| 3 | Estakada | Qiyalikda to‘xtash, orqaga 30 sm dan ko‘p ketmasdan qo‘zg‘alish |
| 4 | 90° burilishlar | Chiziqlarni bosmasdan, 2 daqiqa ichida o‘tish |
| 5 | Boks | Orqaga yurib boksga kirish, orqa g‘ildiraklar sariq chiziqqa yetsin |
| 6 | Chorraha | Svetoforga amal qilish, o‘ng chiroq bilan o‘ngga burilish |
| 7 | Ilon izi | 5 ta konusni navbat bilan aylanib, to‘xtamasdan o‘tish |
| 8 | Parallel parkovka | Orqaga yurib joyga kirish, mashina chiziqlar ichida to‘g‘ri tursin |
| 9 | Temir yo‘l kesishmasi | STOP oldida to‘liq to‘xtash va 3 soniya kutish |
| 10 | Tezlashish bo‘lagi | Tezlikni 20 km/soatdan oshirish, keyin sekinlashish |
| 11 | Avariya holatda to‘xtash | Signaldan keyin 2 soniyada tormoz, 3 soniyada avariya chirog‘i |
| 12 | Finish | O‘ng chiroq, zonada to‘xtash, qo‘l tormozini tortish |

Avariya signali imtihonda kutilmagan joyda chalinadi.

## Jarima ballari

**0–99 ball — topshirdi, 100 ball — topshirmadi.**

| Xato | Ball |
|---|---|
| Kamar taqilmagan, burilish chirog‘i yoqilmagan, tezlik 20 km/soatdan oshgan | 5 |
| Avariya chirog‘i o‘chirilmay yurib ketilgan | 10 |
| Mashq 2 daqiqadan ko‘p davom etgan | 15 |
| Chiziqdan chiqish, STOP da to‘xtamaslik, qiyalikda orqaga ketish, dvigatel o‘chishi, qo‘l tormozi bilan yurish, bir urinishda bajarmaslik | 20 |
| 30 soniyada yurib ketmaslik, tezlashish bo‘lagida 20 km/soatga yetmaslik | 25 |
| Qizil chiroqda o‘tish, konusni urib yuborish, 40 km/soatdan oshish, mashqni bajarmaslik | 100 |

To‘liq jadval o‘yindagi “Jarimalar jadvali” bo‘limida. Konus uchun jarimani u yerda 20 ballga o‘zgartirish mumkin.

## Natijalar

Har bir urinish shu brauzerda saqlanadi. Menyudagi “Natijalar” bo‘limida topshirilgan imtihonlar soni, o‘rtacha ball va eng ko‘p takrorlangan xatolarni ko‘rasiz.

## Eslatmalar

- Mashqlar ro‘yxati Vazirlar Mahkamasining 2021-yil 4-maydagi 272-son qaroridan olingan. Jarima ballari qaror ilovasi va imtihonga tayyorlov manbalariga tayanadi, markazlarda farq qilishi mumkin.
- Maydon o‘lchamlari rasmiy e’lon qilinmagan, ular mashina gabaritidan hisoblangan.
- Nexia 3, Cobalt va Malibu 3D modellari boshqa mualliflarniki, ularning huquqlari mualliflarda qoladi.
