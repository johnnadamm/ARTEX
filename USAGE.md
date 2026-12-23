# Claude session: claude --dangerously-skip-permissions --resume cc648892-baf9-4ac9-805a-26a4fdf29f1d
# Claude session2-last: claude --dangerously-skip-permissions --resume 7c728e15-5a90-4a66-be0f-478feb8281ee
# Günlük kullanım (~/ARTEX içinde)

sudo docker compose -f docker-compose.ghcr.yml up -d    # başlat
sudo docker compose -f docker-compose.ghcr.yml stop     # durdur
sudo docker compose -f docker-compose.ghcr.yml logs -f artex
- Yedek: PostgreSQL veritabanı, .env, data/ ve keys/. keys/secret.key kaybolursa kayıtlı gizli değerler açılamaz.
- Silme: down -v veritabanını da siler, dikkat et.


Durdurmadan önce arayüzden çalışan görevleri duraklat, böylece worker'lar temizlenir. Sonra kalan worker var mı bak (bkz. 5.2).


cd ~/ARTEX
Bu oturumda denemediğim komutların yanında "(denenmedi)" yazıyor.

---

1. İlk kurulum (bir kez)

1. Setup token'ı al:
sudo docker compose -f docker-compose.ghcr.yml logs artex | grep -i "setup token"
   Birden fazla satır çıkarsa en sonuncusunu kullan.
2. Tarayıcıda http://localhost:8787 adresini aç, token'ı yapıştır ve en az 12 karakterlik bir parola belirle. Kullanıcı adı sabit: ARTEX.
3. System → LLM: sağlayıcını ve API anahtarını ekle (Anthropic, OpenAI uyumlu ya da Ollama). Mümkünse yalnızca ARTEX için açılmış, harcama limitli bir anahtar kullan.
4. System → Settings: eşzamanlı worker sayısını belirle (varsayılan 3). Makinende 4 çekirdek ve 7 GB RAM var, her worker en fazla 2 CPU ve 2 GB kullanıyor. 2 iyi bir başlangıç.
5. Bütçe sınırı koy (önerilir): şu an sınır yok, token harcaması sınırsız. ~/ARTEX/.env dosyasının sonuna ekle:
ARTEX_TASK_BUDGET_TOKENS=1000000
ARTEX_INTENT_BUDGET_TOKENS=200000
   Sonra paneli yeni ayarlarla yeniden oluştur:
sudo docker compose -f docker-compose.ghcr.yml up -d artex
   Belgelere göre 70.000'in altındaki görev bütçesi neredeyse hiç worker çalıştırmıyor. Rakamları kendi kullanımına göre ayarla.

---

2. Başlatma, durdurma, durum

┌──────────────────────┬──────────────────────────────────────────────────────────────┬───────────────────────────────────────────────────────────────────────────────┐
│        İşlem         │                            Komut                             │                                      Not                                      │
├──────────────────────┼──────────────────────────────────────────────────────────────┼───────────────────────────────────────────────────────────────────────────────┤
│ Başlat               │ sudo docker compose -f docker-compose.ghcr.yml up -d         │ VM açılınca zaten otomatik başlıyor                                           │
├──────────────────────┼──────────────────────────────────────────────────────────────┼───────────────────────────────────────────────────────────────────────────────┤
│ Durdur               │ sudo docker compose -f docker-compose.ghcr.yml stop          │ Her şey korunur. Bir sonraki açılışta da kapalı kalır, up -d ile geri açılır. │
├──────────────────────┼──────────────────────────────────────────────────────────────┼───────────────────────────────────────────────────────────────────────────────┤
│ Yeniden başlat       │ sudo docker compose -f docker-compose.ghcr.yml restart artex │ Yalnızca panel. .env değişiklikleri için up -d artex gerekir.                 │
├──────────────────────┼──────────────────────────────────────────────────────────────┼───────────────────────────────────────────────────────────────────────────────┤
│ Durum                │ sudo docker compose -f docker-compose.ghcr.yml ps            │ artex Up, diğer ikisi (healthy) olmalı                                        │
├──────────────────────┼──────────────────────────────────────────────────────────────┼───────────────────────────────────────────────────────────────────────────────┤
│ Sağlık               │ curl -s http://127.0.0.1:8787/api/health                     │ {"ok":true} dönmeli                                                           │
├──────────────────────┼──────────────────────────────────────────────────────────────┼───────────────────────────────────────────────────────────────────────────────┤
│ Konteynerleri kaldır │ sudo docker compose -f docker-compose.ghcr.yml down          │ Veri kalır, konteynerler silinir                                              │
└──────────────────────┴──────────────────────────────────────────────────────────────┴───────────────────────────────────────────────────────────────────────────────┘

⚠️ Asla down -v çalıştırma: veritabanı volume'unu siler ve tüm görevler, bulgular ve ayarlar gider.

Durdurmadan önce arayüzden çalışan görevleri duraklat, böylece worker'lar temizlenir. Sonra kalan worker var mı bak (bkz. 5.2).

---

3. Her görevden önce

1. Yetkiyi doğrula: hedefin yazılı izni ya da program kapsamı olmalı.
2. Scope'u dar tut: yalnızca izinli alan adları ve IP'ler. Geniş CIDR, 192.168.x, 10.x, 172.16–31.x ekleme. Ekleme sebebin aşağıda:
   - Egress proxy bu aralıkları varsayılan olarak engelliyor.
   - Scope'a eklersen ele geçirilmiş bir worker senin LAN'ına ulaşabilir.
3. Scope onayı: v0.7.1'de worker'ın ağa çıkabilmesi için Task Scope'un senin tarafından onaylanması gerekiyor. Ajanın eklediği scope yalnızca kapsama bilgisi olarak kalıyor.
4. Target gate: görev oluştururken ya da görev özetinden açık bırak.
5. İsteğe bağlı onay kuralları: honeypot riskine karşı riskli komutlara onay kuralı ekleyebilirsin. Otonomluğu azaltır, o yüzden karar senin. Örnek argv kuralları: ["pip","install"], ["python3","-m","pip"].
   - Sınırı: bu kurallar yalnızca tek ve basit komutları yakalar. bash -c '...' gibi sarılı komutları kaçırabilir.

---

4. Görev sırasında izleme

Arayüzde:
- Sessions / tool calls: ajanın çalıştırdığı her komut ve çıktısı.
- Exploration graph: hangi yönde ilerlediği.
- Interception approvals: onay bekleyen komutlar. Onay kuralı eklediysen buraya bak.
- Traffic: kayıtlı HTTP trafiği.

Terminalde, ikinci bir pencerede:
# Panel logunu canlı izle
sudo docker compose -f ~/ARTEX/docker-compose.ghcr.yml logs -f --tail=100 artex

# Görevlerin worker ve proxy konteynerleri
sudo docker ps --filter label=artex.managed_by=artex-runner \
  --format 'table {{.Names}}\t{{.Status}}\t{{.Label "artex.task"}}'

# Kaynak kullanımı
sudo docker stats --no-stream $(sudo docker ps -q --filter label=artex.managed_by=artex-runner)

---

5. Log ve kayıt analizi

5.1 Panel ve runner logları

cd ~/ARTEX

# Son 1 saatteki hata ve uyarılar
sudo docker compose -f docker-compose.ghcr.yml logs --since 1h artex | grep -iE 'error|warn|fail|panic|denied'

# Runner'ın Docker hataları (silme hatası burada görünür)
sudo docker compose -f docker-compose.ghcr.yml logs --since 24h artex-runner | grep -i 'backend error'

# Sandbox durumu: "ARTEX_SANDBOX=required: connected" görmelisin
sudo docker compose -f docker-compose.ghcr.yml logs artex | grep -iE 'sandbox|isolation'

┌─────────────────────────────────────────┬────────────────────────────────────────────────────────────────────────────────────────────────┐
│               Log satırı                │                                             Anlamı                                             │
├─────────────────────────────────────────┼────────────────────────────────────────────────────────────────────────────────────────────────┤
│ self-test passed                        │ İzolasyon sağlam                                                                               │
├─────────────────────────────────────────┼────────────────────────────────────────────────────────────────────────────────────────────────┤
│ self-test failed                        │ Panel başlamaz, izolasyon bozuk                                                                │
├─────────────────────────────────────────┼────────────────────────────────────────────────────────────────────────────────────────────────┤
│ connected to artex-runner               │ Sandbox çalışıyor                                                                              │
├─────────────────────────────────────────┼────────────────────────────────────────────────────────────────────────────────────────────────┤
│ runner unavailable / task paused        │ Runner düşmüş, görev duraklatılmış                                                             │
├─────────────────────────────────────────┼────────────────────────────────────────────────────────────────────────────────────────────────┤
│ EGRESS ENFORCEMENT IS OFF               │ Panel için isteğe bağlı egress-guard katmanı kapalı. Normal, worker'lar zaten proxy arkasında. │
├─────────────────────────────────────────┼────────────────────────────────────────────────────────────────────────────────────────────────┤
│ remove network ... has active endpoints │ v0.7.1 silme hatası, bkz. 5.2                                                                  │
└─────────────────────────────────────────┴────────────────────────────────────────────────────────────────────────────────────────────────┘

5.2 Artık kalan worker'ları bulma ve temizleme

Bir görevi sildikten sonra çalıştır:
sudo docker ps -a --filter label=artex.managed_by=artex-runner \
  --format '{{.Names}}\t{{.Status}}\t{{.Label "artex.task"}}'
sudo docker network ls --filter name=artex-task- --format '{{.Name}}'
Arayüzde artık olmayan bir görevin konteyneri listede varsa (<ID> yerine görev numarasını yaz):
sudo docker rm -f artex-worker-<ID> artex-egress-<ID>
sudo docker network rm artex-task-<ID>
Çalışan bir görevin konteynerini silme. Önce arayüzde görevin durumuna bak.

5.3 Egress kayıtları: honeypot ve C2 tespiti için en önemli kayıt

Worker'ın her dış bağlantısı ~/ARTEX/data/egress-audit/<görev-ID>/egress.jsonl dosyasına yazılıyor. Alanlar: ts, host, port, resolved_ip, protocol, decision (allow/deny), bytes.

F=... satırı yalnızca o terminal oturumu için geçerli. Kalıcı bir tanım değil, terminali kapatınca kaybolur.
F=~/ARTEX/data/egress-audit/<ID>/egress.jsonl

# Tüm bağlantılar, tablo halinde
sudo jq -r '[.ts,.decision,.protocol,.host,.port,.bytes]|@tsv' "$F" | column -t | less

# Engellenen denemeler: ajan ya da ele geçirilmiş kod scope dışına çıkmaya çalışmış
sudo jq -r 'select(.decision=="deny")|"\(.host):\(.port)"' "$F" | sort | uniq -c | sort -rn

# 80/443 dışındaki portlara izin verilmiş bağlantılar
sudo jq -r 'select(.decision=="allow" and .port!=80 and .port!=443)|[.ts,.host,.port,.bytes]|@tsv' "$F"

# En çok veri taşıyan bağlantılar
sudo jq -r '[.bytes,.host,.port,.ts]|@tsv' "$F" | sort -rn | head -20
Şüpheli işaretler:
- Tarama araçlarıyla açıklanamayan sıradışı portlar.
- Aynı hedefe tekrar tekrar giden küçük ama sürekli bağlantılar (beacon).
- Taramaya göre fazla çıkan veri.
- Scope dışı adreslere sık engellenen denemeler.

Bunlardan biri varsa görevi duraklat ve worker'ı incele (bkz. 5.4).

5.4 Şüpheli bir worker'ı incelemek

sudo docker top artex-worker-<ID>                  # içinde hangi süreçler çalışıyor
sudo docker logs artex-worker-<ID>                 # init çıktısı (genelde az)
sudo docker diff artex-worker-<ID>                 # yazılabilir alanlarda ne değişmiş
sudo ls -la ~/ARTEX/data/tasks/<ID>/               # görev dosyaları: sadece listele, çalıştırma
sudo docker events --since 1h --until 0s --filter label=artex.task=<ID>
Beklemediğin süreçler görürsen: python3 -c ..., uzun süre çalışan bağlantılar ya da memfd gibi tuhaf yollar. Bu durumda görevi duraklat, sonra konteyneri sil (5.2).

5.5 Docker servisi

sudo journalctl -u docker --since today --no-pager | grep -iE 'error|apparmor' | tail -30
apparmor ... could not be loaded hatası geri gelirse kurulumdaki AppArmor sorunu tekrarlamış demektir.

---

6. Görevden sonra sonuçları doğrulama

1. Findings: her bulgunun doğrulama durumuna ve kanıt gücüne (POE) bak. verified olmayanlara şüpheyle yaklaş.
2. Kanıta bak: bulguya bağlı kayıtlı istek ve yanıtı aç. Yanıtta gerçekten kanıt var mı, yoksa sadece hedefin "başardın" demesi mi?
3. "RCE bulundu" bulgularına özellikle dikkat: ArtexPot yazısında ajanların kendi ele geçirilişlerini hedefe ait bir bulgu olarak raporladığı anlatılıyor. Bu tür bulguyu egress kayıtlarıyla karşılaştır (5.3).
4. Retest: düzeltme sonrası retester ajanıyla tekrar dene.
5. Görev dosyaları: data/tasks/<ID>/ içindekileri Parrot'ta asla çalıştırma. Python, pip, git checkout ya da ikili dosya da dahil. İncelemen gerekirse yalnızca less veya xxd gibi araçlarla oku.

---

7. Bakım

7.1 Yedekleme (haftalık ve her güncellemeden önce)

mkdir -p ~/artex-backups
sudo docker exec artex-postgres-1 pg_dump -U artex artex | gzip > ~/artex-backups/db-$(date +%F).sql.gz
sudo tar -czf ~/artex-backups/files-$(date +%F).tgz -C ~/ARTEX .env keys data
- keys/secret.key yedeklenmezse veritabanındaki şifreli bilgiler (LLM anahtarları, görev kimlik bilgileri) geri açılamaz.
- Bu yedekler sır içerir. Güvenli bir yerde sakla.

7.2 Güncelleme (yeni sürüm çıkınca)

1. GitHub Releases'tan sürüm notlarını oku. Özellikle silme hatasının ve #773/#777 düzeltmelerinin gelip gelmediğine bak.
2. Önce yedek al (7.1).
3. ~/ARTEX/.env içinde ARTEX_IMAGE_TAG=v0.7.1 satırını yeni sürümle değiştir.
4. Güncelle:
cd ~/ARTEX
sudo docker compose -f docker-compose.ghcr.yml --profile build-only pull
sudo docker compose -f docker-compose.ghcr.yml up -d
sudo docker compose -f docker-compose.ghcr.yml ps
curl -s http://127.0.0.1:8787/api/health
   --profile build-only olmadan worker ve egress-proxy imajları güncellenmez.

7.3 Parolayı unutursan (denenmedi)

cd ~/ARTEX
sudo ./reset-password.sh -m docker -c artex-postgres-1 --exec docker
sudo docker compose -f docker-compose.ghcr.yml restart artex

7.4 Disk kontrolü

sudo docker system df
sudo du -sh ~/ARTEX/data
df -h /
Ana imaj tek başına yaklaşık 6 GB. Güncellemelerden sonra eski imajları sudo docker image prune ile temizleyebilirsin. Silmeden önce listeyi kontrol et: BloodHound imajları da aynı yerde.

---

8. Yapmaman gerekenler

- down -v çalıştırmak.
- .env'de ARTEX_SANDBOX=off kullanmak. İzolasyonu kapatır, ArtexPot senaryosuna geri dönersin.
- ARTEX_BIND_ADDR=0.0.0.0 yapmak. Gerekirse SSH tüneli kullan.
- Scope'a özel ağları ya da geniş CIDR'ları eklemek.
- data/tasks içeriğini host'ta çalıştırmak.
- qemu/binfmt paketlerini kaldırmak. Worker'daki x86-64 programlar bunlarla çalışıyor.
- VM'de kişisel SSH anahtarı ya da kimlik bilgisi tutmak. ~/.ssh/id_ed25519 şu an bu VM'de, ne işe yaradığını gözden geçirmeni öneririm.

---

9. Hızlı sorun giderme

Tablodaki komutlar cd ~/ARTEX yaptığını varsayıyor.

┌─────────────────────────────────────┬───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│               Belirti               │                                                                                    Kontrol                                                                                    │
├─────────────────────────────────────┼───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┤
│ Arayüz açılmıyor                    │ sudo docker compose -f docker-compose.ghcr.yml ps, sonra curl -s http://127.0.0.1:8787/api/health, sonra sudo docker compose -f docker-compose.ghcr.yml logs --tail=120 artex │
├─────────────────────────────────────┼───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┤
│ artex sürekli yeniden başlıyor      │ Logda self-test failed ya da DB hatası ara                                                                                                                                    │
├─────────────────────────────────────┼───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┤
│ Görev hemen duraklıyor              │ sudo docker compose -f docker-compose.ghcr.yml logs artex-runner. Runner healthy mi?                                                                                          │
├─────────────────────────────────────┼───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┤
│ Görev başlıyor ama ağa çıkamıyor    │ Task Scope onaylandı mı? Egress kaydında deny satırları var mı?                                                                                                               │
├─────────────────────────────────────┼───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┤
│ Worker açılmıyor, AppArmor hatası   │ sudo journalctl -u docker (5.5)                                                                                                                                               │
├─────────────────────────────────────┼───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┤
│ Görev silindi ama konteyner duruyor │ v0.7.1 hatası, bkz. 5.2                                                                                                                                                       │
├─────────────────────────────────────┼───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┤
│ engine idle logu                    │ LLM tanımlı değil (System → LLM)                                                                                                                                              │
└─────────────────────────────────────┴───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┘





