<div align="center">

# 💿 DISKLENS
### Disk analizi, program kaldırma ve dosya temizliği
*Portable disk analyzer, app uninstaller and file cleaner*

[![Release](https://img.shields.io/badge/S%C3%BCr%C3%BCm-v1.2.0-111111?style=for-the-badge&logo=windows&logoColor=white)](../../releases/latest)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011%20(64--bit)-0078D6?style=for-the-badge&logo=windows11&logoColor=white)](../../releases/latest)
[![License](https://img.shields.io/badge/Lisans-Freeware%20%2F%20Closed--Source-555555?style=for-the-badge)](LICENSE)
[![Checksum](https://img.shields.io/badge/Checksum-SHA--256-2E7D32?style=for-the-badge)](#dosya-doğrulama--file-verification)

[![Buy Me A Coffee](https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png)](https://buymeacoffee.com/vibeabi)

---

**[🇹🇷 Türkçe](#-türkçe) • [🇬🇧 English](#-english) • [⬇️ İndir / Download](../../releases/latest)**

</div>

---

# 🇹🇷 Türkçe

**[DiskLens v1.2.0 indir · Windows x64](https://github.com/abivibe/DiskLens/releases/download/v1.2.0/DiskLens.exe)** · [Sürüm notları](https://github.com/abivibe/DiskLens/releases/tag/v1.2.0)

DiskLens, hangi klasör ve dosyaların en çok alan kapladığını gösterir. Tek EXE olarak çalışır. Windows 10 veya 11 ve Microsoft Edge WebView2 Runtime gerekir. .NET kurulumu gerekmez.

### Kullanım

1. **DiskLens.exe** dosyasını indirin ve aşağıdaki SHA-256 değeriyle doğrulayın. Normal kullanıcı olarak başlatın.
2. **Sürücüyü seçin.** İlk liste açıldığında tarama arka planda sürer. Boyutu henüz hesaplanmamış klasörlerde çizgi görünür. Okunamayan öğeler varsa toplamlar eksik olabilir.
3. **Büyük klasörleri inceleyin.** İlk 300 satırdan sonra listenin altından devamını yükleyin. Arama tam listeyi tarar. Toplu seçim yüklü satırları kapsar.
4. **İşlemden önce listeyi kontrol edin.** Silme, taşıma ve gereksiz dosya temizliğinde ayrı bir onay penceresi açılır. Arama yalnızca görünümü süzer. **Onay, tüm sayfalardaki öğelere uygulanır.** İptal etmek için Esc tuşuna basın.

### Temizlik ve program kaldırma

- Geçici dosyalar, bazı tarayıcı önbellekleri, hata dökümleri, geri dönüşüm kutusundaki tekil dosyalar ve bazı geçersiz başlangıç kayıtları incelenir. Kalıcı temizliği onaylamadan önce yolları gözden geçirin.
- Program kaldırırken bilinen kurulum yolları ve kaldırma komutu gösterilir. Harici kaldırıcı listede görünmeyen dosyaları veya kayıtları da değiştirebilir. Tespit edilen kalıntılar için ayrıca onay istenir.
- Temizlik geçmişi uygulamada görüntülenebilir. Sistem geri yükleme ve bazı depolama ayarları yönetici izni gerektirebilir.

---

# 🇬🇧 English

**[Download DiskLens v1.2.0 · Windows x64](https://github.com/abivibe/DiskLens/releases/download/v1.2.0/DiskLens.exe)** · [Release notes](https://github.com/abivibe/DiskLens/releases/tag/v1.2.0)

DiskLens shows which files and folders take up the most space. It runs as a single executable on Windows 10 or 11 with Microsoft Edge WebView2 Runtime. No .NET installation is required.

### Getting started

1. Download **DiskLens.exe**, verify its SHA-256 below and launch it as a standard user.
2. **Choose a drive.** The first listing appears while scanning continues in the background. A dash indicates a pending folder size. Unreadable items may make totals incomplete.
3. **Explore large folders.** Load more rows after the first 300. Search covers the full list. Bulk selection applies to loaded rows.
4. **Review the list before proceeding.** Deleting, moving and cleaning files opens a separate confirmation dialog. Search only filters the display. **Confirmation applies to all items across all pages.** Press Esc to cancel.

### Cleanup and uninstalling

- Cleanup checks temporary files, selected browser caches, crash dumps, individual Recycle Bin files and certain stale startup entries. Review paths before confirming permanent cleanup.
- DiskLens shows known installation paths and the uninstall command. External uninstallers may also change other files or registry entries. Identified leftovers require separate confirmation.
- Review cleanup history in the app. Restore points and some storage settings may require administrator privileges.

---

## Dosya Doğrulama / File Verification

| Bilgi / Info | Değer / Value |
| :--- | :--- |
| **Dosya / File** | `DiskLens.exe` |
| **Boyut / Size** | `2.24 MiB` (Windows x64) |
| **SHA-256** | `88095A628BF472B360B6862EE32A60F78E8C76A867D48DC05F3AF11C1D76D7CC` |

PowerShell

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\DiskLens.exe
```

[Freeware license · Closed source](LICENSE)

---

<div align="center">

**Crafted by [@abivibe](https://github.com/abivibe)**

</div>
