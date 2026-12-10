# Bilişim Kulübü Duyuru Sunucusu

**Ad Soyad:** Khadra Ali Khoder

**Port:** 8576

## Projenin Amacı

Bu projede Linux ortamında Nginx kullanarak bir bilişim kulübü duyuru sunucusu oluşturdum. Duyuruların otomatik olarak güncellenmesini sağladım.

## Adım 1 – Makine Bilgileri

Linux sisteminin bellek, disk, işlemci ve ağ bilgilerini ilgili komutları kullanarak inceledim. Elde ettiğim sonuçları kanitlar klasörüne kaydettim.

## Adım 2 – Kulüp Klasörü ve İzinler

Kulüp grubunu ve /srv/kulup klasörünü oluşturdum. Klasörün sahiplik ve erişim izinlerini düzenledim.

## Adım 3 – Nginx Kurulumu

Nginx web sunucusunu kurdum ve 8576 portunda çalışacak şekilde yapılandırdım. Web sunucusunun aktif olduğunu ve yapılandırmanın doğru olduğunu kontrol ettim.

## Adım 4 – Duyuru Betiği ve Cron

duyurular.txt dosyasını ve duyuru.sh adlı Bash betiğini oluşturdum. Cron kullanarak web sayfasının her 5 dakikada bir otomatik olarak güncellenmesini sağladım.

## Adım 5 – Ağ Kontrolü

ss komutu ile 8576 portunun dinlendiğini kontrol ettim. curl komutu ile sunucunun HTTP 200 OK yanıtı verdiğini doğruladım.

## Adım 6 - Nginx Günlükleri

Nginx servisinin systemd günlüğünün son 5 satırını journalctl komutuyla, erişim günlüğünün son 5 satırını ise tail komutuyla görüntüledim. Elde ettiğim çıktıları kanitlar/6-gunluk.txt dosyasına kaydettim.

## Adım 7 – Yedek Alma

/srv/kulup klasörünün tar.gz formatında yedeğini oluşturdum. Yedek dosyasının içeriğini kontrol ederek sonucu kaydettim.

## Adım 8 – Proje Dokümantasyonu

Proje boyunca gerçekleştirdiğim işlemleri README.md dosyasında açıkladım. Her aşamanın sonunda ilgili dosyaları GitHub deposuna gönderdim.
## Yapay Zekâ Kullanımı

Proje sırasında Linux komutlarını anlamak, Bash betiğini hazırlamak, karşılaştığım hataları çözmek ve README.md dosyasını düzenlemek için ChatGPT'den destek aldım. Komutları kendi terminalimde çalıştırarak sonuçlarını kontrol ettim.

## Sunucu Adresi

http://localhost:8576

## Sonuç

Nginx web sunucusu başarıyla çalışmaktadır. Duyurular Cron aracılığıyla otomatik olarak güncellenmekte ve web sayfasında görüntülenmektedir.
