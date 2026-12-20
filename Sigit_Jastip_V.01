#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""
HitungBiayaJastipFinal
----------------------
Program CLI untuk menghitung biaya final (rupiah) pesanan jastip dari Jepang
ke Indonesia. Nama variabel mengikuti lembar jawaban UTS Dasar Pemrograman.

Cara pakai:
    python jastip.py            # mode interaktif (input barang satu per satu)
    python jastip.py --demo 1   # jalankan Skenario 1, 2, atau 3 dari soal
    python jastip.py --uji      # uji otomatis ketiga skenario
"""
import argparse
import sys
from dataclasses import dataclass, field
from decimal import Decimal, InvalidOperation

# ---------------------------------------------------------------- KONSTANTA
rate = Decimal("110")            # rupiah per yen
tarifbagasi = Decimal("1300")    # yen per kg
FEE_PILIHAN_SENDIRI = Decimal("0.2")   # pelanggan menentukan sendiri (20%)
FEE_PILIHAN_JASTIP = Decimal("0.3")    # diserahkan ke jastip (30%)
PENGALI_VOLUME = 2                     # berat x2 untuk barang bervolume besar
BERAT_MINIMUM = Decimal("1")           # minimum berat bagasi (kg)


# ---------------------------------------------------------------- DATA
@dataclass
class Barang:
    nama: str
    hargabarang: Decimal        # harga satuan (yen)
    jumlahbarang: int           # quantity
    pilihanSendiri: bool        # True = pelanggan menentukan sendiri
    beratbarang: Decimal        # berat satuan (kg)
    volumeBesar: bool           # True = bervolume besar


@dataclass
class RincianBarang:
    nama: str
    jumlahbarang: int
    multiplier_harga: Decimal
    costjastip: Decimal         # yen
    beratbarang: Decimal        # kg, sudah dikali pengali dan jumlah


@dataclass
class Hasil:
    rincian: list = field(default_factory=list)
    totalcostjastip: Decimal = Decimal(0)
    totalberat: Decimal = Decimal(0)
    beratbagasi: Decimal = Decimal(0)
    biayabagasi: Decimal = Decimal(0)
    totalbiayayen: Decimal = Decimal(0)
    biayajastipfinal: Decimal = Decimal(0)


# ---------------------------------------------------------------- ALGORITMA
def hitung_biaya_jastip_final(daftar_barang):
    """Inti algoritma HitungBiayaJastipFinal (sama dengan pseudocode)."""
    if not daftar_barang:
        raise ValueError("Daftar belanja kosong.")

    hasil = Hasil()
    totalcostjastip = Decimal(0)
    totalberat = Decimal(0)

    for b in daftar_barang:                      # satu iterasi = satu barang
        # fee jastip
        if b.pilihanSendiri:
            multiplier_harga = FEE_PILIHAN_SENDIRI
        else:
            multiplier_harga = FEE_PILIHAN_JASTIP
        feejastip = b.hargabarang * multiplier_harga
        costjastip = (b.hargabarang + feejastip) * b.jumlahbarang

        # berat barang
        beratbarang = b.beratbarang
        if b.volumeBesar:
            beratbarang = beratbarang * PENGALI_VOLUME
        beratbarang = beratbarang * b.jumlahbarang

        # akumulasi
        totalcostjastip += costjastip
        totalberat += beratbarang
        hasil.rincian.append(RincianBarang(
            b.nama, b.jumlahbarang, multiplier_harga, costjastip, beratbarang))

    # daftar belanja habis: tentukan berat bagasi (minimum 1 kg)
    if totalberat > BERAT_MINIMUM:
        beratbagasi = totalberat
    else:
        beratbagasi = BERAT_MINIMUM

    biayabagasi = beratbagasi * tarifbagasi
    totalbiayayen = totalcostjastip + biayabagasi
    biayajastipfinal = totalbiayayen * rate

    hasil.totalcostjastip = totalcostjastip
    hasil.totalberat = totalberat
    hasil.beratbagasi = beratbagasi
    hasil.biayabagasi = biayabagasi
    hasil.totalbiayayen = totalbiayayen
    hasil.biayajastipfinal = biayajastipfinal
    return hasil


# ---------------------------------------------------------------- FORMAT
def format_angka(x):
    """Format Indonesia: titik ribuan, koma desimal (2 digit bila ada pecahan)."""
    bulat = x == x.to_integral_value()
    teks = format(x, ",.0f") if bulat else format(x, ",.2f")
    return teks.replace(",", "#").replace(".", ",").replace("#", ".")


def format_berat(x):
    """Berat dalam kg, tanpa nol berlebih (misal 0,325 atau 2,085)."""
    return format(x.normalize(), "f").replace(".", ",")


def tampilkan_hasil(h):
    garis = "-" * 72
    print("\n" + "=" * 72)
    print("RINCIAN PER BARANG".center(72))
    print("=" * 72)
    print(f"{'No':<3} {'Barang':<20} {'Jml':>4} {'Fee':>5} "
          f"{'Cost jastip (yen)':>19} {'Berat (kg)':>12}")
    print(garis)
    for i, r in enumerate(h.rincian, start=1):
        fee = f"{int(r.multiplier_harga * 100)}%"
        print(f"{i:<3} {r.nama[:20]:<20} {r.jumlahbarang:>4} {fee:>5} "
              f"{format_angka(r.costjastip):>19} {format_berat(r.beratbarang):>12}")
    print(garis)

    catatan = ""
    if h.totalberat <= BERAT_MINIMUM:
        catatan = f"  (dibulatkan dari {format_berat(h.totalberat)} kg)"

    def baris(label, nilai):
        print(f"{label:<29}: {nilai}")

    baris("Total Berat", f"{format_berat(h.totalberat)} kg")
    baris("Berat Bagasi", f"{format_berat(h.beratbagasi)} kg{catatan}")
    print()
    print("HASIL PERHITUNGAN".center(72))
    print(garis)
    baris("Total Cost Jastip", f"{format_angka(h.totalcostjastip):>14} yen")
    baris("Biaya Bagasi", f"{format_angka(h.biayabagasi):>14} yen")
    baris("Total Biaya (Yen)", f"{format_angka(h.totalbiayayen):>14} yen")
    baris("Biaya Jastip Final (Rupiah)",
          f"Rp{format_angka(h.biayajastipfinal):>12}   (kurs Rp{format_angka(rate)}/yen)")
    print("=" * 72)


# ---------------------------------------------------------------- INPUT
def baca_desimal(prompt):
    while True:
        teks = input(prompt).strip().replace(",", ".")
        try:
            nilai = Decimal(teks)
        except InvalidOperation:
            print("  ! Masukkan angka yang valid.")
            continue
        if not nilai.is_finite() or nilai <= 0:
            print("  ! Nilai harus lebih besar dari 0.")
            continue
        return nilai


def baca_bulat(prompt):
    while True:
        teks = input(prompt).strip()
        if teks.isdigit() and int(teks) > 0:
            return int(teks)
        print("  ! Masukkan bilangan bulat lebih besar dari 0.")


def baca_ya_tidak(prompt):
    while True:
        jawab = input(prompt + " (y/t): ").strip().lower()
        if jawab in ("y", "ya", "yes"):
            return True
        if jawab in ("t", "tidak", "n", "no"):
            return False
        print("  ! Jawab dengan y (ya) atau t (tidak).")


def baca_satu_barang(nomor):
    print(f"\nBarang ke-{nomor}")
    nama = input("  Nama barang                 : ").strip() or f"barang_{nomor}"
    hargabarang = baca_desimal("  Harga satuan (yen)          : ")
    jumlahbarang = baca_bulat("  Jumlah barang               : ")
    pilihanSendiri = baca_ya_tidak(
        "  Barang & tempat beli ditentukan pelanggan sendiri?")
    gram = baca_desimal("  Berat satuan (gram)         : ")
    volumeBesar = baca_ya_tidak("  Bervolume besar (sepatu, tas, dll)?")
    return Barang(nama, hargabarang, jumlahbarang, pilihanSendiri,
                  gram / Decimal(1000), volumeBesar)


def kumpulkan_barang():
    daftar = []
    while True:                                  # ADA -> kembali ke input data
        daftar.append(baca_satu_barang(len(daftar) + 1))
        if not baca_ya_tidak("\nMasih ada barang dalam daftar belanja?"):
            break                                # DAFTAR HABIS
    return daftar


# ---------------------------------------------------------------- SKENARIO
def skenario(nomor):
    D = Decimal
    data = {
        1: [Barang("hoodie_navy", D(2990), 1, True, D("0.325"), False),
            Barang("sepatu_cloudsurfer", D(20900), 1, True, D("0.6"), True),
            Barang("raket_head", D(4980), 1, True, D("0.28"), True)],
        2: [Barang("alfort_minichoco", D(149), 12, True, D("0.08"), False),
            Barang("legato_clutch", D(3190), 1, True, D("0.45"), False),
            Barang("lunchbox_black", D(110), 1, False, D("0.1"), False)],
        3: [Barang("biore_UV", D(1209), 2, False, D("0.05"), False),
            Barang("tsujiri_matcha", D(1018), 3, False, D("0.19"), False)],
    }
    return data[nomor]


HASIL_SOAL = {1: Decimal(4108995), 2: Decimal(888756), 3: Decimal(925496)}


def uji():
    gagal = 0
    for n, harapan in HASIL_SOAL.items():
        hasil = hitung_biaya_jastip_final(skenario(n)).biayajastipfinal
        ok = hasil == harapan
        gagal += not ok
        print(f"Skenario {n}: Rp{format_angka(hasil)} "
              f"(soal: Rp{format_angka(harapan)}) -> {'OK' if ok else 'BEDA'}")
    return gagal


# ---------------------------------------------------------------- MAIN
def main():
    parser = argparse.ArgumentParser(description="HitungBiayaJastipFinal")
    parser.add_argument("--demo", type=int, choices=(1, 2, 3),
                        help="jalankan skenario 1, 2, atau 3 dari soal")
    parser.add_argument("--uji", action="store_true",
                        help="uji otomatis ketiga skenario")
    args = parser.parse_args()

    if args.uji:
        sys.exit(1 if uji() else 0)
    if args.demo:
        tampilkan_hasil(hitung_biaya_jastip_final(skenario(args.demo)))
        return

    print("=" * 72)
    print("HITUNG BIAYA JASTIP FINAL (Jepang -> Indonesia)".center(72))
    print("by Sigit Andi Satria".center(72))
    print(f"Kurs Rp{format_angka(rate)}/yen | Tarif bagasi "
          f"{format_angka(tarifbagasi)} yen/kg".center(72))
    print("=" * 72)
    try:
        daftar = kumpulkan_barang()
    except (EOFError, KeyboardInterrupt):
        print("\nDibatalkan.")
        return
    tampilkan_hasil(hitung_biaya_jastip_final(daftar))


if __name__ == "__main__":
    main()
