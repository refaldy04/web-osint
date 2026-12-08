# Web OSINT

Panduan Open Source Intelligence (OSINT) untuk memeriksa informasi publik sebuah domain melalui DNS, data registrasi, dan log sertifikat TLS. Semua contoh memakai `example.com`.

## Persiapan

Gunakan terminal dengan `dig` untuk kueri DNS dan browser untuk membuka layanan pencarian. Jalankan `dig -v` untuk memeriksa apakah `dig` sudah tersedia.

| Sistem | Perintah instalasi | Referensi paket |
| --- | --- | --- |
| Debian atau Ubuntu | `sudo apt install bind9-dnsutils` | [Debian](https://packages.debian.org/trixie/bind9-dnsutils), [Ubuntu](https://packages.ubuntu.com/en/resolute/bind9-dnsutils) |
| macOS dengan Homebrew | `brew install bind` | [Homebrew](https://formulae.brew.sh/formula/bind) |

## 1. Cek record DNS

Ganti `example.com` dengan nama domain atau subdomain yang ingin diperiksa.

```bash
dig example.com A +short
dig example.com AAAA +short
dig example.com CNAME +short
dig example.com NS +short
dig example.com MX +short
```

| Record | Informasi yang ditampilkan |
| --- | --- |
| `A` | Alamat IPv4. |
| `AAAA` | Alamat IPv6. |
| `CNAME` | Nama tujuan dari sebuah alias DNS. |
| `NS` | Nameserver yang otoritatif untuk zona DNS. |
| `MX` | Server penerima email beserta prioritasnya. Angka yang lebih kecil diprioritaskan. |

Opsi `+short` meringkas hasil kueri. Jika hasilnya kosong, jalankan ulang kueri tanpa `+short` untuk melihat status respons DNS dan jumlah jawaban (`ANSWER`). [Manual `dig`](https://bind9.readthedocs.io/en/stable/manpages.html#dig-dns-lookup-utility)

Hasil MX `0 .` disebut *null MX* dan menandakan domain tersebut tidak menerima email. [RFC 7505](https://www.rfc-editor.org/rfc/rfc7505.html#section-3)

### Alur resolusi DNS

Saat menjalankan `dig example.com A +short`, `dig` mengirim kueri ke resolver DNS yang dikonfigurasi di sistem. Jika cache belum berisi jawaban maupun rujukan yang masih berlaku, recursive resolver memulai pencarian dari root.

```mermaid
sequenceDiagram
    participant Client as Klien (dig)
    participant Resolver as Recursive resolver
    participant Root as Root name server
    participant TLD as TLD name server (.com)
    participant Auth as Authoritative name server

    Client->>Resolver: Minta record A example.com
    Resolver->>Root: Cari delegasi .com
    Root-->>Resolver: Rujukan ke name server .com
    Resolver->>TLD: Cari delegasi example.com
    TLD-->>Resolver: Rujukan ke name server example.com
    Resolver->>Auth: Minta record A example.com
    Auth-->>Resolver: Record A example.com
    Resolver-->>Client: Alamat IPv4 example.com
```

Selama TTL (*Time to Live*) jawaban masih berlaku, resolver bisa mengembalikannya langsung dari cache. Jika hanya rujukannya yang tersimpan dan masih berlaku, resolver bisa melanjutkan pencarian dari name server yang dirujuk. [Algoritma resolver DNS di RFC 1034](https://www.rfc-editor.org/rfc/rfc1034.html#section-5.3.3)

## 2. Cek data registrasi domain

Cari `example.com` di layanan pencarian data registrasi ICANN. [Buka ICANN Lookup](https://lookup.icann.org/en)

Periksa registrar, status domain, dan tanggal pendaftaran atau kedaluwarsa jika tersedia. ICANN Lookup menampilkan data registrasi publik melalui RDAP (*Registration Data Access Protocol*). [FAQ ICANN Lookup](https://lookup.icann.org/en/faq)

## 3. Cek log Certificate Transparency

Cari `example.com` untuk melihat sertifikat TLS terkait yang tercatat di log publik Certificate Transparency (CT). [Buka crt.sh](https://crt.sh/)

Buka salah satu hasil untuk melihat nama domain yang tercantum, penerbit, dan masa berlaku sertifikat. Log CT juga dapat memuat sertifikat yang sudah kedaluwarsa. [Cara kerja Certificate Transparency](https://certificate.transparency.dev/howctworks/)
