# Koyun Sayımı Yapan Sistem

Bu proje, video görüntülerinden koyunları algılayarak sayım yapan bir sistem sunar. Sistem, YOLO modeli ve SORT algoritması kullanarak her bir koyunu tanımlar ve sayar. Proje özellikle tarım ve hayvancılık sektöründe kullanılmak üzere geliştirilmiştir.

## Özellikler

- **Gerçek zamanlı koyun algılama:** Videodaki koyunlar anlık olarak algılanır.
- **Koyun sayımı:** Algılanan koyunlar benzersiz ID'lerle izlenir; sayım çizgisinden geçen her koyun bir kez sayılır.
- **Maskeleme:** Kare, modele verilmeden önce bir maskeyle işlenir.
- **Görsel arayüz:** Video üzerinde koyunların ID'leri ve toplam sayı görüntülenir.
- **Kısayol tuşları:** `q` çıkış, `s` 20 kare ileri sarma, boşluk tuşu duraklatma.

## Örnek çalıştırma

![16 numaralı koyun sayım çizgisini geçerken çizgi yeşile dönmüş, sayaç 3 gösteriyor](docs/sayim-ornegi.jpg)

`sheep-counter2.py`, 10,5 saniyelik bir koyun videosunda (1920×1080, 59 fps, 626 kare) şu sonucu verdi:

- **Sayım:** 4 koyun (ID 7, 15, 16 ve 20)
- **Sayacın arttığı kareler:** 226, 383, 391 ve 555 (görseldeki an: 391. kare)
- **Hız:** YOLOv8n ile, ekran kartı kullanmadan Intel Core i7-10750H işlemcide saniyede yaklaşık 9–10 kare

Bu ölçüm Aralık 2026'da Python 3.12, ultralytics 8.4, PyTorch 2.15 (CPU) ve OpenCV 4.14 ile alındı. Kütüphane sürümleri değişince tespitler, dolayısıyla sayım biraz farklı çıkabilir.

## Kurulum

1. Depoyu indirin:

   ```bash
   git clone https://github.com/ethemd8/sheep-counter.git
   cd sheep-counter
   ```

2. Kütüphaneleri yükleyin:

   ```bash
   pip install ultralytics opencv-python cvzone filterpy scikit-image
   ```

3. SORT algoritmasının `sort.py` dosyasını [abewley/sort](https://github.com/abewley/sort) deposundan indirip betikle aynı klasöre koyun. PyPI'deki `sort` paketi bu algoritma değildir.

4. Betik video ve model dosyasını göreli yoldan okur. Klasörleri şöyle düzenleyin:

   ```text
   ust-klasor/
   ├── sheep-counter/          bu depo: sheep-counter2.py, mask3.png, sort.py
   ├── Videos/koy4.mp4         sayım yapılacak video
   └── Yolo-Weights/yolov8n.pt bu depodaki model dosyası
   ```

5. Çalıştırın:

   ```bash
   python sheep-counter2.py
   ```

## Kullanım

- **Video:** `cap = cv2.VideoCapture("../Videos/koy4.mp4")` satırında videonun yolunu belirleyin.
- **Maske:** `mask3.png` kareyle aynı boyuta getirilir ve kare, modele verilmeden önce bu maskeyle `bitwise_and` işleminden geçer. Depodaki maskenin ortası beyaz, kenarları gridir. İncelenecek bölgeyi değiştirmek için maskeyi düzenleyin.
- **Sayım çizgisi:** `limits = [100, 400, 1300, 400]` satırı çizginin başlangıç ve bitiş noktalarıdır. Merkezi bu çizginin 15 piksel yakınına gelen koyun sayılır.
- **Güven eşiği:** Güven değeri 0,5'in altındaki tespitler sayılmaz.

## Kullanılan teknolojiler

- **YOLOv8 (ultralytics):** Koyunların tespiti.
- **OpenCV:** Görüntü işleme ve video analizi.
- **SORT:** Koyunları benzersiz ID'lerle izleme.
- **cvzone:** Kutuların ve etiketlerin çizimi.

## Gelecek geliştirmeler

- **Yüksek performanslı algılama:** Daha büyük veri kümeleri ve videolar için optimizasyon.
- **Çoklu video desteği:** Aynı anda birden fazla videonun analizi.
- **Koyun sağlık takibi:** Koyunların genel sağlık durumunu analiz eden ek modüller.
