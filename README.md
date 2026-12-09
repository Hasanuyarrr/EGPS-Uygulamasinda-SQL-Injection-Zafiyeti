# EGPS-Uygulamasinda-SQL-Injection-Zafiyeti (CVE talebi beklemede)

## Genel Bakış

EGPS (ENKA Global Procurement System), birden fazla ülkede eş zamanlı faaliyet gösteren şirketlerin satınalma talebi oluşturma, ihale açma, teklif karşılaştırma, sipariş yönetimi ve ambar/stok takibi süreçlerini tek bir sistem üzerinden yürütmesi amacıyla **ENKA Systems Yazılım A.Ş.** tarafından geliştirilen, ASP.NET MVC tabanlı kurumsal bir web uygulamasıdır. Ürün, geliştiricisinin bağlı bulunduğu grup şirketlerinin yanı sıra **dış müşterilere de satılmaktadır**; üreticinin ve iş ortaklarının kamuya açık tanıtım materyallerinde, ürünün farklı kurumların büyük ölçekli altyapı projelerinde kullanıldığı belirtilmektedir.

Uygulamanın **özel rapor üretim modülünde**, raporun hangi veri kaynağından üretileceğini belirleyen istek parametresinin, sunucu tarafında herhangi bir doğrulamaya veya izin listesi kontrolüne tabi tutulmadan, parametrik sorgu kullanılmaksızın doğrudan SQL sorgusunun `FROM` ifadesine birleştirildiği tespit edilmiştir. Bu durum, uygulamaya kimlik doğrulaması yapmış ve **herhangi bir yetki düzeyine sahip** bir kullanıcının, veritabanı üzerinde kendi belirlediği SQL ifadelerini çalıştırabilmesine imkân tanımaktadır.

Zafiyetin şiddetini belirleyen ikinci ve bağımsız bir unsur, uygulamanın veritabanına bağlanırken kullandığı hesabın **Microsoft SQL Server `sysadmin` sunucu rolüne** üye olmasıdır. Bu yapılandırma, enjeksiyonun etkisini uygulamanın kendi veritabanıyla sınırlı olmaktan çıkarmakta; aynı veritabanı örneğinde barındırılan tüm veritabanlarına ve işletim sistemi düzeyine taşımaktadır.

Zafiyet, kurulum veya altyapı kaynaklı bir yapılandırma hatası değildir. Sorun, parametrenin sorguya birleştirildiği **uygulama kodundaki tasarım hatasından** kaynaklanmaktadır; bu nedenle ürünün tüm kurulumlarını etkilemesi beklenmektedir.

## Zafiyetin Keşfi

Zafiyet, yetkili bir sızma testi kapsamında, uygulamanın rapor modülünün incelenmesi sırasında tespit edilmiştir. Keşif süreci aşağıdaki adımlarla ilerlemiştir.

**1. Yüzey incelemesi.** Uygulamanın rapor ana ekranları (`Report/POMain`, `Report/MRMain`, `Report/RFQMain`) indirilerek içerdikleri bağlantılar ve istemci tarafı betikler çıkarılmıştır. Bu inceleme sonucunda otuzun üzerinde rapor uç noktası belirlenmiş; bunların büyük bölümünün veri grid'lerini OData üzerinden beslediği görülmüştür. OData uçları ayrıca test edilmiş ve enjeksiyona kapalı oldukları belirlenmiştir.

**2. Farklı davranan uç noktanın belirlenmesi.** Rapor listesindeki bağlantılar arasında, diğerlerinden farklı bir biçimde parametre alan bir uç nokta dikkat çekmiştir:

```
/EGPS/Report/CustomReport?dataModel=vPOMain&ReportName=PO_Main
/EGPS/Report/CustomReport?dataModel=_qvPendingPOCosts&ReportName=PendingPOsbyCostCode&sampleCount=10
/EGPS/Report/CustomReport?dataModel=vPOLineItemApproved5Years&ReportName=POLineItemApproved5Years
```

`dataModel` parametresinin taşıdığı değerler (`vPOMain`, `_qvPendingPOCosts`, `vPOLineItemApproved5Years`), biçimleri itibarıyla **veritabanı görünüm (view) adlarıdır.** Bir istek parametresinin doğrudan bir veritabanı nesne adı taşıması, sunucu tarafında bu değerin sabit bir eşleme üzerinden mi çözümlendiği yoksa sorguya mı birleştirildiği sorusunu doğurmuş ve parametre bu yönde sınanmıştır.

**3. Sorgu yapısının açığa çıkması.** Parametre boş değerle gönderildiğinde uygulamanın döndürdüğü hata mesajı, parametrenin sorgu içindeki konumunu doğrudan ortaya koymuştur:

```
GET /EGPS/Report/CustomReport?dataModel=&ReportName=X

HTTP/1.1 500 Internal Server Error
"Incorrect syntax near the keyword 'WHERE'."
```

Bu mesaj, sunucuda çalıştırılan sorgunun `SELECT ... FROM {dataModel} WHERE ...` biçiminde olduğunu göstermektedir: parametre boş kaldığında `FROM` ile `WHERE` anahtar sözcükleri yan yana gelmekte ve sözdizimi hatası oluşmaktadır. Parametre bir izin listesinden çözümlenseydi, boş veya geçersiz bir değer sorguya hiç ulaşmayacak ve uygulama düzeyinde reddedilecekti. Alınan hata, değerin **doğrudan sorguya birleştirildiğinin** ilk kanıtıdır.

**4. Enjeksiyonun doğrulanması.** Parametrenin yalnızca sorguyu bozmakla kalmayıp yapısını da değiştirebildiği, geçerli bir görünüm adının ardına ek koşul eklenerek sınanmıştır. Eklenen ifadelerin sorgunun parçası olarak çalıştırıldığı, isteklerin hatasız biçimde rapor döndürmesiyle doğrulanmıştır.

**5. Veri çıkarımının kanıtlanması.** Zafiyetin veri okunmasına da imkân tanıdığı, veri türü dönüşüm hatasından yararlanan yöntemle gösterilmiştir. Bu yöntemde, çalıştırılan sorgunun sonucu sayısal bir türe dönüştürülmeye zorlanmakta; dönüşüm başarısız olduğunda veritabanı motorunun ürettiği hata mesajı, sorgu sonucunu metin olarak açığa çıkarmaktadır. Uygulamanın ayrıntılı veritabanı hata mesajlarını istemciye iletmesi, bu yöntemi doğrudan uygulanabilir kılmıştır:

```
HTTP/1.1 500 Internal Server Error
"Conversion failed when converting the nvarchar value '<veritabanı adı>' to data type int."
```

Hata mesajında dönen değerin, sorgunun çalıştırıldığı veritabanının adı olması, **keyfi SQL sorgularının çalıştırılabildiğini ve sonuçlarının okunabildiğini** kesin olarak kanıtlamıştır.

**6. Yetki bağlamının belirlenmesi.** Aynı yöntemle veritabanı bağlamı ve hesap yetkileri sorgulanmıştır. Bu aşamada, mantıksal değer döndüren sorguların sayısal türe sorunsuz dönüştürülebildiği ve hata üretmediği görülmüş; sonuçlar metin biçimine zorlanarak okunmuştur. Veritabanı hesabının `sysadmin` sunucu rolüne üye olduğu bu adımda tespit edilmiştir.

**7. Kapsamın ölçülmesi.** `sysadmin` yetkisinin uygulamanın kendi veritabanıyla sınırlı olmadığı, aynı örnekteki diğer veritabanlarının şema bilgisi sorgulanarak doğrulanmıştır. Bu aşamada **yalnızca tablo sayıları ve nesne adları sorgulanmış, hiçbir kayıt içeriği okunmamıştır.**

## Etki

Uygulamaya kimlik doğrulaması yapmış, standart yetkiye sahip bir kullanıcı aşağıdakileri gerçekleştirebilmektedir:

- **Veritabanı sunucusundaki tüm verilere erişim.** `sysadmin` yetkisi nedeniyle etki, uygulamanın kendi veritabanıyla sınırlı kalmamaktadır. Test edilen kurulumda aynı örnekte yirmi veritabanının barındırıldığı; bunlar arasında platformun **merkezî kimlik doğrulama veritabanının**, **doküman yönetim sisteminin**, **finans sisteminin** ve kurumsal kaynak planlama entegrasyonuna ait veritabanlarının bulunduğu belirlenmiştir. Bu durum, web arayüzü güvenli olan uygulamaların verilerinin dahi bu zafiyet üzerinden erişilebilir olması anlamına gelmekte ve uygulamalar arasındaki güvenlik ayrımını fiilen ortadan kaldırmaktadır.

- **Kimlik doğrulama altyapısının ele geçirilmesi.** Merkezî kimlik doğrulama veritabanına erişim; kullanıcı hesaplarının, parola saklama değerlerinin ve aktif oturum jetonlarının elde edilmesine olanak tanımaktadır. Aynı veritabanında, uygulamanın dizin hizmetine (Active Directory) bağlanmak için kullandığı hesaplara ait kimlik bilgilerinin saklandığı bir tablo bulunmaktadır. Dizin hizmetine bağlanma işlemi parolanın geri döndürülebilir biçimde saklanmasını zorunlu kıldığından, bu kayıtların elde edilmesi saldırının etkisini web uygulaması sınırlarının dışına taşımakta ve kurumsal dizin altyapısına erişim imkânı doğurmaktadır.

- **Veri bütünlüğünün bozulması.** `sysadmin` yetkisi yalnızca okuma değil, yazma ve silme işlemlerine de imkân tanımaktadır. Bir satınalma sistemi söz konusu olduğundan; sipariş kayıtlarının, tedarikçi tekliflerinin ve onay süreçlerinin değiştirilmesi doğrudan mali sonuç doğurabilecek niteliktedir.

- **İşletim sistemi düzeyinde kod çalıştırma.** `sysadmin` rolü, işletim sistemi komutu çalıştırmaya imkân tanıyan bileşenin (`xp_cmdshell`) yapılandırma yoluyla etkinleştirilmesine izin vermektedir. Test edilen kurulumda söz konusu bileşenin devre dışı olduğu görülmüş, ancak yapılandırmayı değiştirme yetkisinin mevcut hesapta bulunduğu doğrulanmıştır. Bu adım, üretim ortamında yapılandırma değişikliği ve kod çalıştırma anlamına geleceğinden **bilinçli olarak denenmemiştir.**

- **Kişisel verilere erişim.** Erişim kapsamındaki veritabanlarında, kurum çalışanlarına ve kurum dışı tedarikçi temsilcilerine ait ad-soyad, e-posta adresi, telefon numarası ve adres bilgileri bulunmaktadır. Kapsam tespiti amacıyla yapılan kayıt sayımında, yalnızca tedarikçi iletişim tablosunda otuz altı bini aşkın kayıt bulunduğu belirlenmiştir. Bu kayıtların önemli bir bölümü kurum çalışanı olmayan üçüncü kişilere aittir.

Zafiyetin istismarı için özel bir araç veya kullanıcı etkileşimi gerekmemektedir.

## Teknik Ayrıntı

Zafiyetli uç nokta, özel rapor üretim modülüdür:

```http
GET /EGPS/Report/CustomReport?dataModel=<DEĞER>&ReportName=<rapor adı> HTTP/1.1
Host: <kurulum adresi>
Cookie: <geçerli oturum>
```

`dataModel` parametresi, raporun üretileceği veritabanı görünümünün adını taşımakta ve sunucu tarafında sorgunun `FROM` ifadesine birleştirilmektedir. Parametrenin davranışı aşağıdaki gibi gözlenmiştir:

| Gönderilen değer | Sunucu yanıtı | Yorum |
|---|---|---|
| Geçerli görünüm adı | `200 OK` — rapor üretilir | Normal işleyiş |
| Boş değer | `500` — `Incorrect syntax near the keyword 'WHERE'` | Sorgu yapısı açığa çıkar |
| Var olmayan nesne adı | `500` | Değer sorguya ulaşıyor; izin listesi yok |
| Geçerli ad + eklenmiş koşul | `200 OK` — rapor üretilir | **Enjeksiyon doğrulandı** |
| Geçerli ad + tür dönüşümü hatası üretecek koşul | `500` — sorgu sonucu hata mesajında döner | **Veri çıkarımı doğrulandı** |

Zafiyet hem `GET` hem de `POST` istekleriyle tetiklenebilmektedir. Bu nedenle, yalnızca istek adresi (URL) üzerinde çalışan tespit ve engelleme kuralları saldırıyı fark etmeyecektir.

### İstismarı Kolaylaştıran Etkenler

- **Ayrıntılı veritabanı hata mesajları istemciye iletilmektedir.** Bu, zafiyeti kör (blind) çıkarım gerektiren bir soruna değil, doğrudan hata tabanlı veri okumaya dönüştürmekte ve istismarı belirgin biçimde kolaylaştırmaktadır.
- **Hata mesajı taşıma kapasitesi ölçülmüştür.** Yapılan sınamada 400 karakterlik bir değerin eksiksiz döndüğü, 800 karakterde yanıtın kesildiği görülmüştür. Bu, **istek başına 400 karaktere kadar veri çıkarımının mümkün olduğu** anlamına gelmektedir ve otomatikleştirilmiş bir saldırıda sızdırma hızını doğrudan belirlemektedir.
- **Veritabanı hesabı `sysadmin` yetkisine sahiptir.** Bu, zafiyetin etkisini tek bir veritabanından tüm sunucuya taşıyan belirleyici unsurdur.
- **Kayıt sayısı parametresinin üst sınırı yoktur.** Aynı uç noktadaki `sampleCount` parametresi tamsayı olarak işlenmekte ve enjeksiyona kapalı olmakla birlikte, üst sınır tanımlanmamıştır; yüksek bir değer verildiğinde sunucunun tek bir istekte megabaytlar düzeyinde yanıt ürettiği gözlenmiştir. Bu, toplu veri çıkarımını kolaylaştırmakta ve kaynak tüketimi açısından ayrıca risk oluşturmaktadır.

### Aynı Uç Noktada Denenip Zafiyetli Bulunmayan Parametreler

Zafiyetin kapsamının doğru belirlenmesi açısından, aynı uç noktadaki diğer parametreler ayrıca sınanmıştır:

- **`ReportName`:** Üç farklı yük biçimiyle denenmiş, hiçbirinde enjeksiyon gözlenmemiştir; istekler normal rapor döndürmüştür.
- **`sampleCount`:** Tamsayı olarak işlenmektedir. Negatif değer verildiğinde alınan `"A TOP N or FETCH rowcount value may not be negative."` hatası, değerin `TOP (N)` ifadesinde kullanıldığını ancak dizgi olarak birleştirilmediğini göstermektedir. Enjeksiyona kapalıdır; yalnızca yukarıda belirtilen üst sınır eksikliği söz konusudur.

**Zafiyet münhasıran `dataModel` parametresindedir.**

### Kimlik Doğrulama Gereksinimi

Zafiyetin istismarı geçerli bir oturum gerektirmektedir; kimlik doğrulaması yapılmamış istekler oturum açma sayfasına yönlendirilmektedir. Ancak test edilen kurulumda, uygulama ile aynı sunucuda çalışan dört ayrı uygulamanın **hata ayıklama arayüzünün kimlik doğrulaması olmaksızın erişilebilir** olduğu ve bu arayüzlerin canlı oturum çerezlerini ifşa ettiği tespit edilmiştir. Bu ikinci sorun, kurulum/yapılandırma kaynaklı ayrı bir bulgudur ve bu dokümanın konusu olan ürün zafiyetinden bağımsızdır; ancak iki sorunun bir arada bulunduğu kurulumlarda **kimlik doğrulama gereksinimi fiilen ortadan kalkmakta** ve zafiyet kimliği doğrulanmamış bir saldırgan tarafından istismar edilebilir hâle gelmektedir.

## İlişkili Zayıflıklar

| Kod | Zayıflık |
|---|---|
| **CWE-89** | Improper Neutralization of Special Elements used in an SQL Command ('SQL Injection') |
| **CWE-250** | Execution with Unnecessary Privileges |
| **CWE-209** | Generation of Error Message Containing Sensitive Information |

## Şiddet

**Kritik** — CVSS 3.1 taban puanı **9,9**

```
CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H
```

| Metrik | Değer | Gerekçe |
|---|---|---|
| Saldırı Vektörü | Ağ (`AV:N`) | Uygulama web üzerinden erişilebilir |
| Saldırı Karmaşıklığı | Düşük (`AC:L`) | Özel koşul veya zamanlama gerekmez |
| Gerekli Yetki | Düşük (`PR:L`) | Standart kullanıcı oturumu yeterlidir |
| Kullanıcı Etkileşimi | Gerekmez (`UI:N`) | — |
| Kapsam | Değişir (`S:C`) | `sysadmin` yetkisi etkiyi uygulamanın güvenlik sınırının ötesine taşır |
| Gizlilik / Bütünlük / Erişilebilirlik | Yüksek (`C:H/I:H/A:H`) | Tüm veritabanlarında okuma, değiştirme ve silme mümkündür |

Hata ayıklama arayüzü sorununun da bulunduğu kurulumlarda gerekli yetki `PR:N` seviyesine düşmekte ve taban puan **10,0**'a yükselmektedir.

## Etkilenen Sürümler

**202612041023 ve öncesi**

Ürün, kullanıcı arayüzünde veya sunucu yanıtlarında açık bir sürüm numarası yayımlamamaktadır. Yukarıdaki damga, uygulamanın statik kaynaklarına eklenen önbellek kırma parametresindeki (`?v=`) en güncel .NET zaman damgasının tarihe çevrilmesiyle elde edilmiştir ve test edilen kurulumun yapı tarihini göstermektedir (2026-12-04 10:23 UTC).

Zafiyet uygulama kodundaki bir tasarım hatasından kaynaklandığından, düzeltmenin yapıldığı yapıdan önceki tüm sürümlerin etkilenmiş kabul edilmesi gerekmektedir. Kesin sürüm aralığının üretici tarafından teyit edilmesi uygun olacaktır.

## Etkilenen Bileşen

Özel rapor üretim modülü — `Report/CustomReport` uç noktası, `dataModel` istek parametresi.

Aynı kod tabanı üzerinde geliştirilen diğer ürünlerde (ör. finans ve doküman yönetim modülleri) benzer bir kullanım bulunup bulunmadığı, bu testte kullanılan hesabın söz konusu uygulamalara erişim yetkisi olmadığından **doğrulanamamıştır.** Bu durum, ilgili uygulamaların güvenli olduğu anlamına gelmemektedir; üretici tarafından kaynak kod düzeyinde incelenmeleri gerekmektedir.

## Azaltıcı Önlemler

Kurulum sahiplerinin, kalıcı düzeltme yayımlanana kadar uygulayabileceği önlemler:

1. **Veritabanı bağlantı hesabından `sysadmin` sunucu rolü derhal kaldırılmalıdır.** Hesap, yalnızca kendi veritabanı üzerinde ve yalnızca ihtiyaç duyduğu nesneler üzerinde yetkilendirilmelidir. Bu tek adım, kod değişikliği gerektirmeden zafiyetin etkisini tek bir veritabanıyla sınırlandırmakta ve işletim sistemi düzeyine geçişi engellemektedir.
2. **Ayrıntılı veritabanı hata mesajlarının istemciye iletilmesi engellenmelidir.** Hata durumunda genel bir mesaj ve referans numarası döndürülmeli, ayrıntı yalnızca sunucu tarafındaki kayıtlara yazılmalıdır. Bu önlem, hata tabanlı veri çıkarımını doğrudan işlevsiz bırakmaktadır.
3. Özel rapor modülüne erişim, yalnızca ihtiyaç duyan kullanıcı rolleriyle sınırlandırılmalıdır.
4. Uygulama önünde web uygulaması güvenlik duvarı bulunuyorsa SQL enjeksiyonu kuralları etkinleştirilmelidir. Bu önlem yalnızca tamamlayıcı niteliktedir ve kod düzeltmesinin yerine geçmez.
5. Web sunucusu ve uygulama günlükleri, ilgili uç noktaya gelen olağandışı istekler açısından geriye dönük incelenmelidir. Hata tabanlı çıkarım saldırıları çok sayıda `500` yanıtı üretir ve günlüklerde belirgin iz bırakır.
6. İstismar izine rastlanması hâlinde, aynı veritabanı örneğindeki tüm veritabanlarının ihlal edilmiş kabul edilmesi; kullanıcı parolalarının sıfırlanması, oturumların sonlandırılması ve dizin hizmeti hesap parolalarının değiştirilmesi gerekmektedir. Kişisel veri içeren tablolara erişim söz konusu olduğundan ilgili mevzuat kapsamında ayrıca değerlendirme yapılmalıdır.

Kalıcı çözüm için üreticinin yapması gerekenler:

- Rapor veri kaynağı, istemciden gelen değerin sorguya birleştirilmesi yerine **sunucu tarafında tanımlı sabit bir eşleme** üzerinden çözümlenmelidir. İstemciden gelen değer yalnızca bu eşlemenin anahtarı olarak kullanılmalı, tanımlı listede bulunmayan istekler reddedilmelidir.
- Veritabanı nesne adları parametrik sorguya bağlanamayan öğelerdir; bu nedenle **izin listesi (allow-list) tek güvenli çözümdür.** Karakter filtreleme, kaçış uygulama veya değer temizleme yöntemleri bu bağlamda yetersiz kalacaktır.
- Ürün kurulum dokümantasyonu ve kurulum betikleri, veritabanına `sysadmin` yetkisine sahip bir hesapla bağlanmayı öngörmeyecek biçimde güncellenmeli; en az ayrıcalık ilkesine uygun ayrılmış bir veritabanı hesabı oluşturulmalıdır.
- Üretim yapılandırmasında ayrıntılı hata mesajlarının istemciye dönmesi engellenmelidir.
- `sampleCount` parametresi için makul bir üst sınır tanımlanmalıdır.
- Aynı kod yolunu kullanan **tüm rapor uç noktaları ve tüm ürünler** gözden geçirilmeli; düzeltme tek bir parametreyle sınırlı tutulmamalıdır.

## Sorumlu Açıklama Notu

Bu doküman, zafiyetin tetiklenmesine ait somut yük (payload) ve istismar kodlarını **bilinçli olarak içermemektedir**; yalnızca zafiyetin sınıfı, konumu, keşif süreci ve etkisi tanımlanmıştır. Teknik kanıtlar, koordineli açıklama süreci kapsamında üretici ve ilgili ulusal siber olaylara müdahale ekibiyle doğrudan paylaşılmaktadır.

Testler, ilgili kurumun yazılı izniyle yürütülen yetkili bir sızma testi kapsamında gerçekleştirilmiştir. Doğrulama sırasında **yalnızca okuma (`SELECT`) sorguları çalıştırılmış; hiçbir veri değiştirilmemiş, silinmemiş veya eklenmemiştir.** Veri çıkarımı, zafiyetin varlığını ve kapsamını kanıtlamaya yetecek asgari düzeyde (veritabanı adı, bağlanan hesap, sunucu adı, sürüm, yetki durumu, nesne ve kayıt sayıları) tutulmuş; **kişisel veri içeren tabloların içeriği okunmamıştır.** İşletim sistemi komutu çalıştırma yeteneği, yetkinin varlığı doğrulanmakla birlikte denenmemiştir.

## CVE Kimliği

Henüz atanmadı — CVE talebi beklemede

## Bulan

Hasan Hüseyin UYAR – Netlore Security

## Açıklama Takvimi

| Tarih | Olay |
|---|---|
| 2026-12-09 | Zafiyet, yetkili bir sızma testi sırasında tespit edildi ve doğrulandı |
| 2026-12-09 | Veritabanı hesabının `sysadmin` yetkisine sahip olduğu belirlendi; etki tüm veritabanı sunucusuna genişletildi |
| 2026-12-09 | Bulgu müşteriye raporlandı |
