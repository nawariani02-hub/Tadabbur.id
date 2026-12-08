#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""
ambil_kemenag.py: mengunduh ayat (Arab) + terjemah Indonesia Kemenag dan
menyimpannya menjadi SATU file: data/kemenag/quran.json (dipakai oleh index.html).

Cara pakai (Python 3, tanpa install apa pun):
    python ambil_kemenag.py             -> memakai salinan statis hasil unduhan Kemenag (disarankan, tidak membebani server Kemenag)
    python ambil_kemenag.py --kemenag   -> langsung ke quran.kemenag.go.id (endpoint tidak resmi; bisa berubah/diblokir)

Jika gagal membaca format data, skrip mencetak contoh isi data mentah. Kirim cuplikan itu
agar skrip bisa disesuaikan.
"""
import json, os, re, sys, time, urllib.request, urllib.error

MIRROR  = "https://raw.githubusercontent.com/nyancodeid/quran-api-go/master/dist"
KEMENAG = "https://quran.kemenag.go.id/api/v1"
OUT_DIR = os.path.join("data", "kemenag")
OUT     = os.path.join(OUT_DIR, "quran.json")

# jumlah ayat 114 surah (total harus 6236)
JUMLAH = [7,286,200,176,120,165,206,75,129,109,123,111,43,52,99,128,111,110,98,135,
          112,78,118,64,77,227,93,88,69,60,34,30,73,54,45,83,182,88,75,85,
          54,53,89,59,37,35,38,29,18,45,60,49,62,55,78,96,29,22,24,13,
          14,11,11,18,12,12,30,52,52,44,28,28,20,56,40,31,50,40,46,42,
          29,19,36,25,22,17,19,26,30,20,15,21,11,8,8,19,5,8,8,11,
          11,8,3,9,5,4,7,3,6,3,5,4,5,6]
assert len(JUMLAH) == 114 and sum(JUMLAH) == 6236

AR = re.compile(r"[\u0600-\u06FF]")


def get(url):
    req = urllib.request.Request(url, headers={
        "User-Agent": "Mozilla/5.0 (proyek pribadi Tadabbur; unduh sekali)",
        "Accept": "application/json"})
    with urllib.request.urlopen(req, timeout=40) as r:
        return json.loads(r.read().decode("utf-8"))


def arab_ratio(s):
    letters = [c for c in s if c.isalpha()]
    if not letters:
        return 0.0
    return sum(1 for c in letters if AR.match(c)) / len(letters)


def has_arab_fields(d):
    return any(isinstance(v, str) and arab_ratio(v) > 0.6 for v in d.values())


def find_ayat(obj):
    """Cari daftar ayat: list of dict yang punya field berisi teks Arab. Utamakan yang paling dangkal."""
    found = []
    def walk(x, depth):
        if isinstance(x, list):
            if x and all(isinstance(i, dict) for i in x) and has_arab_fields(x[0]):
                found.append((depth, -len(x), x))
            for i in x:
                walk(i, depth + 1)
        elif isinstance(x, dict):
            for v in x.values():
                walk(v, depth + 1)
    walk(obj, 0)
    if not found:
        return None
    found.sort(key=lambda t: (t[0], t[1]))
    return found[0][2]


ARAB_KEYS = ["arab", "arabic", "ar", "teks_arab", "arabic_text", "text_ar", "ayat_arab", "text"]
TRANS_KEYS = ["translation", "terjemah", "terjemahan", "translate", "text_id", "indonesia", "id_translation"]
BANNED = ("latin", "translit", "tafsir", "footnote", "audio", "image", "juz", "page", "halaman", "catatan", "note", "text_en", "english")


def pick_arab(d):
    for k in ARAB_KEYS:
        v = d.get(k)
        if isinstance(v, str) and arab_ratio(v) > 0.6:
            return v.strip()
    cands = [v for v in d.values() if isinstance(v, str) and arab_ratio(v) > 0.6]
    return max(cands, key=len).strip() if cands else None


def pick_trans(d):
    for k in TRANS_KEYS:
        v = d.get(k)
        if isinstance(v, str) and arab_ratio(v) < 0.1 and len(v) > 5:
            return v.strip()
    for k, v in d.items():
        if isinstance(v, str) and arab_ratio(v) < 0.1 and len(v) > 15 and not any(b in k.lower() for b in BANNED):
            return v.strip()
    return None


def ayat_numbers(lst):
    keys = ["ayat", "aya", "ayah", "verse", "verse_number", "nomor", "number", "numberInSurah"]
    for k in keys:
        try:
            nums = [int(x.get(k)) for x in lst]
        except (TypeError, ValueError):
            continue
        if nums == list(range(1, len(lst) + 1)):
            return nums
    return list(range(1, len(lst) + 1))


def meta_from(d):
    """Ambil nama surah dari sebuah dict (jika ada). Semua field opsional."""
    if not isinstance(d, dict):
        return {}
    def s(keys):
        for k in keys:
            v = d.get(k)
            if isinstance(v, str) and v.strip() and arab_ratio(v) < 0.1:
                return v.strip()
        return ""
    arab = ""
    for k, v in d.items():
        if isinstance(v, str) and 0 < len(v) < 40 and arab_ratio(v) > 0.8:
            arab = v.strip()
            break
    tempat_raw = s(["tempat_turun", "revelation", "type", "turun", "place", "revelation_type"]).lower()
    tempat = "Makkiyah" if "mak" in tempat_raw else ("Madaniyah" if ("madi" in tempat_raw or "med" in tempat_raw) else "")
    return {
        "latin": s(["nama_latin", "name_latin", "latin", "transliteration", "surah_name_latin", "name", "nama"]),
        "arab": arab,
        "arti": s(["arti", "translation", "terjemah", "name_translation", "meaning"]),
        "tempat": tempat,
    }


def list_items(raw):
    if isinstance(raw, list):
        return raw
    if isinstance(raw, dict):
        for v in raw.values():
            if isinstance(v, list) and len(v) >= 100:
                return v
    return []


def contoh(raw):
    print("---- contoh data mentah (kirim ini jika gagal) ----")
    print(json.dumps(raw, ensure_ascii=False)[:700])
    print("----------------------------------------------------")


def main():
    pakai_kemenag = "--kemenag" in sys.argv
    jeda = 1.5 if pakai_kemenag else 0.2
    os.makedirs(OUT_DIR, exist_ok=True)

    # 1) daftar surah (nama). Jika gagal, tetap lanjut tanpa nama.
    metas = []
    try:
        url = f"{KEMENAG}/surat/0/114/0" if pakai_kemenag else f"{MIRROR}/surah.json"
        raw = get(url)
        metas = [meta_from(x) for x in list_items(raw)]
        print(f"Daftar surah: {len(metas)} item")
    except Exception as e:
        print("Peringatan: daftar surah gagal dimuat (nama surah akan kosong):", e)

    surah_out, gagal = [], 0
    for n in range(1, 115):
        try:
            if pakai_kemenag:
                raw = get(f"{KEMENAG}/ayatweb/{n}/0/0/{JUMLAH[n-1]}")
            else:
                raw = get(f"{MIRROR}/surah/{n}.json")
            lst = find_ayat(raw)
            if not lst:
                raise ValueError("daftar ayat tidak ditemukan")
            nums = ayat_numbers(lst)
            ayat = []
            for no, d in zip(nums, lst):
                ar, tr = pick_arab(d), pick_trans(d)
                if not ar or not tr:
                    raise ValueError(f"ayat {no}: teks Arab/terjemah tidak terbaca (field: {list(d.keys())})")
                ayat.append({"no": no, "arab": ar, "terjemah": tr})
            m = metas[n - 1] if n - 1 < len(metas) else {}
            if not m.get("latin") and isinstance(raw, dict):
                m = {**meta_from(raw), **{k: v for k, v in m.items() if v}}
            status = "OK " if len(ayat) == JUMLAH[n - 1] else "!! jumlah ayat beda (harusnya %d)" % JUMLAH[n - 1]
            print(f"{status} surah {n}: {len(ayat)} ayat")
            surah_out.append({"nomor": n, "latin": m.get("latin", ""), "arab": m.get("arab", ""),
                              "arti": m.get("arti", ""), "tempat": m.get("tempat", ""),
                              "jumlah": len(ayat), "ayat": ayat})
        except Exception as e:
            gagal += 1
            print(f"GAGAL surah {n}: {e}")
            if gagal == 1:
                try:
                    contoh(raw)
                except Exception:
                    pass
            if gagal >= 3:
                print("Terlalu banyak kegagalan; berhenti. Kirim contoh data mentah di atas.")
                sys.exit(1)
        time.sleep(jeda)

    total = sum(len(s["ayat"]) for s in surah_out)
    with open(OUT, "w", encoding="utf-8") as f:
        json.dump({"sumber": "Kementerian Agama RI (quran.kemenag.go.id)", "surah": surah_out},
                  f, ensure_ascii=False, separators=(",", ":"))
    print(f"\nSelesai: {len(surah_out)} surah, {total} ayat -> {OUT}")
    if total != 6236 or len(surah_out) != 114:
        print("PERINGATAN: jumlah tidak sesuai (114 surah / 6236 ayat). Periksa baris '!!' atau 'GAGAL' di atas.")


if __name__ == "__main__":
    main()
