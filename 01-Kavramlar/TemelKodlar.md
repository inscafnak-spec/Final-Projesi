#html HTML

kodlar ve görevleri

HTML Sayfasının Temel Yapısı

|`<!DOCTYPE html>`|Belgenin HTML5 standardında olduğunu belirtir.|
|`<html>`|Tüm HTML kodlarını kapsar.|
|`<head>`|Sayfanın ayarlarının bulunduğu bölümdür.|
|`<title>`|Tarayıcı sekmesinde görünen sayfa adını belirler.|
|`<body>`|Ziyaretçinin gördüğü tüm içerikleri barındırır.|



Başlık ve Yazı Kodları

| Kodlar     | Görevleri                                |
| ---------- | ---------------------------------------- |
| `<h1>`     | En büyük ve en önemli başlığı oluşturur. |
| `<h2>`     | İkinci seviye başlık oluşturur.          |
| `<h3>`     | Üçüncü seviye başlık oluşturur.          |
| `<h4>`     | Dördüncü seviye başlık oluşturur.        |
| `<h5>`     | Beşinci seviye başlık oluşturur.         |
| `<h6>`     | En küçük başlığı oluşturur.              |
| `<p>`      | Normal paragraf oluşturur.               |
| `<strong>` | Önemli metinleri kalın gösterir.         |
| `<b>`      | Metni kalınlaştırır.                     |
| `<em>`     | Metne vurgu katar ve italik gösterir.    |
| `<i>`      | Metni italik gösterir.                   |
| `<br>`     | Alt satıra geçiş yapar.                  |
| `<hr>`     | Yatay ayırıcı çizgi ekler.               |


Bağlantı, Görsel ve Liste Kodları

| Kod     | Görevi                                              |
| ------- | --------------------------------------------------- |
| `<a>`   | Başka bir sayfaya veya web sitesine bağlantı verir. |
| `<img>` | Sayfaya resim ekler.                                |
| `<ul>`  | Madde işaretli liste oluşturur.                     |
| `<ol>`  | Numaralı liste oluşturur.                           |
| `<li>`  | Listeye yeni bir madde ekler.                       |
FORM HTML KODLARI

| Kod        | Görevi                                                   |
| ---------- | -------------------------------------------------------- |
| `<form>`   | Kullanıcıdan bilgi almak için form oluşturur.            |
| `<input>`  | Yazı, e-posta, şifre gibi bilgilerin girilmesini sağlar. |
| `<label>`  | Form alanının ne için olduğunu açıklar.                  |
| `<button>` | Tıklanabilir buton oluşturur.                            |

TABLO HTML KODLARI

|Kod|Görevi|
|---|---|
|`<table>`|Tablo oluşturur.|
|`<tr>`|Tabloya yeni satır ekler.|
|`<th>`|Sütun başlığı oluşturur.|
|`<td>`|Tabloya veri ekler.|


SAYFA DÜZENİ

|Kod|Görevi|
|---|---|
|`<div>`|Birden fazla HTML öğesini bir arada gruplandırır.|
|`<span>`|Metin içerisinde belirli bir bölümü gruplandırır.|


#css CSS



## **1. CSS Yazı ve Metin Düzenleme Kodları**

Web sitesindeki yazıların rengini, boyutunu, kalınlığını ve hizalamasını ayarlar.

|CSS Kodu|Görevi|
|---|---|
|`color`|Yazı rengini belirler.|
|`font-size`|Yazı boyutunu ayarlar.|
|`font-family`|Yazı tipini belirler.|
|`font-weight`|Yazının kalınlığını ayarlar.|
|`font-style`|Yazıyı normal veya italik yapar.|
|`text-align`|Yazıyı sağa, sola veya ortaya hizalar.|
|`text-decoration`|Yazının altını veya üstünü çizer.|
|`text-transform`|Harfleri büyük veya küçük yapar.|
|`line-height`|Satırlar arasındaki mesafeyi ayarlar.|
|`letter-spacing`|Harfler arasındaki boşluğu ayarlar.|

**Örnek:**

```
h1 {
    color: red;
    font-size: 32px;
    font-family: Arial;
    font-weight: bold;
    text-align: center;
}
```

## **2. CSS Arka Plan ve Renk Kodları**

Web sitesinin arka plan rengini veya arka plan görselini düzenler.

|CSS Kodu|Görevi|
|---|---|
|`background-color`|Arka plan rengini belirler.|
|`background-image`|Arka plana görsel ekler.|
|`background-size`|Arka plan görselinin boyutunu ayarlar.|
|`background-position`|Arka plan görselinin konumunu belirler.|
|`background-repeat`|Arka plan görselinin tekrarlanmasını ayarlar.|
|`opacity`|Bir öğenin saydamlığını ayarlar.|

**Örnek:**

```
body {
    background-color: #f2f2f2;
}

div {
    background-image: url("resim.jpg");
    background-size: cover;
    background-position: center;
}
```

## **3. CSS Boyutlandırma Kodları**

HTML öğelerinin genişliğini ve yüksekliğini ayarlar.

|CSS Kodu|Görevi|
|---|---|
|`width`|Genişliği belirler.|
|`height`|Yüksekliği belirler.|
|`min-width`|En düşük genişliği belirler.|
|`max-width`|En yüksek genişliği belirler.|
|`min-height`|En düşük yüksekliği belirler.|
|`max-height`|En yüksek yüksekliği belirler.|

**Örnek:**

```
.kutu {
    width: 300px;
    height: 200px;
    max-width: 100%;
}
```

## **4. CSS Kenarlık ve Köşe Kodları**

Kutuların, resimlerin ve butonların kenarlarını düzenler.

|CSS Kodu|Görevi|
|---|---|
|`border`|Kenarlık ekler.|
|`border-color`|Kenarlık rengini belirler.|
|`border-width`|Kenarlık kalınlığını ayarlar.|
|`border-style`|Kenarlık şeklini belirler.|
|`border-radius`|Köşeleri yuvarlatır.|
|`box-shadow`|Öğeye gölge efekti verir.|
|`outline`|Kenarlık dışına çizgi ekler.|

**Örnek:**

```
.kutu {
    border: 2px solid black;
    border-radius: 15px;
    box-shadow: 0 4px 10px gray;
}
```

## **5. CSS Boşluk ve Mesafe Kodları**

Öğelerin arasındaki ve çevresindeki boşlukları düzenler.

|CSS Kodu|Görevi|
|---|---|
|`margin`|Öğenin dış boşluğunu ayarlar.|
|`padding`|Öğenin iç boşluğunu ayarlar.|
|`margin-top`|Üst dış boşluğu ayarlar.|
|`margin-bottom`|Alt dış boşluğu ayarlar.|
|`margin-left`|Sol dış boşluğu ayarlar.|
|`margin-right`|Sağ dış boşluğu ayarlar.|
|`padding-top`|Üst iç boşluğu ayarlar.|
|`padding-bottom`|Alt iç boşluğu ayarlar.|

Margin ve Padding arasındaki fark:

- **Margin:** Öğenin dışındaki boşluktur.
    
- **Padding:** Öğenin içindeki boşluktur.
    

**Örnek:**

```
.kutu {
    margin: 20px;
    padding: 15px;
}
```

## **6. CSS Konumlandırma Kodları**

Web sayfasındaki öğelerin nerede duracağını belirler.

|CSS Kodu|Görevi|
|---|---|
|`position`|Öğenin konumlandırma şeklini belirler.|
|`top`|Üst konumunu ayarlar.|
|`bottom`|Alt konumunu ayarlar.|
|`left`|Sol konumunu ayarlar.|
|`right`|Sağ konumunu ayarlar.|
|`z-index`|Öğelerin üst üste gelme sırasını belirler.|
|`display`|Öğenin görüntülenme şeklini belirler.|
|`overflow`|Taşan içeriklerin nasıl gösterileceğini belirler.|

**Position değerleri:**

- `static`: Varsayılan konumlandırma.
    
- `relative`: Normal konumuna göre hareket ettirilebilir.
    
- `absolute`: Konumlandırılmış en yakın üst öğeye göre yerleşir.
    
- `fixed`: Ekrana sabitlenir.
    
- `sticky`: Kaydırma sırasında belirli noktada sabitlenir.
    

**Örnek:**

```
.menu {
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    z-index: 100;
}
```

## **7. CSS Flexbox Kodları**

Öğeleri yatay veya dikey şekilde hizalamak için kullanılır. Modern web tasarımının en önemli özelliklerinden biridir.

|CSS Kodu|Görevi|
|---|---|
|`display: flex`|Flex düzenini etkinleştirir.|
|`justify-content`|Öğeleri ana eksende hizalar.|
|`align-items`|Öğeleri çapraz eksende hizalar.|
|`flex-direction`|Öğelerin yatay veya dikey sırasını belirler.|
|`flex-wrap`|Öğelerin alt satıra geçmesini sağlar.|
|`gap`|Öğeler arasındaki boşluğu ayarlar.|
|`flex-grow`|Öğenin kalan boşluğu büyüyerek kullanmasını sağlar.|
|`flex-shrink`|Öğenin gerektiğinde küçülmesini sağlar.|

**Örnek:**

```
.container {
    display: flex;
    justify-content: center;
    align-items: center;
    gap: 20px;
}
```

## **8. CSS Grid Kodları**

Web sayfasını satır ve sütunlardan oluşan bir düzende tasarlamaya yarar.

|CSS Kodu|Görevi|
|---|---|
|`display: grid`|Grid düzenini etkinleştirir.|
|`grid-template-columns`|Sütun sayısını ve genişliklerini belirler.|
|`grid-template-rows`|Satır yüksekliklerini belirler.|
|`grid-column`|Öğenin kaplayacağı sütunları belirler.|
|`grid-row`|Öğenin kaplayacağı satırları belirler.|
|`gap`|Satır ve sütunlar arasındaki boşluğu ayarlar.|

**Örnek:**

```
.container {
    display: grid;
    grid-template-columns: 1fr 1fr 1fr;
    gap: 20px;
}
```

## **9. CSS Animasyon ve Efekt Kodları**

Web sitesine hareket ve görsel efekt kazandırır.

|CSS Kodu|Görevi|
|---|---|
|`transition`|Değişikliklerin yumuşak gerçekleşmesini sağlar.|
|`transform`|Öğeyi döndürür, büyütür veya taşır.|
|`animation`|Animasyon oluşturur.|
|`@keyframes`|Animasyonun hareket aşamalarını belirler.|
|`filter`|Görsellere efekt uygular.|
|`cursor`|Fare imlecinin görünümünü değiştirir.|

**Örnek:**

```
button {
    background-color: blue;
    transition: 0.3s;
}

button:hover {
    background-color: red;
    transform: scale(1.1);
    cursor: pointer;
}
```

## **10. CSS Responsive (Mobil Uyumluluk) Kodları**

Web sitesinin bilgisayar, tablet ve telefon ekranlarına uyum sağlamasını sağlar.

|CSS Kodu|Görevi|
|---|---|
|`@media`|Ekran boyutuna göre farklı tasarımlar oluşturur.|
|`%`|Bulunduğu alana göre oransal boyut belirler.|
|`vw`|Ekran genişliğine göre boyut belirler.|
|`vh`|Ekran yüksekliğine göre boyut belirler.|
|`rem`|Ana yazı boyutuna göre ölçü belirler.|
|`em`|Bulunduğu öğenin yazı boyutuna göre ölçü belirler.|

**Örnek:**

```
.kutu {
    width: 50%;
}

/* Telefon ekranları */
@media (max-width: 768px) {
    .kutu {
        width: 100%;
    }
}
```

## **11. CSS Öğrenirken Bilmen Gereken Temel Seçiciler**

CSS'de hangi HTML öğesini düzenleyeceğini seçmen gerekir.

|Seçici|Anlamı|
|---|---|
|`p`|Tüm paragraf etiketlerini seçer.|
|`h1`|Tüm h1 başlıklarını seçer.|
|`.menu`|menu sınıfına sahip öğeleri seçer.|
|`#header`|header ID'sine sahip öğeyi seçer.|
|`*`|Sayfadaki tüm öğeleri seçer.|
|`:hover`|Fare üzerine geldiğinde uygulanır.|
|`:focus`|Öğe odaklandığında uygulanır.|

**Örnek:**

```
/* Tüm paragraflar */
p {
    color: black;
}

/* Sınıf seçimi */
.menu {
    background-color: blue;
}

/* ID seçimi */
#header {
    height: 100px;
}

/* Fare üzerine geldiğinde */
button:hover {
    background-color: red;
}
 
 
 
 
 
 
 
 
==🔴** JavaSript **==


## **1. JavaScript Değişken Tanımlama Kodları**

Değişkenler, bilgileri hafızada saklamak için kullanılır.

|Kod|Görevi|
|---|---|
|`let`|Değeri sonradan değiştirilebilen değişken oluşturur.|
|`const`|Yeniden değer ataması yapılamayan değişken oluşturur.|
|`var`|Eski yöntemle değişken oluşturur.|

**Örnek:**

```
let isim = "Furkan";
let yas = 25;

const siteAdi = "Benim Web Sitem";

console.log(isim);
console.log(yas);
console.log(siteAdi);
```

## **2. JavaScript Veri Türleri**

Değişkenlerin içerisinde hangi türde bilgilerin tutulduğunu belirler.

|Veri Türü|Görevi|
|---|---|
|`String`|Metin bilgisi tutar.|
|`Number`|Sayısal bilgi tutar.|
|`Boolean`|Doğru veya yanlış değer tutar.|
|`Array`|Birden fazla veriyi liste halinde tutar.|
|`Object`|Birden fazla özelliği tek yapıda tutar.|
|`null`|Bilinçli olarak boş değer belirtir.|
|`undefined`|Henüz değer atanmamış değişkeni belirtir.|

**Örnek:**

```
let isim = "Furkan";
let fiyat = 500;
let aktifMi = true;

let urunler = ["Klavye", "Mouse", "Monitör"];

let bilgisayar = {
    marka: "Asus",
    ram: "16 GB"
};
```

## **3. JavaScript Ekrana Yazdırma Kodları**

Bilgileri tarayıcıya veya geliştirici konsoluna yazdırmak için kullanılır.

|Kod|Görevi|
|---|---|
|`console.log()`|Konsola bilgi yazdırır.|
|`alert()`|Ekranda uyarı penceresi açar.|
|`document.write()`|Sayfanın içerisine yazı yazar.|
|`prompt()`|Kullanıcıdan bilgi ister.|
|`confirm()`|Kullanıcıya onay penceresi gösterir.|

**Örnek:**

```
console.log("Merhaba Dünya!");

alert("Web sitemize hoş geldiniz!");

let isim = prompt("Adınız nedir?");

alert("Merhaba " + isim);
```

## **4. JavaScript Matematiksel İşlemler**

Sayısal hesaplamalar yapmak için kullanılır.

|İşaret|Görevi|
|---|---|
|`+`|Toplama|
|`-`|Çıkarma|
|`*`|Çarpma|
|`/`|Bölme|
|`%`|Bölümden kalanı bulma|
|`**`|Üs alma|
|`++`|Değeri 1 artırma|
|`--`|Değeri 1 azaltma|

**Örnek:**

```
let sayi1 = 20;
let sayi2 = 10;

console.log(sayi1 + sayi2); // 30
console.log(sayi1 - sayi2); // 10
console.log(sayi1 * sayi2); // 200
console.log(sayi1 / sayi2); // 2
```

## **5. JavaScript Karşılaştırma ve Mantıksal Operatörler**

İki değeri karşılaştırmak ve koşulları kontrol etmek için kullanılır.

| Kod | Görevi |  
|---|---|  
| `==` | Değerleri karşılaştırır. |  
| `===` | Değerleri ve veri türlerini karşılaştırır. |  
| `!=` | Eşit olmadığını kontrol eder. |  
| `!==` | Değer veya tür eşit değilse doğru döndürür. |  
| `>` | Büyük mü kontrol eder. |  
| `<` | Küçük mü kontrol eder. |  
| `>=` | Büyük veya eşit mi kontrol eder. |  
| `<=` | Küçük veya eşit mi kontrol eder. |  
| `&&` | Ve koşulu. |  
| `||` | Veya koşulu. |  
| `!` | Değil koşulu. |

**Örnek:**

```
let yas = 25;

console.log(yas > 18);  // true
console.log(yas < 18);  // false
console.log(yas === 25); // true
```

## **6. JavaScript Koşul Kodları (If / Else)**

Belirli bir koşul gerçekleştiğinde farklı işlemler yapılmasını sağlar.

|Kod|Görevi|
|---|---|
|`if`|Koşul doğruysa çalışır.|
|`else`|Önceki koşul doğru değilse çalışır.|
|`else if`|Yeni bir koşul kontrol eder.|
|`switch`|Birden fazla durumu karşılaştırır.|
|`case`|Switch içerisindeki durumları belirtir.|
|`default`|Hiçbir durum eşleşmezse çalışır.|

**Örnek:**

```
let yas = 20;

if (yas >= 18) {
    console.log("Giriş yapabilirsiniz.");
} else {
    console.log("Yaşınız yeterli değil.");
}
```

## **7. JavaScript Döngü Kodları**

Bir işlemi birden fazla kez tekrarlamak için kullanılır.

|Kod|Görevi|
|---|---|
|`for`|Belirli sayıda tekrar yapar.|
|`while`|Koşul doğru olduğu sürece çalışır.|
|`do while`|En az bir kez çalışır, sonra koşulu kontrol eder.|
|`break`|Döngüyü durdurur.|
|`continue`|Mevcut turu atlayıp sonraki tura geçer.|

**Örnek:**

```
for (let i = 1; i <= 5; i++) {
    console.log("Merhaba " + i);
}
```

Bu kod ekrana 5 kez Merhaba yazdırır.

## **8. JavaScript Fonksiyon Kodları**

Tekrar tekrar kullanabileceğin kod blokları oluşturmanı sağlar.

|Kod|Görevi|
|---|---|
|`function`|Fonksiyon oluşturur.|
|`return`|Fonksiyondan sonuç döndürür.|
|`=>`|Arrow function oluşturur.|
|`()`|Parametreleri belirtir.|
|`{}`|Fonksiyonun çalışma alanını belirler.|

**Örnek:**

```
function selamVer() {
    console.log("Merhaba Furkan!");
}

selamVer();
```

Bir de parametre alan fonksiyon:

```
function topla(sayi1, sayi2) {
    return sayi1 + sayi2;
}

console.log(topla(10, 20));
```

## **9. JavaScript Dizi (Array) Kodları**

Birden fazla bilgiyi tek bir değişken içerisinde saklamanı sağlar.

|Kod|Görevi|
|---|---|
|`push()`|Dizinin sonuna eleman ekler.|
|`pop()`|Son elemanı siler.|
|`shift()`|İlk elemanı siler.|
|`unshift()`|İlk sıraya eleman ekler.|
|`length`|Eleman sayısını verir.|
|`includes()`|Belirli bir elemanın bulunup bulunmadığını kontrol eder.|
|`indexOf()`|Elemanın sırasını bulur.|
|`map()`|Elemanları dönüştürerek yeni dizi oluşturur.|
|`filter()`|Koşula uyan elemanlardan yeni dizi oluşturur.|
|`forEach()`|Her eleman için işlem yapar.|

**Örnek:**

```
let urunler = ["Klavye", "Mouse"];

urunler.push("Monitör");

console.log(urunler);
console.log(urunler.length);
```

## **10. JavaScript Nesne (Object) Kodları**

Bir ürünün veya kişinin birden fazla özelliğini tek bir yapıda tutar.

**Örnek:**

```
let bilgisayar = {
    marka: "Asus",
    ram: "16 GB",
    fiyat: 25000
};

console.log(bilgisayar.marka);
console.log(bilgisayar.ram);
console.log(bilgisayar.fiyat);
```

## **11. JavaScript HTML ile Etkileşim (DOM)**

Çok önemli

DOM, JavaScript kullanarak HTML içerisindeki öğeleri seçmeni ve değiştirmeni sağlar.

|Kod|Görevi|
|---|---|
|`document.getElementById()`|ID ile öğe seçer.|
|`document.querySelector()`|CSS seçicisiyle ilk eşleşen öğeyi seçer.|
|`document.querySelectorAll()`|Eşleşen tüm öğeleri seçer.|
|`innerHTML`|HTML içeriğini okur veya değiştirir.|
|`textContent`|Metin içeriğini okur veya değiştirir.|
|`style`|CSS özelliklerini JavaScript ile değiştirir.|
|`classList.add()`|CSS sınıfı ekler.|
|`classList.remove()`|CSS sınıfı siler.|
|`classList.toggle()`|CSS sınıfını açar veya kapatır.|
|`setAttribute()`|HTML özelliği ekler veya değiştirir.|

**Örnek:**

```
<h1 id="baslik">Merhaba</h1>

<button onclick="degistir()">Tıkla</button>
```

```
function degistir() {
    document.getElementById("baslik").textContent =
        "JavaScript Öğreniyorum!";
}
```

## **12. JavaScript Olay (Event) Kodları**

Kullanıcının yaptığı işlemleri algılamak için kullanılır.

|Kod|Görevi|
|---|---|
|`click`|Tıklama işlemini algılar.|
|`dblclick`|Çift tıklamayı algılar.|
|`mouseover`|Fare öğenin üzerine geldiğinde çalışır.|
|`mouseout`|Fare öğeden ayrıldığında çalışır.|
|`keydown`|Klavyede tuşa basıldığında çalışır.|
|`keyup`|Tuş bırakıldığında çalışır.|
|`submit`|Form gönderildiğinde çalışır.|
|`change`|Form alanının değeri değiştiğinde çalışır.|
|`input`|Giriş alanındaki değer değiştikçe çalışır.|
|`load`|Sayfa veya kaynak yüklendiğinde çalışır.|

**Örnek:**

```
document.getElementById("buton")
.addEventListener("click", function() {
    alert("Butona tıkladınız!");
});
```

## **13. JavaScript Zamanlayıcı Kodları**

Belirli sürelerde işlem yapmak için kullanılır.

|Kod|Görevi|
|---|---|
|`setTimeout()`|Belirli süre sonra bir kez çalışır.|
|`setInterval()`|Belirli aralıklarla tekrar çalışır.|
|`clearTimeout()`|Zaman aşımını iptal eder.|
|`clearInterval()`|Tekrarlanan zamanlayıcıyı durdurur.|

**Örnek:**

```
setTimeout(function() {
    alert("3 saniye geçti!");
}, 3000);
```

## **14. JavaScript Modern Kullanım Kodları**

Daha gelişmiş web siteleri hazırlarken sıkça kullanılır.

|Kod|Görevi|
|---|---|
|`try`|Hata oluşabilecek kodu çalıştırır.|
|`catch`|Oluşan hatayı yakalar.|
|`finally`|İşlem sonunda çalışır.|
|`throw`|Manuel hata oluşturur.|
|`import`|Başka dosyadan kod aktarır.|
|`export`|Başka dosyalarda kullanılacak kodu dışa aktarır.|
|`async`|Asenkron fonksiyon oluşturur.|
|`await`|Asenkron işlemin sonucunu bekler.|
|`fetch()`|Sunucudan veri alır veya sunucuya veri gönderir.|
|`JSON.parse()`|JSON metnini JavaScript verisine dönüştürür.|
|`JSON.stringify()`|JavaScript verisini JSON metnine dönüştürür.|

**Örnek:**

```
   örnekli bir biçimde temel kodlar bu kodlar okunarak değil uygulayarak akılda kalır. Burada bulunan kolar internet üzerinden alınmıştır daha detaylı anlatılabilmek için.
   buradaki bilgiler sadece bilinmesi için...