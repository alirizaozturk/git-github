### Terminal Komutları
**ls (list)** : İçerisinde bulunduğumuz klasörleri ve dosyaları gösterir.
**pwd (print working directory)** : Bulunduğumuz klasör yolunu gösterir.
**cd (change directory)** : Klasörler arasında gezinmemizi sağlar.
 * cd klasor_adi
 - cd .. : bir üst klasöre döner.
 - cd ~ : home dizine döner
**mkdir (make directory)** : klasör oluşturur.
- mkdir klasor_adi && cd klasor_adi : klasör oluşturup içine girer.
**touch** : dosya oluşturmak için kullanılır.
- touch not.txt
- touch not.md
**rm (remove)** : Dosyaları silmek için kullanılır.
- rm not.txt
- rm -rf kullanarak klasörleride silebiliriz. (f:force)
**clear** : Terminali temizler.
**git** : Bu komut, tüm komutları terminale çıktı verir.
**git --version** : Terminalde hangi versiyonu kullandığımızı görebiliriz.

### Kullanıcı Adı ve email Belirleme
**git config --global user.name "Kullanici Adi"** : Kullanıcı adını berlirlemek için kullanılacak komut
- config - configuration
- git config user.name diyerek kontrol edebilirz.
**git config --global user.email kullanici_maili** : Kullanıcı adını berlirlemek için kullanılacak komut
- git config user.email ile kontrol edebilirz

### Git Temelleri
 **git status** : gitin güncel durumunu gösterir. (git bağlı mı değil mi)
 **git init** : Çalıştırıldığı klasörde yeni bir repo oluşturur. .git adında gizli bi klasör oluşturur.
 **git add** : klasör içindeki yapılan değişiklikleri staging area ya taşır.  
 - git add index.html :Sadece belirli bir dosyayı hazırlık alanına eklemek için
 - git add src/ Belirli bir klasördeki tüm değişiklikleri kaydetmek için
 - git add . : İçinde bulunduğun dizindeki (ve alt dizinlerdeki) tüm değişiklikleri eklemek için
**git commit -m "mesaj"** : git add ile staging area ya eklenen tüm değişiklikleri açıklayıcı bir metinle kaydetmek için kullanılır.
- git commit : Tek satırlık commit atmak yerine ilk satıra kısa bir başlık, alt satırlara ise uzun ve çok detaylı açıklamalar (örneğin neden belirli bir algoritmayı seçtiğinin detayları) yazmak istediğinde çok kullanışlıdır.
**git log** : Projenin geçmişinde yapılan tüm commitleri, en yeniden en eskiye doğru listeler.
- git log : Tüm detaylarıyla standart geçmişi görmek için
- git log --oneline : er bir commit'i tek satırda (sadece kısa hash ve mesaj) özet olarak görmek için
- git log --graph --oneline --all : Dal (branch) yapılarını ve birleşmeleri görsel bir ağaç grafiğiyle görmek için
**git ignore** : git add ile repoya eklemek istemediğimiz dosyaları, klasörleri ayırıyoruz.
- touch .gitignore : bu dosyanın içine repoya eklemek istemediğimiz dosyaların klasörleri yazıyoruz. Bu dosyalarda yapılan değişiklikleri de git status komutu ile görmeyiz.
- Örnek bir .gitignore dosyaları : https://github.com/github/gitignore

### Branch İşlemleri 
**git branch** : güncel brnach leri görmek için kullanılır.
**git branch <yeni_branch_ismi>** : Yeni branch oluşturmak için
**git switch <branch_ismi>** : Başka bir branch e geçmek için
**git merge** : Branchleri birleştirir.
- git merge <branch_ismi> : bulunduğumuz branch ile <branch_ismi> branch ini birleştirir.
##### Fast Forward İşlemi
- Diyelim ki `main` dalındasın ve yeni bir özellik geliştirmek için `yeni-ozellik` adında bir dal açtın. Sen bu yeni dalda çalışıp yeni commit'ler atarken, `main` dalında hiçbir yeni değişiklik yapılmadıysa (yani ana dal bıraktığın gibi duruyorsa), Git bu iki dalı birleştirirken fazladan bir "Merge Commit" (birleştirme kaydı) oluşturmaya gerek duymaz. Bunun yerine, `main` dalının işaretçisini (HEAD) alır ve doğrudan senin yeni dalının en son commit'ine doğru hızlıca ileri sarar. Sonuç olarak proje geçmişin dallanıp budaklanmadan, dümdüz bir çizgi (lineer) halinde kalır.

##### Merge Conflict İşlemi
İki farklı dalda (branch) aynı dosyanın aynı satırında farklı değişiklikler yapıldığında birleştirme (merge) işleminin çakışarak durmasıdır.
- Çözmek için çakışan dosya editörde açılır; `<<<<<<< HEAD`, `=======` ve `>>>>>>>` işaretleri ile istenmeyen kodlar silinip dosya kaydedilir.
- `git add <dosya_ismi>` ve ardından `git commit` yapılarak birleştirme işlemi manuel olarak tamamlanır.

- git merge --abort : Merge işlemi sırasında oluşan çakışmayı (conflict) iptal eder.
	 Projeyi merge işlemine başlamadan hemen önceki orijinal ve sorunsuz haline geri döndürmek için kullanılır.

##### Stash İşlemi
**git stash** : Henüz commit edilmemiş değişiklikleri geçici bir hafızaya (zulaya) alarak çalışma dizinini temizler. Başka bir branch'e acil geçiş yapmak gerektiğinde kodu kaybetmemek için çok kullanışlıdır.
- git stash : Değişiklikleri geçici olarak kaydeder ve bulunduğun branch'i son commit edilen temiz haline geri döndürür.
- git stash pop : Hafızadaki en son kaydedilen değişiklikleri çalışma alanına geri getirir ve bunu stash listesinden siler.
- git stash list : Hafızaya alınmış tüm stash kayıtlarını listeler.
- git stash apply : Hafızadaki değişiklikleri geri getirir ancak stash listesinden silmez (aynı değişiklikleri başka branch'lerde de uygulamak için). Çok detay!
- git stash drop : Listeden en son stash kaydını (veya belirtilen kaydı) kalıcı olarak siler.
- git stash clear : Tüm stash hafızasını tamamen temizler.

### Geçmişe Dönme İşlemleri
 **git restore** : Çalışma dizininde veya hazırlık alanında (staging area) yapılan değişiklikleri geri almak / iptal etmek için kullanılır.
- `git restore <dosya_ismi>` : Dosyada yapılan tüm değişiklikleri iptal ederek, dosyayı en son commit edildiği haline geri döndürür. (Dosyada yaptığın son değişiklikler kalıcı olarak silinir).
- `git restore --staged <dosya_ismi>` : Yanlışlıkla `git add` ile hazırlık alanına alınan bir dosyayı oradan çıkarır (unstage). Dosyadaki değişikliklerin silinmez, sadece commit edilecekler listesinden çıkarılmış olur.

**git checkout** : Projenin geçmişteki belirli bir noktasına (commit'ine) dönmek için kullanılır.
- git checkout <commit_hash> : Projeyi geçmişteki belirli bir commit'in durumuna döndürür. Eski kodları incelemek veya o noktadan yeni bir dal başlatmak için kullanılır.
- git checkout -- <dosya_ismi> : Belirtilen dosyadaki henüz kaydedilmemiş (commit edilmemiş) tüm değişiklikleri silerek dosyayı orijinal haline geri döndürür. (Bugünlerde bunun yerine git restore <dosya_ismi> kullanılıyor).
**git reset** : Yapılan commit'leri iptal etmek ve projeyi geçmişteki bir commit'e (versiyona) geri sarmak için kullanılır. Üç farklı zorluk seviyesi vardır:
- git reset <commit_hash> : Projenin commit geçmişini belirtilen hash koduna sahip eski bir versiyona geri sarar. Geri alınan commit'lerdeki kodları silmez, onları tekrar eklenmek (add) ve kaydedilmek (commit) üzere çalışma dizininde serbest bırakır.
- git reset --hard <commit_hash> : En sert geri alma işlemidir. Geçmişteki belirtilen commit'e döner ve o tarihten sonra yazılmış tüm kodları ve değişiklikleri kalıcı olarak siler.
**git revert** : Projenin geçmişini değiştirmeden ve silmeden, hatalı bir commit'i iptal etmek için kullanılır. Hatalı işlemleri tarihten kazımak yerine, o değişiklikleri tersine çeviren yeni bir commit oluşturur. (Özellikle ortak çalışılan projelerde geçmişi bozmadığı için en güvenli geri alma yöntemidir).
- git revert <commit_hash> : Belirtilen hash koduna sahip commit'te yapılan tüm değişiklikleri geri alır ve bu geri alma işlemini yepyeni bir commit olarak proje geçmişine ekler.
**git diff** (difference): Çalışma dizinindeki, hazırlık alanındaki (staging area) veya farklı versiyonlar arasındaki kod değişikliklerini satır satır incelemek için kullanılır. Eklenen kodları artı (+/yeşil), silinen kodları eksi (-/kırmızı) ile gösterir.
- git diff : Dosyalarda yaptığın ancak henüz hazırlık alanına almadığın (add yapılmamış) değişiklikleri gösterir.
- git diff <commit_hash> : Şu anki çalışma dizinin (güncel kodların) ile belirtilen o geçmiş commit arasındaki farkları gösterir.
- git diff --staged : Hazırlık alanına alınmış (add yapılmış) ve commit edilmeyi bekleyen değişiklikleri gösterir.
- git diff <branch_ismi_1> <branch_ismi_2> : İki farklı branch (dal) arasındaki kod farklılıklarını karşılaştırır.
- git diff HEAD : Son commit'ten (HEAD) bu yana projede yapılan tüm değişiklikleri tek seferde gösterir. Hem `git add` ile hazırlık alanına (staging area) alınmış hem de henüz alınmamış tüm kod farklılıklarını aynı anda incelemek için kullanılır.
**git rebase** : Bir dalı başka bir dalın en güncel hali üzerine taşımak ve proje geçmişini düz bir çizgi halinde tutmak için kullanılır. `git merge` işlemine bir alternatiftir ancak ondan farklı olarak proje geçmişini yeniden yazar.
- git rebase <branch_ismi> : Bulunduğun daldaki kendi commit'lerini alır ve belirtilen dalın (örneğin main dalının) en uç noktasına tek tek yeniden ekler. Bu sayede karmaşık birleştirme düğümleri (Merge Commit) oluşmaz ve tertemiz bir tarihçe elde edilir.

##### Github 
**git push** : Kendi bilgisayarında (lokalde) kaydettiğin commit'leri, uzak sunuculardaki (remote) depoya göndermek (yüklemek) için kullanılır.
- git push : Bulunduğun daldaki yeni commit'leri uzak sunucuya gönderir.
- git push origin <branch_ismi> : Değişiklikleri uzak sunucudaki (genellikle varsayılan olarak origin adını alır) belirtilen dala gönderir.
- git push -u origin <branch_ismi> : Yeni oluşturduğun bir dalı ilk defa uzak sunucuya gönderirken kullanılır. -u (upstream) parametresi, yerel dalını uzak sunucudaki dalla birbirine bağlar; böylece daha sonraki gönderimlerde sadece git push yazman yeterli olur. 
**git clone** : Uuzak sunucularda (remote) bulunan mevcut bir projeyi tüm commit geçmişi ve dallarıyla (branch) birlikte kendi bilgisayarına kopyalamak (indirmek) için kullanılır.
- git clone <repo_url> : Belirtilen bağlantıdaki (URL) projeyi bilgisayarında bulunduğun dizine klonlar.
- Klonlanan projenin içinde  .git gizli klasörü ve sunucu bağlantı ayarları otomatik olarak hazır geldiği için, projeyi indirdikten sonra ayrıca git init komutunu çalıştırmana gerek yoktur.
**git fetch** : Uzak sunucudaki (remote) yeni değişiklikleri, commit'leri ve dalları bilgisayarına indirir ancak senin güncel kodlarınla (working directory) otomatik olarak birleştirmez.
- git fetch : Uzak sunucudaki güncellemeleri yerel Git hafızasına alır. Projedeki diğer geliştiricilerin neler yaptığını, kendi kodunu bozma riski olmadan güvenle incelemek için kullanılır.
**git pull** : Uzak sunucudaki (remote) güncel değişiklikleri bilgisayarına indirir ve bulunduğun aktif dalla otomatik olarak birleştirir. Arka planda sırasıyla git fetch ve git merge komutlarını peş peşe çalıştırır
- git pull : Varsayılan uzak sunucudaki güncellemeleri çeker ve mevcut dalına entegre eder.
- git pull origin <branch_ismi> : Uzak sunucudaki (origin) sadece belirtilen daldaki güncellemeleri çeker ve birleştirir.
- Dikkat: Kodları otomatik birleştirmeye çalıştığı için, senin yerelde yaptığın değişikliklerle sunucudakiler aynı satırda çakışırsa "Merge Conflict" yaşanabilir)