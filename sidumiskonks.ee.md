# 1. HTTPS 
[Veebimajutus](https://www.veebimajutus.ee/blogi/veebimajutuses-on-https-nuud-tasuta-mis-see-on-ja-kas-su-kodulehel-on-seda-vaja) .ee pakub tasuta Let’s Encrypt´i SSL turvasertifikaate ning HTTPS sisaldub ilma lisatasuta juba standardpaketis. Iseteeninduses on olemas mugav tööriist kodulehe suunamiseks turvalise HTTPS-protokolli peale. 
![protokoll](http://www.tlu.ee/~kroots/randomfolder/protokoll.png)
![https](http://www.tlu.ee/~kroots/randomfolder/tellimine.png)

Admin kataloogi kaitsmine käib veebimajutuses samuti paari klikiga. 
![pwprotect](http://www.tlu.ee/~kroots/randomfolder/pwprotect.png)

# 2. Saidi sisu
sidumiskonks.ee on saatiline leht mille eesmärgiks on armatuuri sidumiskonksude müük. Leht ei ole epood, kuna tellimusi ei ole nii palju ning ostjateks ei ole enamasti tundmata isikud. Veebisait peab kuvama tutvustavat infot tootest, kasuliku mudeli tunnistust ning lihtsasti leitavaid kontaktandmeid. 
![sisu](http://www.tlu.ee/~kroots/randomfolder/sisu.png)

# 3. Post type 
Installitud plugin: Custom Post Type UI. Lõin uue 'postituse tüübi' tagasiside jaoks. Leht on ligipääsetav [siit](https://sidumiskonks.ee/tagasiside/). Lehele ei ole nuppu ega ligipääsu õiges lehestikus, sest kliendi lehel seda vaja pole. Post type on loodud eksamitöö jaoks. 
![posttype](http://www.tlu.ee/~kroots/randomfolder/posttype.png)

# 5. Kontaktivorm spämmitõrjeks
Installitud plugin: Free & Simple Contact Form Plugin - Pirateforms. [Kontaktivormi](https://sidumiskonks.ee/tagasiside/rtrth/) lisamiseks lehele tuleb lisada soovitud _post_'ile või _page_'ile lühikood [pirate_forms]. reCAPTCHA jaoks tuleb seadistada plugina _Fields Settings_'ite alt _spam trap_i lüngad.  
![vorm](http://www.tlu.ee/~kroots/randomfolder/vorm.png)

# 6. Analüütika
Installitud plugin: Woopra
![Woopra](http://www.tlu.ee/~kroots/randomfolder/Woopra.png)

# 8. Galerii ja näpuga _swipe_'imine
Installitud plugin: Master Slider
![Galerii](http://www.tlu.ee/~kroots/randomfolder/galerii.png)

# 9. 404 
error-404.php
![404code](http://www.tlu.ee/~kroots/randomfolder/404.png)

![404](http://www.tlu.ee/~kroots/randomfolder/pexels-photo-146128.jpg)

# 10. Otsing 
Intsallitud plugin: Add Search To Menu
![search](http://www.tlu.ee/~kroots/randomfolder/ootsing.jpg)

# 11. RSS
![RSS](http://www.tlu.ee/~kroots/randomfolder/feed.png)

# 12. XML saidikaart 
Installitud plugin: XML Sitemap Generator for WordPress 4.0.9
https://sidumiskonks.ee/sitemap.xml

# 13. Mobiilne 
![mobiilne vaade](http://www.tlu.ee/~kroots/randomfolder/mobiilne.jpg)

# 14. Varundamine väljaspool serverit
Installitud plugin: UpdraftPlus Backup
_UpdraftPlus Backup/Restore_'i abil saab enda lehte varundada endale sobivasse keskkonda. sidumiskonks.ee on varundatu google drive'i. Backupe lehest on võimalik teha kas manuaalselt või automaatselt mingi kindla aja tagant. 
![varundamine](http://www.tlu.ee/~kroots/randomfolder/varundus.png)

# 15. Favicon
![favicon](http://www.tlu.ee/~kroots/randomfolder/favicon.png)


# 18. Installeerimis juhis
sidumiskonks.ee veebilehe majutust teeb veebimajutus.ee. Veebileht kasutab veebimajutuse standart paketti mis sisaldab lehe majutamist ning ka worpressi tarkvara. Pakett sisaldab ka tasuta Let's Encrypt SSL turvasertifikaati. Httpsi jaoks tuleb tellida sertifikaat ja teha kodulehe suunamine valitud protokollile, kuid see käib kõik kahe klikiga. 
Wordpressi puhul on kasutatud enamus asjade jaoks pluginaid. Pluginate abil on lahenduse leidnud sellel lehel: ise loodud _post type_, reCAPTCHA lahendus,  lehe analüütika jälgimine, galerii, otsing, XML saidikaart. Pluginate installeerimiseks ja kasutamiseks on enamasti igal korralikul pluginal olemas dokumentatsioon. 

Peale pluginate on Wordpressil ka mugav kasutus _widgetite_ näol. Sellega on sellel veebisaidil lahendatud lehe _favicon_ ning RSS. 

Error 404 jaoks on loodud pilt ning lühikese html koodiga lisatud _theme'i_ error-404.php faili.  

