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

## 2. Cek data registrasi domain

Cari `example.com` di layanan pencarian data registrasi ICANN. [Buka ICANN Lookup](https://lookup.icann.org/en)

Periksa registrar, status domain, dan tanggal pendaftaran atau kedaluwarsa jika tersedia. ICANN Lookup menampilkan data registrasi publik melalui RDAP (*Registration Data Access Protocol*). [FAQ ICANN Lookup](https://lookup.icann.org/en/faq)

## 3. Cek log Certificate Transparency

Cari `example.com` untuk melihat sertifikat TLS terkait yang tercatat di log publik Certificate Transparency (CT). [Buka crt.sh](https://crt.sh/)

Buka salah satu hasil untuk melihat nama domain yang tercantum, penerbit, dan masa berlaku sertifikat. Log CT juga dapat memuat sertifikat yang sudah kedaluwarsa. [Cara kerja Certificate Transparency](https://certificate.transparency.dev/howctworks/)
