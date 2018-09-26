SistasVoiceSolution Production kurulumu için aşağıdaki adımların izlenmesi gerekmektedir.
1. “https://github.com/SistasYazilimGrubu/SistasVoiceSolution/releases” adresine girilir ve **SistasVoiceSolution v1.3.0 RC-5** versiyonu altındaki aşağıdaki işaretli dosyalar indirilir.

<div align="center"> <a href="https://ibb.co/me35hU"><img src="https://preview.ibb.co/kPc999/Capture1.png" alt="Capture1" border="0"></a> </div>
<br>

2. **SistasSVR.rar** dosyası “C:/” dizinine çıkartılır.

<br>
<div align="center"><a href="https://ibb.co/hrOAXU"><img src="https://preview.ibb.co/hz68K9/Capture2.png" alt="Capture2" border="0"></a> </div>

<br>

3. ****C:\SistasSVR\VoiceExplorer\build\\**** yolunda bulunan **"voice_explorer_run"** dosyası **Notepad++** veya **VS Code** yardımıyla birlikte açılır. Default olarak gelen konfigürasyon ayarları, daha önce oluşturulmuş veri tabanı ve kullanıcı bilgileriyle değiştirilmesi gereklidir.

<br>

````
set  DB_PROPS=
set  DB_PROPS=%DB_PROPS% --spring.jpa.database= SQL_SERVER
set  DB_PROPS=%DB_PROPS% --spring.jpa.database-platform= org.hibernate.dialect.SQLServer2012Dialect
set  DB_PROPS=%DB_PROPS% --spring.datasource.url= "jdbc:sqlserver://192.168.99.100:1433;database=sis-voice"
set  DB_PROPS=%DB_PROPS% --spring.datasource.username= sa
set  DB_PROPS_SEC= --spring.datasource.passwor= sistas2015development
````
<br>

Uygulamanın gerekli ayarlarını yaptıktan sonra **“Command Promt (CMD)”** uygulaması yönetici yetkileri ile çalıştırılır. CMD üzerinden **"cd C:\SistasSVR\VoiceExplorer\build"** komutu ile kurulum klasörüne girilir. **"voice_explorer_run"** çalıştırılır ve **Voice explorer** kurulumu yapılır.

<br>

4. Aynı işlemler **C:\SistasSVR\VoiceRegistry\build\voice_registry_run** ve **C:\SistasSVR\VoiceSearch\build\voice_search_run** için yapılır. İşlem sonunda **VoiceExplorer**, **VoiceRegistry**, **VoiceSearch** kurulumu bitecektir. Servislerden kontrol edildiğinde, aşağıdaki görüntünün alınması durumunda kurulumun başarıyla gerçekleştiği görülür.
<br>
<div align="center"> <a href="https://ibb.co/kWNFGp"><img src="https://preview.ibb.co/n4ypbp/Capture3.png" alt="Capture3" border="0"></a> </div>
<br>

5. İlk aşamada indirilen ikinci dosya olan **SistasVoiceSetup20.exe** çalıştırılır. Kurulum adımları sırasıyla tamamlanır. Kurulum sırasında yüklenmesi istenilen servisler seçilir. Servislerin veri tabanı ayarları, kullanılan veritabanı bilgileriyle değiştirilir. Gerekli konfigürasyon adımları tamamlandığında **VoiceAdmin, VoiceAgent, VoiceServer, VoiceBatch** doğru bir şekilde yüklenmesi gerekmektedir. Servislerden kontrol edildiğinde, aşağıdaki görüntünün alınması durumunda kurulumun başarıyla gerçekleştiği görülür.
<br>
<div align="center"> <a href="https://ibb.co/fxPvGp"><img src="https://preview.ibb.co/dXWLhU/Capture4.png" alt="Capture4" border="0"></a></div>
<br>

6. Uygulamaların çalıştığını kontrol etmek için “Jhipster Registry” sayfası açılır. (http://localhost:8761/) Aşağıdaki görüntü aldığında, tüm servislerin başarıyla çalıştığı görülür.
<br>
<div align="center"> <a href="https://ibb.co/kxShXU"><img src="https://preview.ibb.co/cVvrRp/Capture5.png" alt="Capture5" border="0"></a></div>
<br>

**Not:** Kurulum esnasında SSL hatası alındığı durumda, **SistasVoiceServer.exe.Config** ve **SistasVoiceBatch.exe.Config** dosyalarında bulunan ConnectionString konfigürasyon bağlantı ayarlarına **"SslMode=none;"** eklenmelidir. 

``
<add key="ConnectionString" value="server=localhost; port=3306; database=sis-voice; user=root; password=XXXX; SslMode=none;"/>
``

