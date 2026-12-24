# 3 Katlı Asansör Projesi

Butonla seçilen kata giden, kabin yüksekliğini ultrasonik sensörle ölçen 3 katlı maket asansör.

## Projenin amacı
Gerçek asansörlerdeki temel fikri (kat çağırma, konum ölçme, motoru durdurma) küçük bir maket üzerinde uygulamak.

## Malzemeler
| Parça | Görevi |
|---|---|
| Arduino Uno | Ana kontrol kartı |
| L298N motor sürücü | Motorun yönünü kontrol eder |
| TT DC motor, makara ve ip | Kabini kaldırıp indirir |
| HC-SR04 ultrasonik sensör | Kabinin yüksekliğini ölçer |
| 3 adet buton | Kat seçimi |
| 2 adet 18650 pil | Güç kaynağı |

## Çalışma mantığı
1. Kullanıcı bir kat butonuna basar.
2. Sensör kabinin o anki yüksekliğini ölçer.
3. Kabin hedef katın altındaysa motor yukarı, üstündeyse aşağı döner.
4. Hedefe yaklaşık 1 cm kala motor durur.

## Geliştirme fikirleri
- Kat göstergesi ekranı
- Birden fazla kat çağrısını sıraya alma
- Üst ve alt sınır için güvenlik anahtarı

## Geliştirici
Emirhan Yeğenoğlu · [Web sitem](https://emirhanye.netlify.app/) · [GitHub](https://github.com/emos770)


## Demo Videosu

https://github.com/user-attachments/assets/45fac142-1fac-44a0-b2de-fe98cfa316b5
