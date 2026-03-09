# M4DI NewsTrader Pro v2.0 — Enhanced Edition

> **Expert Advisor Trading Berita Otomatis untuk MetaTrader 5**

[![MQL5](https://img.shields.io/badge/MQL5-MetaTrader%205-blue)](https://www.mql5.com)
[![Version](https://img.shields.io/badge/Versi-2.0-green)]()
[![License](https://img.shields.io/badge/Lisensi-MIT-yellow)]()

---

## 📌 Tentang EA Ini

**M4DI NewsTrader Pro v2.0** adalah Expert Advisor (EA) profesional untuk MetaTrader 5 yang mengotomatiskan trading di sekitar rilis berita ekonomi berdampak tinggi. EA ini menggunakan Kalender Ekonomi bawaan MT5 untuk mendeteksi berita yang akan datang, lalu memasang pending order Buy Stop dan Sell Stop sebelum rilis — menangkap lonjakan volatilitas ke arah mana pun pasar bergerak.

Versi v2.0 Enhanced Edition ini menghadirkan berbagai filter canggih dan manajemen risiko yang tidak ada di versi sebelumnya.

---

## ✨ Fitur

### Logika Trading Utama
- Membaca **Kalender Ekonomi MT5** secara otomatis dan memfilter berdasarkan mata uang, tingkat dampak, dan kata kunci
- Memasang pending order **OCO (One-Cancels-Other)** Buy Stop & Sell Stop sebelum berita
- Membatalkan order yang tersisa secara otomatis setelah salah satu sisi terisi
- Window kedaluwarsa order yang dapat dikonfigurasi setelah rilis berita

### 🆕 Baru di v2.0
| Fitur | Deskripsi |
|---|---|
| **Anti-Spread Explosion** | Memantau rata-rata spread bergulir dan memblokir order baru saat spread melonjak tidak normal |
| **ATR Volatility Filter** | Melewati trading ketika volatilitas pasar terlalu rendah atau terlalu tinggi berdasarkan ATR |
| **Dynamic Order Distance** | Menyesuaikan jarak pending order dari harga secara otomatis menggunakan pengali ATR |
| **News Type Filter** | Filter berita berdasarkan kata kunci (contoh: NFP, CPI, Suku Bunga, GDP) |
| **Auto Lot Sizing** | Perhitungan lot otomatis berbasis risiko sebagai persentase dari saldo akun |
| **One Trade Per Day** | Batas trading harian opsional dengan jumlah maksimum yang dapat dikonfigurasi |
| **Slippage Protection** | Mendeteksi dan mencatat slippage berlebih saat order terisi; opsional menutup posisi yang buruk |
| **Break Even** | Memindahkan Stop Loss ke titik entry secara otomatis setelah target profit tercapai |
| **Trailing Stop** | Trailing stop dinamis dengan start, jarak, dan step yang dapat dikonfigurasi |

### 📊 Panel Informasi di Chart
- Panel informasi yang menampilkan:
  - Status EA dan filter yang aktif
  - Berita berikutnya + hitung mundur
  - ATR saat ini, spread, jarak dinamis, lot yang dihitung
  - Pending order, posisi terbuka, trading hari ini
  - P&L sesi berjalan
- Garis vertikal opsional di waktu rilis berita
- Notifikasi suara untuk event order dan pengisian

---

## ⚙️ Parameter Input

### NEWS FILTER (Filter Berita)
| Parameter | Default | Keterangan |
|---|---|---|
| `InpFilterByCurrency` | `true` | Hanya trading berita yang berkaitan dengan mata uang simbol chart |
| `InpTradeLow` | `false` | Trading berita berdampak rendah |
| `InpTradeMedium` | `true` | Trading berita berdampak sedang |
| `InpTradeHigh` | `true` | Trading berita berdampak tinggi |
| `InpMinutesBefore` | `5` | Pasang order X menit sebelum berita |
| `InpMinutesExpiry` | `10` | Batalkan pending order X menit setelah berita |
| `InpCalendarRefreshMin` | `5` | Refresh kalender ekonomi setiap X menit |

### NEWS TYPE FILTER (Filter Jenis Berita)
| Parameter | Default | Keterangan |
|---|---|---|
| `InpFilterByNewsType` | `false` | Aktifkan filter berita berbasis kata kunci |
| `InpNewsKeywords` | `NFP,Non-Farm,CPI,...` | Kata kunci dipisahkan koma |
| `InpKeywordMatchExact` | `false` | Pencocokan tepat vs. mengandung kata kunci |

### ORDER SETTINGS (Pengaturan Order)
| Parameter | Default | Keterangan |
|---|---|---|
| `InpLotSize` | `0.01` | Ukuran lot tetap (digunakan jika Auto Lot dinonaktifkan) |
| `InpStopDistance` | `150` | Jarak pending order dari harga (poin) |
| `InpStopLoss` | `300` | Jarak Stop Loss (poin) |
| `InpTakeProfit` | `600` | Jarak Take Profit (poin) |
| `InpMaxSpread` | `30` | Spread maksimum yang diizinkan sebelum memblokir order |
| `InpSlippage` | `30` | Toleransi slippage untuk eksekusi order |
| `InpMagicNumber` | `20241201` | Nomor magic EA sebagai identifikasi |

### AUTO LOT SIZING (Ukuran Lot Otomatis)
| Parameter | Default | Keterangan |
|---|---|---|
| `InpAutoLot` | `true` | Aktifkan perhitungan lot otomatis berbasis risiko |
| `InpRiskPercent` | `1.0` | Risiko per trade sebagai % dari saldo akun |
| `InpMinLot` | `0.01` | Ukuran lot minimum yang diizinkan |
| `InpMaxLot` | `5.0` | Ukuran lot maksimum yang diizinkan |

### ANTI SPREAD EXPLOSION (Proteksi Lonjakan Spread)
| Parameter | Default | Keterangan |
|---|---|---|
| `InpAntiSpreadExplosion` | `true` | Aktifkan proteksi lonjakan spread |
| `InpSpreadSampleSize` | `30` | Jumlah sampel untuk menghitung rata-rata bergulir |
| `InpSpreadMultiplier` | `2.5` | Blokir order jika spread > Rata-rata × Pengali |
| `InpSpreadCooldown` | `30` | Periode cooldown (detik) setelah lonjakan |

### ATR VOLATILITY FILTER (Filter Volatilitas ATR)
| Parameter | Default | Keterangan |
|---|---|---|
| `InpUseATRFilter` | `true` | Aktifkan filter volatilitas berbasis ATR |
| `InpATRPeriod` | `14` | Periode perhitungan ATR |
| `InpATRTimeframe` | `H1` | Timeframe untuk perhitungan ATR |
| `InpMinATRMultiplier` | `0.5` | Ambang batas ATR minimum |
| `InpMaxATRMultiplier` | `5.0` | Ambang batas ATR maksimum |

### DYNAMIC ORDER DISTANCE (Jarak Order Dinamis)
| Parameter | Default | Keterangan |
|---|---|---|
| `InpDynamicDistance` | `true` | Gunakan jarak pending order dinamis berbasis ATR |
| `InpATRDistMultiplier` | `1.5` | Jarak = ATR × Pengali |
| `InpMinDynamicDist` | `80` | Jarak dinamis minimum (poin) |
| `InpMaxDynamicDist` | `500` | Jarak dinamis maksimum (poin) |

### ONE TRADE PER DAY (Satu Trade Per Hari)
| Parameter | Default | Keterangan |
|---|---|---|
| `InpOneTradePerDay` | `false` | Batasi EA ke jumlah trade maksimum per hari |
| `InpCountPendingAsTrade` | `false` | Hitung pending order sebagai trade harian |
| `InpMaxTradesPerDay` | `1` | Jumlah trade maksimum per hari |

### SLIPPAGE PROTECTION (Proteksi Slippage)
| Parameter | Default | Keterangan |
|---|---|---|
| `InpSlippageProtection` | `true` | Aktifkan deteksi dan pencatatan slippage |
| `InpMaxSlippagePoints` | `50` | Slippage maksimum yang dapat diterima (poin) |
| `InpCloseOnBadSlippage` | `false` | Tutup posisi otomatis jika slippage terlampaui |
| `InpLogSlippage` | `true` | Catat event slippage ke jurnal |

### BREAK EVEN (Titik Impas)
| Parameter | Default | Keterangan |
|---|---|---|
| `InpAutoBreakEven` | `true` | Aktifkan break even otomatis |
| `InpBE_TriggerPoints` | `100` | Pindahkan SL ke break even pada X poin profit |
| `InpBE_Offset` | `10` | Offset dari harga entry (poin) |

### TRAILING STOP
| Parameter | Default | Keterangan |
|---|---|---|
| `InpAutoTrailing` | `true` | Aktifkan trailing stop otomatis |
| `InpTrailingStart` | `150` | Mulai trailing pada X poin profit |
| `InpTrailingDistance` | `100` | Jarak trailing dari harga saat ini (poin) |
| `InpTrailingStep` | `50` | Pergerakan minimum sebelum memperbarui SL (poin) |

### DISPLAY (Tampilan)
| Parameter | Default | Keterangan |
|---|---|---|
| `InpShowPanel` | `true` | Tampilkan panel informasi di chart |
| `InpPanelX` | `20` | Posisi X panel (piksel) |
| `InpPanelY` | `50` | Posisi Y panel (piksel) |
| `InpEnableSounds` | `true` | Aktifkan notifikasi suara |
| `InpShowNewsLines` | `true` | Gambar garis vertikal di waktu rilis berita |

---

## 🚀 Cara Instalasi

1. **Unduh** file `M4DI_NewsTrader_Pro_v2.mq5`
2. Buka **MetaTrader 5**, lalu masuk ke `File → Open Data Folder`
3. Navigasi ke folder `MQL5 → Experts`
4. **Salin** file `.mq5` ke dalam folder tersebut
5. Kembali ke MT5, buka panel **Navigator** (`Ctrl+N`) dan temukan EA di bawah **Expert Advisors**
6. **Compile** EA dengan klik kanan lalu pilih *Compile*, atau buka di MetaEditor (`F4`) dan tekan `F7`
7. **Pasang** EA ke chart simbol yang ingin diperdagangkan
8. ✅ Pastikan **AutoTrading** aktif di MT5 (`Ctrl+E`)

> **Penting:** Pastikan MT5 memiliki akses ke Kalender Ekonomi. Masuk ke `Tools → Options → Charts` dan pastikan data kalender aktif.

---

## 📋 Persyaratan

- MetaTrader 5 (Build 2361 atau lebih baru direkomendasikan)
- Akun broker dengan dukungan MT5
- Data Kalender Ekonomi aktif di MT5
- Koneksi internet yang stabil selama rilis berita

---

## ⚠️ Peringatan Risiko

> **Trading forex dan derivatif mengandung risiko yang signifikan. Performa masa lalu bukan jaminan hasil di masa depan. EA ini disediakan hanya untuk tujuan edukasi dan informasi. Gunakan terlebih dahulu di akun demo dan uji semua pengaturan secara menyeluruh sebelum menggunakannya di akun live. Penulis tidak bertanggung jawab atas kerugian finansial yang timbul dari penggunaan perangkat lunak ini.**

---

## 👤 Penulis

**M4DI~UciH4**
- GitHub: [https://github.com/RizkyEvory](https://github.com/RizkyEvory)

---

## 📄 Lisensi

Proyek ini dilisensikan di bawah Lisensi MIT. Lihat file [LICENSE](LICENSE) untuk detailnya.
