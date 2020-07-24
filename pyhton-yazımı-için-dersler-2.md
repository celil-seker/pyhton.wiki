# while Döngüsü


```python
a = 1
while a == 1: 
```

Buradaaadlıbirdeğişkenoluşturduk.Budeğişkenindeğeri1.Birsonrakisatırdaisewhile a == 1: gibibirifadeyazdık.Enbaştadasöylediğimizgibiwhilekelimesi,‘...iken,olduğu sürece’gibianlamlartaşıyor.Pythonprogramlamadilindekianlamıdabunaoldukçayakındır. Buradawhile a == 1ifadesiprogramımızaşöylebiranlamkatıyor: adeğişkeninindeğeri1olduğusürece... Gördüğünüzgibicümlemizhenüzeksik. Yanibellikibununbirdedevamıolacak. Ayrıca whileifadesininsonundaki:işaretindenanladığımızgibi,bundansonrageleceksatırgirintili yazılacak.Devamedelim


```python
a = 1
while a == 1: print("bilgisayar çıldırdı!")
```

BuradaPython’aşuemrivermişolduk: adeğişkeninindeğeri1olduğusürece,ekrana‘bilgisayarçıldırdı!’yazısınıdök
BuprogramıçalıştırdığımızdaPythonverdiğimizemresadakatleuyacakveadeğişkeninin değeri 1 olduğu müddetçe de bilgisayarımızın ekranına ‘bilgisayar çıldırdı!’ yazısını dökecektir.Programımızıniçindeadeğişkeninindeğeri1olduğuvebudeğişkenindeğerini değiştirecekherhangibirşeybulunmadığıiçinPythonhiçsıkılmadanekrana‘bilgisayar çıldırdı!’ yazısınıbasmayadevamedecektir. Eğersizdurdurmazsanızbudurumsonsuza kadardevamedebilir. BuçılgınlığabirsonvermekiçinklavyenizdeCtrl+C veyaCtrl+Z tuşlarınabasarakprogramıdurmayazorlayabilirsiniz. Buradaprogramımızısonsuzbirdöngüyesokmuşolduk(inﬁniteloop). Esasındasonsuz döngülergenelliklebirprogramhatasınaişareteder. Yaniçoğudurumdaprogramcının arzuettiğişeybudeğildir.Oyüzdendoğruyaklaşım,döngüyesoktuğumuzprogramlarımızı durduracakbirölçütbelirlemektir. Yaniöylebirkodyazmalıyızki,adeğişkeninin1 olan değeribirnoktadansonraartık1olmasınveböyleceonoktayaulaşıldığındaprogramımız dursun.KullanıcınınCtrl+Ctuşlarınabasarakprogramıdurdurmakzorundakalmasıpekhoş olmuyor.Gelinistersenizbusoyutifadeleribirazsomutlaştıralım. 


```python
a = 1
while a < 10: 
```

whileileverdiğimizilkörnektewhile a == 1gibibirifadekullanmıştık.Buifade; a‘nındeğeri1olduğumüddetçe... gibibiranlamageliyordu. while a < 10ifadesiise; a‘nındeğeri10‘danküçükolduğumüddetçe... anlamınagelir.İşteburadaprogramımızınsonsuzdöngüyegirmesiniengelleyecekbirölçüt koymuşolduk.Bunagöre,adeğişkenininşimdikideğeri1‘dir.Biz,a‘nındeğeri10‘danküçük olduğumüddetçebirişlemyapacağız.Devamedelim: 


```python
a = 1
while a < 10: print("bilgisayar yine çıldırdı!") 
```


```python
a = 1
while a < 10: a += 1 print("bilgisayar yine çıldırdı!")
```


```python
a = 1
while a < 10: a += 1 print(a) 
```


```python
while True: 
    soru = input("Yapmak istediğiniz işlemin numarasını girin (Çıkmak için q): ")
if soru == "q": print("çıkılıyor...") 
    break 
```


```python
giriş = """ (1) topla (2) çıkar (3) çarp (4) böl (5) karesini hesapla (6) karekök hesapla """
print(giriş)
while True: soru = input("Yapmak istediğiniz işlemin numarasını girin (Çıkmak için q): ")
if soru == "q": print("çıkılıyor...") break
elif soru == "1": sayı1 = int(input("Toplama işlemi için ilk sayıyı girin: ")) sayı2 = int(input("Toplama işlemi için ikinci sayıyı girin: ")) print(sayı1, "+", sayı2, "=", sayı1 + sayı2)
elif soru == "2": sayı3 = int(input("Çıkarma işlemi için ilk sayıyı girin: ")) sayı4 = int(input("Çıkarma işlemi için ikinci sayıyı girin: ")) 
   print(sayı3, "-", sayı4, "=", sayı3 - sayı4)
elif soru == "3": sayı5 = int(input("Çarpma işlemi için ilk sayıyı girin: ")) sayı6 = int(input("Çarpma işlemi için ikinci sayıyı girin: ")) print(sayı5, "x", sayı6, "=", sayı5 * sayı6)
elif soru == "4": sayı7 = int(input("Bölme işlemi için ilk sayıyı girin: ")) sayı8 = int(input("Bölme işlemi için ikinci sayıyı girin: ")) print(sayı7, "/", sayı8, "=", sayı7 / sayı8)
elif soru == "5": sayı9 = int(input("Karesini hesaplamak istediğiniz sayıyı girin: ")) print(sayı9, "sayısının karesi =", sayı9 ** 2)
elif soru == "6": sayı10 = int(input("Karekökünü hesaplamak istediğiniz sayıyı girin: ")) print(sayı10, "sayısının karekökü = ", sayı10 ** 0.5)
else: 
    print("Yanlış giriş.") 
    print("Aşağıdaki seçeneklerden birini giriniz:", giriş)  
```

whileTrueifadesişöylebiranlamagelir: Trueolduğumüddetçe... PekineTrueolduğumüddetçe? BuradaneyinTrueolmasıgerektiğinibelirtmediğimiziçin, aslındabukodparçasışuanlamageliyor: Aksibelirtilmediğisüreceçalışmayadevamet! Eğeryukarıdakiaçıklamayıbirazbulanıkbulduysanızşuörneğiinceleyebilirsiniz


```python
while True: 
print("Bilgisayar çıldırdı!") 
```


```python
if soru == "q": 
    print("çıkılıyor...") break 
```

# 2 For Döngüsü

for da tıpkı while gibi bir döngüdür. Yani tıpkı while döngüsünde olduğu gibi, programlarımızınbirdenfazlasayıdaçalışmasınısağlar.Ancakfordöngüsüwhiledöngüsüne göre biraz daha yeteneklidir. while döngüsü ile yapamayacağınız veya yaparken çok zorlanacağınızşeylerifordöngüsüyardımıylaçokkolaybirşekildehalledebilirsiniz. Yalnız,söylediğimizbucümleden, fordöngüsününwhiledöngüsünebiralternatifolduğu sonucunuçıkarmayın. Evet,whileileyapabildiğinizbirişlemiforiledeyapabilirsinizçoğu zaman,amabudöngülerin,bellivakalariçintekseçenekolduğudurumlardavardır.Zirabu ikidöngününçalışmamantığıbirbirindenfarklıdır. Şimdigelelimfordöngüsününnasılkullanılacağına... Dikkatlicebakın:


```python
tr_harfler = "şçöğüİı"
for harf in tr_harfler: 
print(harf)
```


```python
for değişken_adı in değişken: yapılacak_işlem 
```

değişken içindeki herbir öğeyi değişken_adı olarak adlandır: ve bu öğelerle bir işlem yap. 


```python
izinli_karakterler = "0123456789+-/*= "
for s in veri:
    if s not in izinli_karakterler: 
    print("Neyin peşindesin?!") quit()
hesap = eval(veri) 
```

# İlgiliAraçlar

1. rangeFonksiyonu

rangekelimesiİngilizcede‘aralık’anlamınagelir. BizPython’darange()fonksiyonunubelli biraralıktabulunansayılarıgöstermekiçinkullanıyoruz


```python
 for i in range(0, 10): 
        print(i)
```

range(ilk_sayı, son_sayı) 

Eğer range() fonksiyonununilkparametresi0 olacaksa,buparametreyibelirtmesekde olur.Yanimesela0‘dan10‘akadarolansayılarılisteleyeceksekrange()fonksiyonunuşöyle yazmamızyeterliolacaktır: 


```python
 for i in range(10):
        print(i) 
```

Kısacası,eğerrange()fonksiyonununkaçarkaçarsayacağınıdabelirtmekistiyorsak,parantez içinde,gereklibütünparametreleribelirtmeliyiz. Gördüğünüzgibi,range()fonksiyonunukullanarakbelirlibiraralıktakisayılarıalabiliyoruz. Pekibusayılarıterstenalabilirmiyiz?Elbette


```python
for i in range(10, 0, -1):
print(i)
```

2. passDeyimi


```python
 BizbudeyimiPyhon’da‘görmezdengel,hiçbirşeyyapma’ anlamındakullanacağız. 
```


```python
while True: sayı = int(input("Bir sayı girin: "))
if sayı == 0: break
elif sayı < 0: pass
else: 
print(sayı)
```

Buradaeğerkullanıcı0sayısınıgirerseprogramımızsonaerer(breakdeyiminibirazsonra inceleyeceğiz). Eğerkullanıcı0‘danküçükbirsayıgirerse, yanikullanıcınıngirdiğisayı eksideğerliise,passdeyiminininetkisiyleprogramımızhiçbirşeyyapmadanyolunadevam eder.Bukoşullarındışındakidurumlardaiseprogramımızkullanıcınıngirdiğisayılarıekrana yazdıracaktır

Yukarıdaanlatılandurumlarındışında, pass deyiminikodlarınızhenüztaslakaşamasında olduğuzamandakullanabilirsiniz. Örneğin,diyelimkibirkodyazıyorsunuz. Programın gidişatınagöre,birnoktadayapmanızgerekenbirişlemvar,amahenüzneyapacağınıza kararvermediniz.Böylebirdurumdapassdeyimindenyararlanabilirsiniz.Meselabirtakım ifdeyimleriyazmayıdüşünüyorolun


```python
if .....: böyle yap
elif .....: şöyle yap
else: pass
```

3. breakDeyimi

Budeyimyardımıyla,devamedenbirsürecikesintiye uğratabiliriz.Budeyiminkullanıldığıbasitbirörnekverelim


```python
 while True: 
        parola = input("Lütfen bir parola belirleyiniz:") 
         
        if len(parola) < 5:
         
            print("Parola 5 karakterden az olmamalı!")
            
            else: 
            
                print("Parolanız belirlendi!") 
                break 
```

Burada,eğerkullanıcınıngirdiğiparolanınuzunluğu5karakterdenazsa,Parola5karakterden azolmamalı!uyarısıgösterilecektir.Eğerkullanıcı5karakterdenuzunbirparolabelirlemişse, kendisine‘Parolanızbelirlendi!’ mesajınıgösterip, break deyimiyardımıylaprogramdan çıkıyoruz. Gördüğünüz gibi, break ifadesinin temel görevi bir döngüyü sona erdirmek. Buradan anlayacağımızgibi,breakifadesininherzamanbirdöngüiçindeyeralmasıgerekiyor. Aksi haldePythonbizeşöylebirhataverecektir

4. continueDeyimi


```python
while True: s = input("Bir sayı girin: ") if s == "iptal": break
if len(s) <= 3: continue
print("En fazla üç haneli bir sayı girebilirsiniz.") 
```


```python
if s == "iptal": break 
```

# örnek uygulama


```python
d1 = open("isimler1.txt") # dosyayı açıyoruz 
d1_satırlar = d1.readlines() # satırları okuyoruz
d2 = open("isimler2.txt") d2_satırlar = d2.readlines()
for i in d2_satırlar: 
    if not i in d1_satırlar: print(i)
d1.close()
d2.close() 
```

# hata yakalama

1.ProgramcıHataları(Error) 2.ProgramKusurları(Bug) 3.İstisnalar(Exception) 

Programcıdan kaynaklanan hatalar doğrudan doğruya programı yazan kişinin dikkatsizliğinden ötürü ortaya çıkan bariz hatalardır. Örneğin şu kod bir programcı hatasıiçerir


```python
print "Merhaba Python!" 
```

rBu hatalar, programlama diline ilişkin bir özelliğin yanlış kullanımından veya en basit şekildeprogramcınınyaptığıyazımhatalarındankaynaklanır.Programcınınhatalarıgenellikle SyntaxErrorşeklindeortayaçıkar

Programkusurları,başkabirdeyişlebug‘lariseçokdahakarmaşıktır. Kusurluprogramlar çoğuzamanherhangibirhatavermedençalışır.Ancakprogramınürettiğiçıktılarbeklediğiniz gibideğildir. Örneğinyazdığınızprogramdabirformülhatasıyapmışolabilirsiniz. Bu durumda programınız hiçbir şey yokmuş gibi çalışır, ancak formül hatalı olduğu için hesaplamalarınsonuçlarıyanlıştır

Gelelimüçüncükategoriolanistisnalara(exceptions)... İstisnalar,adındandaazçokanlaşılacağıgibi,birprogramınçalışmasısırasındaortayaçıkan, normaldenfarklı,istisnaidurumlardır.Örneğinşuprogramabakalım:


```python
ilk_sayı = input("ilk sayı: ") 
ikinci_sayı = input("ikinci sayı: ")
ilk_sayı = int(ilk_sayı) ikinci_sayı = int(ikinci_sayı)
print(ilk_sayı, "/", ikinci_sayı, "=", ilk_sayı / ikinci_sayı)
```

yapabilir.Amaburadahesabakatmamızgerekenikişeyvar: 1.Kullanıcısayıyerine,sayıdeğerliolmayanbirveritipigirebilir.Meselailksayıyakarşılık 23,ikincisayıyakarşılık‘fdsfd’gibibirşeyyazabilir
2.Kullanıcıbirsayıyı0‘abölmeyeçalışabilir. Meselailksayıyakarşılık23,ikincisayıya karşılık0yazabilir. 

ştebuikiörnektegördüğümüz ValueError ve ZeroDivisionError bireristisnadır. Yani kullanıcıların,kendilerindensayıbeklenirkensayıdeğerliolmayanverigirmesiveyabirsayıyı 0’abölmeyeçalışmasıistisnaibirerdurumdurveyazdığımızprogramlarınexception(istisna) üretmesineyolaçar

2. try...except... 



```python
Biröncekibölümdehatalardanvehatalarıyakalamaktansözettik. Pekibuhatalarınasıl yakalayacağız
```


```python
ilk_sayı = input("ilk sayı: ") 
ikinci_sayı = input("ikinci sayı: ")
print(sayı1, "/", sayı2, "=", sayı1 / sayı2)
try: sayı1 = int(ilk_sayı) sayı2 = int(ikinci_sayı) 
    print(sayı1, "/", sayı2, "=", sayı1 / sayı2) 
    except ValueError: 
    print("Lütfen sadece sayı girin!") 
```

Biliyoruz ki, bir veriyi sayıya dönüştürmek istediğimizde eğer kullanıcı sayı değerli bir veriyerineharfdeğerlibirverigirerseprogramımızçöker. Dolayısıyla int(ilk_sayı) ve int(ikinci_sayı)kodları,kullanıcınıngireceğiveritürünegörehataüretmepotansiyeline sahiptir.Oyüzden,buradahatavereceğinibildiğimizokodlarıtrybloğuiçinealdık. Yinebildiğimizgibi,veridönüştürmeişlemisırasındakullanıcınınuygunolmayanbirveri girmesihalindeüretilecekhatabirValueError‘dır.Dolayısıylaexceptbloğuiçineyazacağımız hatatürününadıdaValueErrorolacaktır.OyüzdenValueErroradlıhatayıyakalayabilmek içinşusatırlarıyazdık: 
    
        



```python
except ValueError: print("Lütfen sadece sayı girin!") 
```

BuradabukodlarlaPython’aşuemrivermişolduk: EğertrybloğuiçindebelirtilenişlemlersırasındabirValueErrorilekarşılaşırsan bunu görmezden gel ve normal şartlar altında kullanıcıya göstereceğin hata mesajını gösterme. Onun yerine kullanıcıya Lütfen sadece sayı girin! uyarısınıgöster. YukarıdaTürkçeyeçevirdiğimizemriPythoncadanasılifadeettiğimizedikkatedin. Temel olarakşöylebiryapıylakarşıkarşıyayız: 


```python
try: hata verebileceğini bildiğimiz kodlar 
except HataAdı: hata durumunda yapılacak işlem 
```


```python
ilk_sayı = input("ilk sayı: ")
ikinci_sayı = input("ikinci sayı: ") 
try: sayı1 = int(ilk_sayı) sayı2 = int(ikinci_sayı) 
    print(sayı1, "/", sayı2, "=", sayı1 / sayı2) 
    except ZeroDivisionError:
        print("Bir sayıyı 0'a bölemezsiniz!")
```

türünüyakalamayolunagidiyoruz.Böylecekullanıcıyaanlamsızvekarmaşıkhatamesajları göstermekvedahadakötüsü,programımızınçökmesinesebepolmakyerinedahaanlaşılır mesajlarüretiyoruz. Yukarıdakikodlardaözelliklebirnoktadikkatiniziçekmişolmalı:Dikkatedersenizyukarıdaki kodlaraslındabirdeğilikifarklıhataüretmepotansiyelinesahip.Eğerkullanıcısayıdeğerli veriyerineharfdeğerlibirverigirerse ValueError,eğerbirsayıyı0‘abölmeyeçalışırsa da ZeroDivisionError hatası alıyoruz. Peki aynı kodlarda iki farklı hata türünü nasıl yakalayacağız? 


```python
ilk_sayı = input("ilk sayı: ")
ikinci_sayı = input("ikinci sayı: ")
try: 
    sayı1 = int(ilk_sayı) 
    sayı2 = int(ikinci_sayı) 
    print(sayı1, "/", sayı2, "=", sayı1 / sayı2)
    except ZeroDivisionError:
        print("Bir sayıyı 0'a bölemezsiniz!") 
        except ValueError:
            print("Lütfen sadece sayı girin!")
```

3. try...except...as... 


```python
ValueError: invalid literal for int() with base 10: 'f' 
```

Burada‘ValueError’hatatürününadı,‘invalidliteralforint()withbase10: ‘f”isehatanın açıklamasıdır. Eğer istersek, yazdığımız programda bu hata açıklamasına erişebiliriz. Dikkatlicebakın


```python
ilk_sayı = input("ilk sayı: ") 
ikinci_sayı = input("ikinci sayı: ")
try: 
    sayı1 = int(ilk_sayı) 
    sayı2 = int(ikinci_sayı) 
    print(sayı1, "/", sayı2, "=", sayı1 / sayı2)
    except ValueError as hata: 
    print(hata) 
```

4. try...except...else... 


```python
try: 
    bölünen = int(input("bölünecek sayı: "))
    bölen = int(input("bölen sayı: "))
    print(bölünen/bölen)
except ValueError: 
print("hata!") 
```

Buradaeğerkullanıcısayıyerineharfgirerse ValueError hatasıalırız. Buhatayı except ValueError: ifadesiyleyakalıyoruzvehataverildiğindekullanıcıyabirmesajgöstererek programımızınçökmesiniengelliyoruz.Amabiliyoruzki,bukodlarıçalıştırdığımızdaPython’ın verebileceğitekhataValueErrordeğildir.Eğerkullanıcıbirsayıyı0’abölmeyeçalışırsaPython 
roDivisionErroradlıhatayıverecektir.Dolayısıylabuhatayıdayakalamakiçinşöylebir şeyyazabiliriz:


```python
try: bölünen = int(input("bölünecek sayı: "))
    bölen = int(input("bölen sayı: ")) 
    print(bölünen/bölen) 
    except ValueError:
        print("Lütfen sadece sayı girin!") 
        except ZeroDivisionError: 
            print("Bir sayıyı 0'a bölemezsiniz!")
```

BuşekildehemValueErrorhatasınıhemdeZeroDivisionErrorhatasınıyakalamışoluruz. Bukodlarınözelliği,except... bloklarınıntekbirtry... bloğunutemelalmasıdır.Yanibiz buradabütünkodlarımızıtekbirtry...bloğuiçinetıkıştırıyoruz.Bublokiçindegerçekleşen hatalarıdadahasonratektek except... bloklarıyardımıylayakalıyoruz. Amaeğerbiz istersekbukodlardaverilebilecekhatalarıgruplamayıdatercihedebiliriz


```python
try: bölünen = int(input("bölünecek sayı: "))
    bölen = int(input("bölen sayı: ")) 
    except ValueError: 
        print("Lütfen sadece sayı girin!")
        else: try: print(bölünen/bölen)
                except ZeroDivisionError:
                    print("Bir sayıyı 0'a bölemezsiniz!") 
```

Buradayaptığımızşeyşu:İlktry... except... bloğuyardımıylaöncelikleint(input()) fonksiyonuilekullanıcıdangelecekverininsayıolupolmadığınıdenetliyoruz. Ardından bir else... bloğuaçarak, bununiçindeikinci try... except... bloğumuzudevreye sokuyoruz.Buradadabölmeişleminigerçekleştiriyoruz.Kullanıcınınbölmeişlemisırasında 0 sayısınıgirmesiihtimalinekarşıda except ZeroDivisionError ifadesiyardımıylaolası hatayıgöğüslüyoruz. Buşekildebirkodlamanınbizegetireceğiavantaj,hatalarüzerinde bellibirkontrolsağlamamızayardımcıolmasıdır. Yukarıdakikodlarsayesindehatalarabir nevi‘tekertekergelin!’ mesajıvermişoluyoruz. Böylelikleherblokiçindesadecealmayı beklediğimizhatayıkarşılıyoruz.Meselayukarıdailktry...bloğuiçindekidönüştürmeişlemi yalnızcaValueErrorhatasıverebilir. else: bloğundansonrakitry... bloğundayeralan işlemiseancak ZeroDivisionError verecektir. Bizyukarıdakullandığımızyapısayesinde herbirhatayıtektekveyerigeldiğindekarşılıyoruz. Budurumunaksine,bölümünilk başındaverdiğimiztry... exceptbloğundahemValueErrorhemdeZeroDivisionError hatalarınıngerçekleşmeihtimalibulunuyor. Dolayısıylabizoradabütünhatalarıtekbir try...bloğuiçinesıkıştırmışoluyoruz.İşteelse:bloğubusıkışıklığıgidermişoluyor.Ancak sizibirkonudauyarmakisterim:Buyapı,heraklageldiğindekullanılacakbiryapıdeğildir. Büyük programlarda bu tarz bir kullanım kodlarınızın darmadağın olmasına, kodlarınız üzerindekidenetimitamamenkaybetmenizedeyolaçabilir. Sonundadaelinizdebölük pörçükbirkodyığınıkalabilir.Zatenaçıkçasöylemekgerekirsetry... except... else... yapısınınçokgenişbirkullanımalanıyoktur.Buyapıancakçoknadirdurumlardakullanılmayı gerektirebilir.Dolayısıylabuüçlüyapıyıhiçkullanmadanbirömrürahatlıklageçirebilirsiniz

5. try...except...ﬁnally... 


```python
try: ...bir takım işler...
    except birHata: ...hata alınınca yapılacak işlemler... 
        finally: ...hata olsa da olmasa da yapılması gerekenler... 
```

6. raise


```python
bölünen = int(input("bölünecek sayı: "))
if bölünen == 23:
    raise Exception("Bu programda 23 sayısını görmek istemiyorum!")
bölen = int(input("bölen sayı: "))
print(bölünen/bölen)
```

Buradaeğerkullanıcı23sayısınıgirerse,kullanıcıyabirhatamesajıgösterilipprogramdan çıkılacaktır.BizbukodlardaExceptionadlıgenelhatamesajınıkullandık.BuradaException yerineheristediğimiziyazamayız.YazabileceklerimizancakPython’datanımlıhatamesajları olabilir.ÖrneğinNameError,TypeError,ZeroDivisionError,IOError,vb... 


```python
tr_karakter = "şçğüöıİ"
parola = input("Parolanız: ")
for i in parola: if i in tr_karakter: raise TypeError("Parolada Türkçe karakter kullanılamaz!") 
        else: pass
print("Parola kabul edildi!") 
```

ukodlarçalıştırıldığında,eğerkullanıcı,içindeTürkçekaraktergeçenbirparolayazarsa kendisineTypeErrortipindebirhatamesajıgösteriyoruz. EğerkullanıcınınparolasıTürkçe karakteriçermiyorsahiçbirşeyyapmadangeçiyoruzvebirsonrakisatırdakendisine‘Parola kabuledildi!’mesajınıgösteriyoruz

7. BütünHatalarıYakalamak 


```python
try:
birtakım işler
except: 
hata mesajı
```

Ayrıca,eğerkendimizbirprogramgeliştirirkensürekliolarakbutarzbiryazımıbenimsersek, kendikodlarımızdakihatalarıdamaskelemişoluruz. Dolayısıyla,Pythonyukarıdakigeniş kapsamlı except... bloğu nedeniyle programımızdaki bütün hataları gizleyeceği için, programımızdakipotansiyelaksaklıklarıgörmeimkanımızolmaz. Dolayısıylabutürbir yapıdanolabildiğincekaçınmaktafaydavar.Ancakelbetteböylebirkodyazmanızıgerektiren birdurumladakarşılaşabilirsiniz.Örneğin


```python
try: 
    birtakım kodlar
    except ValueError: 
        print("Yanlış değer") 
        except ZeroDivisionError: 
            print("Sıfıra bölme hatası")
            except:
                print("Beklenmeyen bir hata oluştu!")
```

Burada olası bütün hata türlerini yakaladıktan sonra, bunların dışında bizim o anda öngöremediğimiz bir hatanın oluşması ihtimaline karşı except: kodunu kullanarak kullanıcıyagenelbirhatamesajıgöstermeyitercihedebiliriz.Böylecebeklenmeyenbirhata meydanagelmesidurumundadaprogramımızçökmekyerineçalışmayadevamedebilecektir. 

# Karakter Dizilerinin Öğelerine Erişmek


```python
kardiz = "Python"
```


```python
 kardiz[0]

```

Belkifarkındasınız,belkidedeğilsiniz,amaaslındaşunoktadakarakterdizilerininçokönemli birözelliğiilekarşıkarşıyayız.Gördüğünüzgibi,yukarıdabahsettiğimizsırakavramısayesinde Python’dakarakterdizilerininbütünöğelerinetektekveherhangibirsıragözetmeksizin erişmemizmümkün.Meselayukarıdakiilkörnektekardiz[0]gibibiryapıkullanarakkarakter dizisininsıfırıncı(yaniilk)öğesini,nesne[1]gibibiryapıkullanarakdakarakterdizisininbirinci (yaniaslındaikinci)öğesinialabildik. Buyapınınmantığınıkavramakiçinşuörnekleridikkatliceinceleyin: 


```python
 kardiz = "Python"
>>> kardiz[0]
'P'
>>> kardiz[1]
'y'
>>> kardiz[3]
'h'
>>> kardiz[5]

```

karakter_dizisi[öğe_sırası]


```python
 nesne = "123456789" 
    int(nesne[1]) * 2

```

# KarakterDizileriniDilimlemek


```python
 site = "www.istihza.com" 
 
 site[4:11]
site[12:16]

 site[0:3]

```

karakter_dizisi[alınacak_ilk_öğenin_sırası:alınacak_son_öğenin_sırasının_bir_fazlası] 


```python
>>> karakter_dizisi = "istanbul" 
>>> karakter_dizisi[0:3]
'ist
```

Buradaalacağımızilköğeninsıranumarası0. Yani“istanbul”karakterdizisindeki‘i’harﬁ. Alacağımızsonöğeninsıranumarasının1fazlasıise3. Yani2. sıradaki‘t’harﬁ. İşte karakter_dizisi[0:3]dediğimizde,Python0. öğeile3. öğearasındakalanbütünöğeleri bizeverecektir.Bizimörneğimizdebuaralıktakiöğeler‘i’,‘s’ve‘t’harﬂeri.DolayısıylaPython bize‘istanbul’kelimesindeki‘ist’kısmınıdilimleyipveriyor. Bubilgilerikullanarakşöylebiruygulamayazalım: 


```python
site1 = "www.google.com" 
site2 = "www.istihza.com" 
site3 = "www.yahoo.com" 
site4 = "www.gnu.org"
for isim in site1, site2, site3, site4: 
print("site: ", isim[4:-4]) 
```

# KarakterDizileriniTersÇevirmek 

Eğeramacınızbirkarakterdizisinitersçevirmek,yanikarakterdizisiiçindekiherbiröğeyi terstenyazdırmaksabirazönceöğrendiğimizdilimlemeyönteminikullanabilirsiniz.Dikkatlice bakın: 


```python
 kardiz[::-1]

```

Gördüğünüz gibi, “Sana Gül Bahçesi Vadetmedim” adlı karakter dizisi içindeki bütün karakterlersondanbaşadoğruekranadizildi. AslındabukomutlaPython’aşöylebiremirvermişoluyoruz: kardiz değişkeniiçindekibütünkarakterleri,ensonkarakterdenilkkaraktere kadarsondanbaşadoğrutektekekranayazdır! Bildiğinizgibi,eğeralmakistediğimizkarakter,diziiçindekiilkkaraktersebukarakterindizi içindekisırasınıbelirtmemizegerekyok. Aynışekilde,eğeralmakistediğimizkarakter,dizi içindekisonkarakterse,bukarakterindediziiçindekisırasınıbelirtmemizegerekyok. İşte yukarıdakiörnektebukuraldanyararlandık. Eğer bir karakter dizisinin tamamının değil de, sadece belli bir kısmının ters çevrilmiş halinieldeetmekistiyorsanızelbetteyapmanızgerekenşey,almakistediğinizilkveson karakterlerinsırasınıparanteziçindebelirtmekolacaktır.Meselayukarıdakikarakterdizisinde sadece‘Gül’kelimesinitersçevirmekistersekşöylebirşeyyazabiliriz: 


```python
 kardiz[7:4:-1]

```

Gül ters yazdık

kardiz[ilk_karakter:son_karakter:atlama_sayısı] 

# KarakterDizileriniAlfabeSırasınaDizmek

Python’dakarakterdizilerininöğelerinetektekulaşma,öğeleridilimlemevetersçevirmenin yanısıra,buöğelerialfabesırasınadizmekdemümkündür. Bununiçin sorted() adlıbir fonksiyondanyararlanacağı


```python
sorted("kitap")

```

# KarakterDizileriÜzerindeDeğişiklikYapmak


```python
 meyve = "elma" 
```


```python
"E" + meyve[1:]
```

Belkifarkındayız,belkidedeğiliz,amaaslındayukarıdakiörneklerkarakterdizilerihakkında bizeçokönemlibirbilgiveriyor. Dikkatettiysenizyukarıdakiörneklerdekarakterdizileri üzerindebirdeğişiklikyapmışızgibigörünüyor. Esasındaöylededenebilir. Ancakburada önemlibirayrıntıvar. Yukarıdakiörneklerdegördüğümüzdeğişikliklerkalıcıdeğildir. Yani aslındabudeğişikliklerinorijinalkarakterdizisiüzerindehiçbiretkisiyoktu

# dir() 

 BumetotbizePython’dakibir nesneninözelliklerihakkındabilgiedinmeimkanıverecek. Meselakarakterdizilerininbize hangimetotlarısunduğunugörmekiçinbufonksiyonuşöylekullanabiliriz


```python
 dir(str)

```

İngilizcede‘karakterdizisi’ninkarşılığınınstring,bukelimeninkısaltmasınında‘str’olduğunu hatırlıyor olmalısınız. İşte dir() fonksiyonuna parametre olarak bu ‘str’ kelimesini verdiğimizde,Pythonbizekarakterdizilerininbütünmetotlarınılisteliyor. Karakterdizileridışında, şimdiyekadaröğrendiğimizbaşkabirveritipidesayılar. Biz Python’dasayılarıntamsayılar(integer),kayannoktalısayılar(ﬂoat)vekarmaşıksayılar (complex)olaraküçeayrıldığınıdabiliyoruz.Örnekolmasıaçısındandir()fonksiyonunubir desırasıyla,tamsayılar,kayannoktalısayılarvekarmaşıksayılarüzerindedeuygulayalım


```python
 dir(int)
>>> dir(float)
>>> dir(complex) 
```

# enumerate() 

Eğer yazdığınız bir programda numaralandırmaya ilişkin işlemler yapmanız gerekiyorsa Python’ınsizesunduğuçoközelbirfonksiyondanyararlanabilirsiniz. Bufonksiyonunadı enumerate().


```python
 enumerate("istihza")

```

Tıpkıreversed()fonksiyonununbir‘reversed’nesnesivermesigibi,bufonksiyonundabize yalnızcabir‘enumerate’nesnesiverdiğinigörüyorsunuz

Enumerate kelimesi İngilizcede ‘numaralamak, numaralandırmak’ gibi anlamlara gelir. Dolayısıylaenumerate()fonksiyonu,kendisineparametreolarakverilendeğerhakkındabize ikifarklıbilgiverir:Biröğevebuöğeyeaitbirsıranumarası.Yukarıdakiçıktıdagördüğünüz şeydeişteherbiröğeninkendisiveoöğeyeaitbirsıranumarasıdır.


```python
sayaç = 0

```


```python
for i in dir(""):
    if "_" not in i[0]:
        sayaç += 1 
        print(sayaç, i) 
```


```python
for sıra, metot in enumerate(dir("")): 
    print(sıra, metot) 
```


```python
for sıra, metot in enumerate(dir("")): ... 
    print(metot, sıra) ... 
    
```

# help()

Python’lailgiliherhangibirkonudayardımaihtiyacınızolduğunda,internettenaraştırma yaparakpekçokayrıntılıbelgeyeulaşabilirsiniz. Amaeğerherhangibirnesnehakkında hızlıbirşekildeveİngilizceolarakyardımalmakistersenizhelp()adlıözelbirfonksiyondan yararlanabilirsiniz. Bufonksiyonuikifarklışekildekullanıyoruz. Birinciyöntemde,etkileşimlikabuğa help() yazıpEnterdüğmesinebasıyoruz: 


```python
help> dir
```

# Karakter Dizilerinin Metotları


```python
bumetodukullanarakbirkarakterdizisi içindekikarakterleribaşkakarakterlerledeğiştirebileceğiz
```


```python
kardiz.replace("e", "E")

```

Gördüğünüzgibi,replace()sondereceyararlıvekullanımıoldukçakolaybirmetot.Buarada builkmetodumuzsayesindePython’dakimetotlarınnasılkullanılacağıkonusundadabilgi edinmişolduk.Yukarıdakiörneklerinbizegösterdiğigibişöylebirformüllekarşıkarşıyayız

karakter_dizisi.metot(parametre) 

Metotlarkarakterdizilerindennoktaileayrılır.Python’dabuyönteme‘noktalıgösterim’(dot notation)adıverilir. Buaradametotlarıngörünüşvekullanımolarakfonksiyonlaranekadarbenzediğinedikkat edin.Tıpkıfonksiyonlardaolduğugibi,metotlardabirtakımparametreleralabiliyor. Yukarıdakiörnekte,replace()metodununikifarklıparametrealdığınıgörüyoruz.Bumetoda verdiğimizilkparametredeğiştirmekistediğimizkarakterdizisinigösteriyor.İkinciparametre isebirinciparametredebelirlediğimizkarakterdizisininyerinenekoyacağımızıbelirtiyor.Yani replace()metoduşöylebirformülesahiptir: 


```python
karakter_dizisi.replace(eski_karakter_dizisi, yeni_karakter_dizisi) 
```


```python
 kardiz = "memleket" 
    >>> kardiz.replace("ket", "KET")
 
```

Buradareplace()metodunuüçüncübirparametreilebirliktekullandık.Üçüncüparametre olarak1sayısınıverdiğimiziçinreplace()metodusadecetekbir“e”harﬁnisildi. Buüçüncüparametreyi,silmekistediğinizharfsayısıkadarartırabilirsiniz.Mesela: 


```python
>>> kardiz.replace("e", "", 2)
'mmlket'
>>> kardiz.replace("e", "", 3)
'mmlkt'
```

Karakterdizilerikonusununilkbölümünde‘değiştirilebilirlik’(mutability)üzerinesöylediğimiz şeylerinburadadageçerliolduğunuunutmayın.Oradadasöylediğimizgibi,karakterdizileri değiştirilemeyenveritipleridir.Dolayısıylaeğerbirkarakterdizisiüzerindedeğişiklikyapmak istiyorsanız,okarakterdizisinibaştantanımlamalısınız.Örneğin


```python
 meyve = "elma" >>> 
    meyve = meyve.replace("e", "E")
    >>> meyve

```

# split(),rsplit(),splitlines() 

Şimdisizeşöylebirsorusorduğumudüşünün:Acabaaşağıdakikarakterdizisindeyeralan bütünkelimelerinilkharﬁninasılalırız? 


```python
kardiz = "İstanbul Büyükşehir Belediyesi"
```


```python
print(kardiz[0], kardiz[9], kardiz[20], sep="")

```


```python
kardiz = "İstanbul Büyükşehir Belediyesi" 
>>> kardiz.split()

```

Buradakullanıcıhangikurumadınıgirersegirsin, bukurumadınınherkelimesininilk harﬁekranadökülecektir. Örneğinkullanıcıburada“TürkiyeBüyükMilletMeclisi”ifadesini girmişsesplit()metoduönceliklebuifadeyialıpşuşekledönüştürür

['Türkiye', 'Büyük', 'Millet', 'Meclisi'] 

rsplit() metodununpekyaygınkullanılanbirmetotolmadığınıbelirterek splitlines() metodunageçelim. Bildiğiniz gibi, split() metodunu bir karakter dizisini kelime kelime ayırabilmek için kullanabiliyoruz. splitlines() metodunuisebirkarakterdizisinisatırsatırayırmakiçin
 kullanabiliriz. Meselaelinizdeuzunbirmetinolduğunuveamacınızınbumetiniçindeki herbirsatırıayrıayrıalmakolduğunudüşünün.İştesplitlines()metoduylabuamacınızı gerçekleştirebilirsiniz.Hemenbirörnekverelim


```python
metin = """Python programlama dili Guido Van Rossum adlı Hollandalı bir programcı tarafından 90'lı yılların başında geliştirilmeye başlanmıştır. Çoğu insan, isminin Python olmasına bakarak, bu programlama dilinin, adını piton yılanından aldığını düşünür. Ancak zannedildiğinin aksine bu programlama dilinin adı piton yılanından gelmez. Guido Van Rossum bu programlama dilini, The Monty Python adlı bir İngiliz komedi grubunun, Monty Python's Flying Circus adlı gösterisinden esinlenerek adlandırmıştır. Ancak her ne kadar gerçek böyle olsa da, Python programlama dilinin pek çok yerde bir yılan figürü ile temsil edilmesi neredeyse bir gelenek halini almıştır diyebiliriz."""
print(metin.splitlines()) 
```


```python
print(metin.splitlines(True)) 
```

# lower() 


```python
kişi = input("Aradığınız kişinin adı ve soyadı: ") 
kişi = kişi.lower()
if kişi == "ahmet öz": print("email: aoz@hmail.com") 
    print("tel : 02121231212")
    print("şehir: istanbul")
elif kişi == "mehmet söz": 
    print("email: msoz@zmail.com")
    print("tel : 03121231212") 
    print("şehir: ankara")
elif kişi == "mahmut göz":
    print("email: mgoz@jmail.com")
    print("tel : 02161231212") 
    print("şehir: istanbul")
else:
    print("Aradığınız kişi veritabanında yok!") 
    
```


```python
>>> kardiz = "ELMA" >>> kardiz.lower()
'elma'
>>> kardiz = "arMuT" >>> kardiz.lower()
'armut'
>>> kardiz = "PYTHON PROGRAMLAMA" >>> kardiz.lower()

```

İşteverdiğimizörnekprogramdada lower() metodununbuözelliğindenyararlandık. Bu metotsayesinde,kullanıcınetürbirkelimegirersegirsin,bukelimelerherhalükardaküçük harfeçevrileceğiiçin,ifbloklarıkullanıcıdangelenveriyiyakalayabilecektir

# upper()

Hatırlarsanız lower() metoduyardımıylakarakterdizileriiçindekiharﬂeriküçültüyorduk. upper()metoduisebuharﬂeribüyütmemizisağlar


```python
 kardiz = "istanbul" >>> kardiz.upper()
'ISTANBUL' 
```

lower()metoduTürkçe’deki‘I’harﬁni‘i’şeklindeküçültüyordu.upper()metoduise‘i’harﬁni yanlışolarak‘I’şeklindebüyütüyor.Elbettebusorundaçözülemeyecekgibideğil.Buradada lower()metoduiçinuyguladığımızyönteminbirbenzeriniuygulayacağız


```python
iller = "istanbul, izmir, siirt, mersin"
iller = iller.replace("i", "İ").upper() 
print(iller) 
```

# islower(),isupper()

karıda öğrendiğimiz lower() ve upper() adlı metotlar karakter dizileri üzerinde bazı değişiklikleryapmamızayardımcıoluyor. Karakterdizileriüzerindebirtakımdeğişiklikler yapmamızısağlayanbutürmetotlara‘değiştiricimetotlar’adıverilir. Butürmetotların dışında bir de ‘sorgulayıcı metotlar’dan söz edebiliriz. Sorgulayıcı metotlar, değiştirici metotların aksine, bir karakter dizisi üzerinde değişiklik yapmamızı sağlamaz. Bu tür metotlarıngörevikarakterdizilerinindurumunusorgulamaktır.Sorgulayıcımetotlaraörnek olarakislower()veisupper()metotlarınıverebiliriz

 islower()metoduisebirkarakterdizisinintamamenküçükharﬂerdenoluşup oluşmadığınısorguluyor.


```python
 kardiz = "Ankara" >>> kardiz.islower()

```


```python
veri = input("mesajınız: ") böl = veri.split()
for i in böl: 
    if i.isupper():
        print("Tamamı büyük harflerden oluşan kelimeler kullanmayın!")
```

# endswith() 

endswith() metodukarakterdizileriüzerindeherhangibirdeğişiklikyapmamızı sağlamaz.Bumetodungörevikarakterdizisinindurumunusorgulamaktır


```python
 kardiz.endswith("z")
```

# startswith() 

Bumetot,birazöncegördüğümüz endswith() metodununyaptığıişintamtersiniyapar. Hatırlarsanız endswith() metodubirkarakterdizisininhangikarakterveyakarakterlerle bittiğinidenetliyordu. startswith()metoduisebirkarakterdizisininhangikarakterveya karakterlerlebaşladığınıdenetler


```python
 kardiz = "python" >>> kardiz.startswith("p")
True
>>> kardiz.startswith("a")
```

# capitalize()

imdigöreceğimiz capitalize() metoduda upper() ve lower() metotlarınabenzemekle birlikte onlardan biraz daha farklı davranır: capitalize() metodunun görevi karakter dizilerininyalnızcailkharﬁnibüyütmektir.


```python
 a = "python"
a.capitalize()

```

# title() 

Bu metot biraz önce öğrendiğimiz capitalize() metoduna benzer. Bildiğiniz gibi capitalize()metodubirkarakterdizisininyalnızcailkharﬁnibüyütüyordu.title()metodu dakarakterdizilerininilkharﬁnibüyütür. Ama capitalize() metodundanfarklıolarak bumetot,birdenfazlakelimedenoluşankarakterdizilerininherkelimesininilkharﬂerini büyütür. 


```python
 a.title()
```

# swapcase() 

swapcase()metodudabüyük-küçükharﬂeilgilibirmetottur. Bumetotbirkarakterdizisi içindekibüyükharﬂeriküçükharfe;küçükharﬂeridebüyükharfedönüştürür


```python
>>> kardiz = "python" 
>>> kardiz.swapcase()

```

# casefold() 

Bumetotişlevolaraklower()metodunaçokbenzer. HattaTürkçeaçısından,bumetodun lower()metodundanhiçbirfarkıyoktur. Ancakbazıbaşkadillerde,bumetotbazıharﬂer içinlower()metodununverdiğindenfarklıbirçıktıverir. ÖrneğinAlmancadaki‘ß’harﬁbu durumabirörnekolabilir: 


```python
 "ß".lower() 'ß'
>>> "ß".casefold()
 
```

Gördüğünüzgibi,lower()vecasefold()metotlarıbuharfefarklıdavranıyor. Türkçedekiİ-isorunubumetotiçindeaynengeçerlidir

# join()

Hatırlarsanızşimdiyekadaröğrendiğimizmetotlararasındasplit()adlıbirmetotvardı.Bu metodunneişeyaradığınıvenasılkullanıldığınıbiliyorsunuz: 


```python
>>> kardiz = "Beşiktaş Jimnastik Kulübü" 
>>> bölünmüş = kardiz.split() 
>>> print(bölünmüş)
# ['Beşiktaş', 'Jimnastik', 'Kulübü']
```

Gördüğünüzgibi split() metodubirkarakterdizisinibelliyerlerdenbölerekparçalara ayırıyor.Bunoktadainsanınaklınaşöylebirsorugeliyor:Diyelimkielimizdeböylebölünmüş birkarakterdizisigrubuvar.Bizbugrupiçindekikarakterdizilerinitekrarbirleştirmekistersek neyapacağız? Şimdişukodlaraçokdikkatlicebakın: 


```python
" ".join(bölünmüş)
```

# count() 

ıpkıdahaönceöğrendiğimizsorgulayıcımetotlargibi,count()metodudabirkarakterdizisi üzerindeherhangibirdeğişiklikyapmamızısağlamaz.Bumetodungörevibirkarakterdizisi içindebellibirkarakterinkaçkezgeçtiğinisorgulamaktır. Bununlailgilihemenbirörnek verelim: 


```python
>>> şehir = "Kahramanmaraş" >>> şehir.count("a")
```

# index(),rindex()

Örneğin“python”adlıkarakterdizisinde ‘p’harﬁninsırası0‘dır.Aynışekilde‘n’harﬁninsırasıise5‘tir.Karakterlerin,birkarakterdizisi içindehangisıradabulunduğunuöğrenmekiçinindex()adlıbirmetottanyararlanabiliriz. Örneğin


```python
>>> kardiz = "python" >>> kardiz.index("p")
0
>>> kardiz.index("n")

```

Eğersırasınısorguladığımızkarakter,okarakterdizisiiçindebulunmuyorsa,budurumda Pythonbizebirhatamesajıgösterir: 

Hatırlarsanız, bundanönce count() adlıbirmetotöğrenmiştik. Ometotdatoplam3 parametrealıyordu. count()metodundakullandığımız2. ve3. parametreleringörevlerini hatırlıyorolmalısınız. İşte index() metodunun2. ve3. parametrelerideaynen count() metodundaki gibi çalışır. Yani Python’ın sorgulama işlemini hangi sıra aralıklarından gerçekleştireceğinigösterir.Meselayukarıdakiörnektebiz“adana”karakterdizisinin1.ve3. sıralarıarasındaki‘a’harﬂerinisorguladık.YaniyukarıdakiörnektePython‘a’harﬁniaramaya 1. konumdanbaşladıvearamayı3. konumdakesti. Böylece“adana”karakterdizisinin2. sırasındaki‘a’harﬁninkonumunubizebildirdi. Gördüğünüz gibi, index() metodu bize aradığımız karakterin yalnızca ilk konumunu bildiriyor. Pekibizmesela“adana” karakterdizisiiçindekibütün‘a’harﬂerininsırasını öğrenmekistersekneyapacağız? Buisteğimiziyerinegetirmekiçinkarakterdizisininherbirsırasınıtektekkontroletmemiz yeterliolacaktır.Yanişöylebirşeyyazmamızgerekiyor: 


```python
kardiz = "adana"
print(kardiz.index("a", 0))
print(kardiz.index("a", 1)) 
print(kardiz.index("a", 2))
print(kardiz.index("a", 3)) 
print(kardiz.index("a", 4)) 
```

# ﬁnd,rﬁnd() 

find() ve rfind() metotlarıtamamen index() ve rindex() metotlarınabenzer. find() ve rfind() metotlarınıngörevidebirkarakterdizisiiçindekibirkarakterinkonumunu sorgulamaktır: 


```python
>>> kardiz = "adana" >>> kardiz.find("a")
0
>>> kardiz.rfind("a")
```

# center() 

Centerkelimesiİngilizce’de‘orta,merkez,ortalamak’gibianlamlaragelir.Buanlamauygun olarak,center()metodunukarakterdizileriniortalamakiçinkullanabilirsiniz


```python
for metot in dir(""): print(metot.center(15)) 
```


```python
>>> kardiz = "python" 
kardiz.center(10)
```

# rjust(),ljust()

Bumetotlardatıpkıbirönceki center() metodugibikarakterdizilerinihizalamavazifesi görür.rjust()metodubirkarakterdizisinisağayaslarken,ljust()metodukarakterdizisini solayaslar.Meselaşuikikodparçasınınçıktılarınıinceleyin: 


```python
>>> for i in dir(""):
    ... print(i.ljust(20))
>>> for i in dir(""):
    ... print(i.rjust(20)) 
```

# zﬁll() 

Bumetotkimiyerlerdeişimiziepeykolaylaştırabilir. zfill() metoduyardımıylakarakter dizilerininsoltarafınaistediğimizsayıdasıfırekleyebiliriz: 


```python
>>> a = "12" 
>>> a.zfill(3)
```


```python

```
