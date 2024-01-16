Jak si nainstalovat wrp-systém?

**Pro WRP systém budete potřebovat node.js hosting.** Jednoduše server který bude provozovat discord bota. Jsou různé hostingy, které se tváří že jsou zdarma, ale ne vždy tomu tak je.

Seznam námi doporučovaných hostingů:
[vagonbrei.eu - od 15 korun/měsíc](https://www.vagonbrei.eu)
[vexyhost.com - od 1$/měsíc](https://vexyhost.com/discord-hosting/)
[jetstax.com - od 0.75$/měsíc](https://jetstax.com/en/game-servers/discord-bot-hosting)
[Více v našem chatu na discordu](https://discord.gg/W9X32Ta8MW)

**Lze hostovat i na vlastním počítači/zařízení (nedoporučujeme pokud nemáte vysoké zkušenosti s node.js)**


# Nastavení discord aplikace
 1. [Běžte na discord developer portal](https://discord.com/developers/applications)

 2. Přihlašte se

 3. Udělejte novou aplikaci nebo otevřete tu kterou chcete použít
 
 ![enter image description here](https://www.webpagescreenshot.info/image-url/Vnh_Zt3qB)
 
 4. Zmáčkněte tlačítko bot
 
 
 ![enter image description here](https://www.webpagescreenshot.info/image-url/uURr4YUPi)
 
 5. Zde si můžete upravit bota
 
 ![enter image description here](https://www.webpagescreenshot.info/image-url/5a57P2hE5)
 
 6. Nás ale zajímá token klikněte na talčítko reset token
 
 8. A kopírujte token který vám to dalo. Ten následně vložte do nastaveni.json na místo kde je `"token": ""`.
 
 10. Pro client id musíme jít do OAuth2
 
 ![enter image description here](https://www.webpagescreenshot.info/image-url/ia1UkFt54)
 
 9. Zkopírujte clientId a dejte ho do nastaveni.json taky na místo `"clientId:" ""`
 
 10. Přizvěte vašeho bota na váš server. Pomocí URL Generatoru pod OAuth2. Tam zaškrtněte volby, které vidíte na obrázku. Poté otevřete odkaz který se vám vygeneruje a postupujte jakoby jste normálně zval bota.

![](https://ctrlv.cz/shots/2024/01/16/ubOP.png)
![](https://ctrlv.cz/shots/2024/01/16/KKIg.png)

# Nastavení bota na serveru
 1. Nainstalujte zip s systémem který vám byl poskytnut při zakoupení produktu a extrahujte ho.
 2. Nastavte nastavení v `nastaveni/nastaveni.json`
``` "LICENSE_KEY": "LICENCE KEY KTERÝ JSTE DOSTAL PŘI ZAKOUPENÍ",
  "VERZE": "VERZE BOTA (NEMĚŇTE)",
  "token": "TOKEN VAŠÍ DISCORD APLIKACE (Bod č. 8 u předešlého článku)",
  "clientId": "CLIENTID VAŠÍ DISCORD APLIKACE (Bod č. 9 u předešlého článku)",
  "GUILD_ID": "ID SERVERU NA KTERÉM BUDE BOT PŮSOBIT",
  "INTERACTIONLOG": CHCETE ZAZNAMENÁVAT INTERAKCI, KTEROU UŽIVATEL VAŠEMU BOTOVI POŠLE, DO .TXT SOUBORU? true - ANO / false - NE,
  "SHEET_ID": "ID GOOGLE TABULKY FRAKCÍ",



  "ATEAM_ROLE_ID": "ID ROLE A-TEAMU",

  "HRAC_ROLE_ID": "ID ROLE HRÁČŮ",
  "CEKANASCHVALENI_ROLE_ID": "ID ROLE ČEKAJÍCÍ NA SCHVÁLENÍ CHARAKTERU",
  "WHITELISTED_ROLE_ID": "ID ROLE KTERÁ DOSTALA WHITELIST A MŮŽE SI UDĚLAT POSTAVU",
  "WARN1_ROLE_ID": "ID ROLE PRVNÍHO WARNU",
  "WARN2_ROLE_ID": "ID ROLE DRUHÉHO WARNU",
  "WARN3_ROLE_ID": "ID ROLE TŘETÍHO WARNU",

  "POLICIE_ROLE_ID": "ID ROLE POLICISTŮ",
  "HZS_ROLE_ID": "ID ROLE HASIČŮ",
  "ZZS_ROLE_ID": "ID ROLE ZÁCHRANÁŘŮ",
  "DISPECINK_ROLE_ID": "ID ROLE DISPEČINKU",
  "MESTSKA_POLICIE_ROLE_ID": "ID ROLE MĚSTSKÉ POLICIE",

  "URADAUTA_ROLE_ID": "ID ROLE ÚŘEDNÍKA KTERÝ MŮŽE REGISTROVAT AUTA",



  "PRUKAZY_CHANNEL_ID": "ID CHANNELU DO KTERÉHO SE POSÍLÁ LOG PRŮKAZŮ (Ridicak, obcanka) ",
  "PARKOVACI_LISTKY_CHANNEL_ID": "1082634590004453536",
  "POKUTY_CHANNEL_ID": "ID CHANNELU DO KTERÉHO SE POSÍLÁ LOG POKUT",
  "ZBROJAKY_CHANNEL_ID": "ID CHANNELU DO KTERÉHO SE POSÍLÁ LOG ZBROJNÍCH PRŮKAZŮ",

  "BLACKLIST_CHANNEL_ID": "ID CHANNELU DO KTERÉHO SE POSÍLÁ LOG BLACKLISTŮ",
  "WARN_CHANNEL_ID": "ID CHANNELU DO KTERÉHO SE POSÍLÁ LOG WARNŮ",
  "TRANSAKCE_CHANNEL_ID": "ID CHANNELU DO KTERÉHO SE POSÍLÁ LOG TRANSAKCÍ",

  "RIDICAK_INFO_CHANNEL_ID": "ID CHANNELU DO KTERÉHO SE POSÍLÁ EMBED S MOŽNOSTÍ ZAKOUPENÍ ŘIDIČSKÉHO OPRÁVNĚNÍ",
  "ZBROJAK_CHANNEL_ID": "ID CHANNELU DO KTERÉHO SE POSÍLÁ EMBED S MOŽNOSTÍ ZAKOUPENÍ ZBROJNÍHO OPRÁVNĚNÍ",
  "REGISTRACE_AUT_CHANNEL_ID": "ID CHANNELU DO KTERÉHO SE POSÍLÁ EMBED S MOŽNOSTÍ ZAKOUPENÍ REGISTRACE AUTA",
  "NAKUP_A_PRONAJEM_DOMU_CHANNEL_ID": "ID CHANNELU DO KTERÉHO SE POSÍLÁ EMBED S MOŽNOSTÍ ZAKOUPENÍ NEBO PRONÁJMU DOMU",

  "START_CHANNEL_ID": "ID CHANNELU DO KTERÉHO SE POSÍLÁ EMBED S MOŽNOSTÍ REGISTRACE CHARAKTERU",
  "OVERENICHARAKTERU_CHANNEL_ID": "ID CHANNELU DO KTERÉHO SE POSÍLÁ EMBED S MOŽNOSTÍ SCHVÁLIT CHARAKTER"
```
 3. Nastavení client-secret pro tabulku s frakcemi
### [Udělejte to co je v tomto youtube videu 0:30 - 4:39](https://www.youtube.com/watch?v=PFJNJQCU_lo&ab_channel=JamesGrimshaw)
Soubor který jste stáhli přejmenujte na `client-secret.json` a vložte ho do složky `nastaveni/`
 4. **Spusťte bota! (nyní by jste měli mít hotovo)**
# **NECHÁPETE TOTO A NECHCE SE VÁM TO DĚLAT?** Kontaktujte nás, ke každému zakoupení WRP-SYSTEM máte nastavení od nás zdarma!