import streamlit as st

# ================================================================
# KONFIGURASI HALAMAN
# ================================================================
st.set_page_config(
    page_title="ChemAKA - Aplikasi Analisis Kimia",
    page_icon="🧪",
    layout="wide",
    initial_sidebar_state="expanded"
)

# ================================================================
# BAB V  ── STRUKTUR DATA (Dictionary & List)
# Database senyawa kimia tersimpan dalam dictionary bersarang
# ================================================================
DATABASE_SENYAWA = {
    "HCl":      {"nama": "Asam Klorida",       "BM": 36.46,  "jenis": "Asam Kuat",  "valensi": 1},
    "NaOH":     {"nama": "Natrium Hidroksida",  "BM": 40.00,  "jenis": "Basa Kuat",  "valensi": 1},
    "H2SO4":    {"nama": "Asam Sulfat",          "BM": 98.08,  "jenis": "Asam Kuat",  "valensi": 2},
    "Na2CO3":   {"nama": "Natrium Karbonat",     "BM": 105.99, "jenis": "Basa Lemah", "valensi": 2},
    "CH3COOH":  {"nama": "Asam Asetat",          "BM": 60.05,  "jenis": "Asam Lemah", "valensi": 1},
    "KMnO4":    {"nama": "Kalium Permanganat",   "BM": 158.03, "jenis": "Oksidator",  "valensi": 5},
    "Na2S2O3":  {"nama": "Natrium Tiosulfat",    "BM": 248.19, "jenis": "Reduktor",   "valensi": 2},
    "H2C2O4":   {"nama": "Asam Oksalat",         "BM": 126.07, "jenis": "Asam Lemah", "valensi": 2},
    "AgNO3":    {"nama": "Perak Nitrat",          "BM": 169.87, "jenis": "Garam",      "valensi": 1},
    "EDTA":     {"nama": "Asam Etilendiamintetrasetat", "BM": 292.24, "jenis": "Kelat", "valensi": 4},
}

# ================================================================
# BAB VI ── PEMBUATAN FUNGSI (def ... return)
# ================================================================

def hitung_pengenceran_M2(M1: float, V1: float, V2: float) -> float:
    """Menghitung konsentrasi akhir: M2 = (M1 × V1) / V2"""
    return (M1 * V1) / V2


def hitung_pengenceran_V2(M1: float, V1: float, M2: float) -> float:
    """Menghitung volume akhir: V2 = (M1 × V1) / M2"""
    return (M1 * V1) / M2


def hitung_konsentrasi_analit(V_titran_mL: float, C_titran: float,
                               V_sampel_mL: float, stoiki: float) -> float:
    """
    Menghitung konsentrasi analit dari data titrasi.
    C_analit = (C_titran × V_titran × stoiki) / V_sampel
    Semua volume dalam mL; hasilnya dalam mol/L.
    """
    return (C_titran * V_titran_mL * stoiki) / V_sampel_mL


def hitung_statistik(data: list) -> dict:
    """Menghitung rata-rata, nilai min, dan nilai maks dari list data."""
    n     = len(data)                          # fungsi bawaan len()
    total = sum(data)                          # fungsi bawaan sum()
    rata  = total / n
    return {"rata_rata": rata, "minimum": min(data), "maksimum": max(data), "n": n}


def cek_status_qc(nilai: float, batas_bawah: float, batas_atas: float) -> tuple:
    """
    BAB III ── Kondisional if...elif...else
    Mengembalikan (label_status, tipe_warna).
    """
    if nilai < batas_bawah:
        return "❌ DI BAWAH BATAS", "error"
    elif nilai > batas_atas:
        return "❌ DI ATAS BATAS", "error"
    else:
        return "✅ MEMENUHI SPESIFIKASI", "success"


def konversi_satuan_konsentrasi(nilai: float, satuan_asal: str, BM: float) -> dict:
    """
    Konversi antar satuan konsentrasi: mol/L ↔ g/L ↔ mg/L.
    Menggunakan if...elif (Bab III).
    """
    hasil = {}
    if satuan_asal == "mol/L":
        hasil["mol/L"] = nilai
        hasil["g/L"]   = nilai * BM
        hasil["mg/L"]  = nilai * BM * 1000
    elif satuan_asal == "g/L":
        hasil["g/L"]   = nilai
        hasil["mol/L"] = nilai / BM
        hasil["mg/L"]  = nilai * 1000
    elif satuan_asal == "mg/L":
        hasil["mg/L"]  = nilai
        hasil["g/L"]   = nilai / 1000
        hasil["mol/L"] = nilai / (BM * 1000)
    return hasil


# ================================================================
# CUSTOM CSS – tampilan profesional
# ================================================================
st.markdown("""
<style>
    [data-testid="stAppViewContainer"] { background: #f4f7fb; }
    [data-testid="stSidebar"]          { background: #1a2744; }
    [data-testid="stSidebar"] *        { color: #e8edf5 !important; }
    .stRadio > label                   { color: #c5cfe6 !important; }
    .metric-card {
        background: white; border-radius: 12px;
        padding: 16px 20px; margin: 6px 0;
        box-shadow: 0 2px 8px rgba(0,0,0,.07);
        border-left: 4px solid #2563eb;
    }
    .result-box {
        background: #e8f4fd; border-radius: 10px;
        padding: 14px 18px; margin: 10px 0;
        border: 1px solid #93c5fd;
    }
    h1 { color: #1a2744; }
    h2, h3 { color: #1e40af; }
</style>
""", unsafe_allow_html=True)


# ================================================================
# SIDEBAR – navigasi
# ================================================================
with st.sidebar:
    st.markdown("## 🧪 **ChemAKA**")
    st.caption("Aplikasi Analisis Kimia\nPoliteknik AKA Bogor · 2026")
    st.divider()
    menu = st.radio(
        "Pilih Fitur:",
        options=[
            "🏠  Beranda",
            "💧  Kalkulator Pengenceran",
            "🔬  Kalkulator Titrasi",
            "✅  Pemeriksa QC Sampel",
            "🔄  Konversi Konsentrasi",
            "📋  Database Senyawa",
        ]
    )
    st.divider()
    st.caption("Kelas 1B – Analisis Kimia")


# ================================================================
# HALAMAN: BERANDA
# ================================================================
if menu == "🏠  Beranda":
    st.title("🧪 ChemAKA")
    st.subheader("Aplikasi Analisis Kimia — Politeknik AKA Bogor")
    st.write("")

    col1, col2, col3, col4 = st.columns(4)
    col1.metric("💧 Fitur Pengenceran", "M₁V₁ = M₂V₂")
    col2.metric("🔬 Fitur Titrasi",     "Asam-Basa")
    col3.metric("✅ Fitur QC",          "Multi-sampel")
    col4.metric("📋 Database",          f"{len(DATABASE_SENYAWA)} senyawa")

    st.divider()
    st.markdown("""
    ### Tentang Aplikasi
    **ChemAKA** adalah aplikasi web berbasis Python–Streamlit yang dikembangkan sebagai
    project akhir mata kuliah **Logika dan Pemrograman Komputer** Politeknik AKA Bogor.

    Aplikasi ini menggabungkan konsep pemrograman dari **Bab II–VI** modul kuliah:

    | Bab | Konsep | Implementasi |
    |-----|--------|--------------|
    | Bab II  | Tipe data & variabel | Semua perhitungan numerik (float, int) |
    | Bab III | Kondisional if/elif/else | Pemeriksa status QC & konversi satuan |
    | Bab IV  | Perulangan for/while | Pemrosesan data titrasi pengulangan |
    | Bab V   | Struktur data (dict, list) | Database senyawa, penyimpanan hasil |
    | Bab VI  | Fungsi (def...return) | Semua kalkulasi dikemas sebagai fungsi |
    """)


# ================================================================
# HALAMAN: KALKULATOR PENGENCERAN
# ================================================================
elif menu == "💧  Kalkulator Pengenceran":
    st.header("💧 Kalkulator Pengenceran Larutan")
    st.write("Rumus dasar: **M₁ × V₁ = M₂ × V₂**")
    st.divider()

    cari_apa = st.segmented_control(
        "Nilai yang dicari:",
        options=["M₂ (konsentrasi akhir)", "V₂ (volume akhir)"],
        default="M₂ (konsentrasi akhir)"
    )

    col1, col2 = st.columns(2)
    with col1:
        st.subheader("Larutan Awal (Pekat)")
        M1 = st.number_input("M₁ — Konsentrasi awal (mol/L)", min_value=0.0001,
                              value=1.0, step=0.1, format="%.4f")
        V1 = st.number_input("V₁ — Volume awal (mL)", min_value=0.01,
                              value=10.0, step=1.0)

    with col2:
        st.subheader("Larutan Akhir (Encer)")
        if cari_apa == "M₂ (konsentrasi akhir)":
            V2 = st.number_input("V₂ — Volume akhir (mL)", min_value=0.01,
                                  value=100.0, step=1.0)
        else:
            M2_input = st.number_input("M₂ — Konsentrasi akhir (mol/L)", min_value=0.0001,
                                        value=0.1, step=0.001, format="%.4f")

    if st.button("⚡ Hitung", type="primary"):
        if cari_apa == "M₂ (konsentrasi akhir)":
            hasil = hitung_pengenceran_M2(M1, V1, V2)       # memanggil fungsi (Bab VI)
            st.success(f"**M₂ = {hasil:.6f} mol/L** ({hasil:.4e} mol/L)")
            st.info(f"📌 Cara pembuatan: Ambil **{V1:.2f} mL** larutan {M1:.4f} M, "
                    f"lalu tambahkan aquades hingga volume total **{V2:.2f} mL**.")
        else:
            hasil = hitung_pengenceran_V2(M1, V1, M2_input)
            st.success(f"**V₂ = {hasil:.4f} mL**")
            st.info(f"📌 Cara pembuatan: Ambil **{V1:.2f} mL** larutan {M1:.4f} M, "
                    f"lalu tambahkan aquades hingga volume total **{hasil:.2f} mL**.")


# ================================================================
# HALAMAN: KALKULATOR TITRASI
# ================================================================
elif menu == "🔬  Kalkulator Titrasi":
    st.header("🔬 Kalkulator Titrasi Asam-Basa")
    st.divider()

    col1, col2 = st.columns(2)
    with col1:
        st.subheader("Data Titran")
        pilih_titran = st.selectbox("Pilih titran:", list(DATABASE_SENYAWA.keys()))
        C_titran = st.number_input("Konsentrasi titran (mol/L)", min_value=0.0001,
                                    value=0.1, step=0.001, format="%.4f")
        V_sampel = st.number_input("Volume sampel (mL)", min_value=0.1,
                                    value=25.0, step=1.0)
        stoiki   = st.number_input("Faktor stoikiometri titran:analit",
                                    min_value=0.1, value=1.0, step=0.5,
                                    help="Contoh: H₂SO₄ + 2 NaOH → faktor = 2")

    with col2:
        st.subheader("Data Volume Titrasi")
        n_ulang = st.number_input("Jumlah pengulangan", min_value=1, max_value=6, value=3)

        # BAB IV – Perulangan for untuk membuat input dinamis
        volumes = []
        for i in range(n_ulang):       # for loop (Bab IV)
            v = st.number_input(f"Volume titran pengulangan ke-{i+1} (mL)",
                                 min_value=0.0, value=12.50,
                                 step=0.01, format="%.2f", key=f"vol_{i}")
            volumes.append(v)          # list.append() (Bab V)

    if st.button("⚡ Hitung Konsentrasi Analit", type="primary"):
        st.subheader("Hasil Perhitungan")
        hasil_list = []                          # list kosong (Bab V)

        # BAB IV – for loop memproses setiap pengulangan
        for i, vol in enumerate(volumes):
            C_analit = hitung_konsentrasi_analit(vol, C_titran, V_sampel, stoiki)
            hasil_list.append(C_analit)
            st.write(f"Pengulangan {i+1}: V = **{vol:.2f} mL** → "
                     f"C analit = **{C_analit:.4f} mol/L**")

        st.divider()
        statistik = hitung_statistik(hasil_list)  # memanggil fungsi (Bab VI)
        c1, c2, c3 = st.columns(3)
        c1.metric("Rata-rata",  f"{statistik['rata_rata']:.4f} mol/L")
        c2.metric("Minimum",    f"{statistik['minimum']:.4f} mol/L")
        c3.metric("Maksimum",   f"{statistik['maksimum']:.4f} mol/L")

        BM_titran = DATABASE_SENYAWA[pilih_titran]["BM"]
        st.info(f"Dalam satuan g/L: **{statistik['rata_rata'] * BM_titran:.4f} g/L**")


# ================================================================
# HALAMAN: PEMERIKSA QC
# ================================================================
elif menu == "✅  Pemeriksa QC Sampel":
    st.header("✅ Pemeriksa Kualitas Sampel (QC)")
    st.write("Bandingkan hasil analisis dengan batas spesifikasi yang ditetapkan.")
    st.divider()

    col1, col2 = st.columns([1, 1])
    with col1:
        st.subheader("Spesifikasi")
        parameter    = st.text_input("Nama parameter", value="Kadar NaOH")
        satuan_param = st.text_input("Satuan", value="%")
        batas_bawah  = st.number_input("Batas bawah (Lower Spec Limit)", value=98.0, step=0.1)
        batas_atas   = st.number_input("Batas atas (Upper Spec Limit)",  value=102.0, step=0.1)

    with col2:
        st.subheader("Data Sampel")
        n_sampel = st.number_input("Jumlah sampel", min_value=1, max_value=10, value=5)

        nilai_sampel = []                        # list (Bab V)
        for i in range(n_sampel):               # for loop (Bab IV)
            val = st.number_input(
                f"Sampel {i+1} ({satuan_param})",
                value=100.0, step=0.01, format="%.2f", key=f"qc_{i}"
            )
            nilai_sampel.append(val)

    if st.button("⚡ Periksa Semua Sampel", type="primary"):
        st.subheader(f"Hasil Pemeriksaan: {parameter}")
        st.write(f"Spesifikasi: **{batas_bawah:.2f} – {batas_atas:.2f} {satuan_param}**")
        st.divider()

        lulus = 0
        gagal = 0

        # BAB IV + III – for loop + if/elif di dalam fungsi cek_status_qc
        for i, nilai in enumerate(nilai_sampel):
            status, tipe = cek_status_qc(nilai, batas_bawah, batas_atas)  # fungsi (Bab VI)
            if tipe == "success":          # if/else (Bab III)
                st.success(f"Sampel {i+1}: **{nilai:.2f} {satuan_param}** → {status}")
                lulus += 1
            else:
                st.error(f"Sampel {i+1}: **{nilai:.2f} {satuan_param}** → {status}")
                gagal += 1

        st.divider()
        c1, c2, c3 = st.columns(3)
        c1.metric("✅ Lulus",          lulus)
        c2.metric("❌ Tidak Lulus",    gagal)
        c3.metric("📊 % Kelulusan",    f"{lulus/n_sampel*100:.1f}%")

        # BAB III – kondisional untuk kesimpulan keseluruhan
        if gagal == 0:
            st.success("🎉 Semua sampel memenuhi spesifikasi. Lot DITERIMA.")
        elif lulus == 0:
            st.error("🚫 Semua sampel gagal. Lot DITOLAK.")
        else:
            st.warning(f"⚠️ {gagal} sampel tidak memenuhi spesifikasi. Perlu investigasi lebih lanjut.")


# ================================================================
# HALAMAN: KONVERSI KONSENTRASI
# ================================================================
elif menu == "🔄  Konversi Konsentrasi":
    st.header("🔄 Konversi Satuan Konsentrasi")
    st.write("Konversi antar satuan: mol/L ↔ g/L ↔ mg/L")
    st.divider()

    col1, col2 = st.columns(2)
    with col1:
        pilih_senyawa = st.selectbox("Pilih senyawa:", list(DATABASE_SENYAWA.keys()))
        BM = DATABASE_SENYAWA[pilih_senyawa]["BM"]
        st.info(f"BM {pilih_senyawa} = **{BM} g/mol**")

    with col2:
        nilai_input  = st.number_input("Nilai konsentrasi", min_value=0.0,
                                        value=1.0, format="%.6f")
        satuan_input = st.selectbox("Satuan asal:", ["mol/L", "g/L", "mg/L"])

    if st.button("⚡ Konversi", type="primary"):
        hasil = konversi_satuan_konsentrasi(nilai_input, satuan_input, BM)  # fungsi (Bab VI)
        st.subheader("Hasil Konversi")
        c1, c2, c3 = st.columns(3)
        c1.metric("mol/L (Molaritas)",  f"{hasil['mol/L']:.6f}")
        c2.metric("g/L",                f"{hasil['g/L']:.4f}")
        c3.metric("mg/L (ppm)",         f"{hasil['mg/L']:.2f}")


# ================================================================
# HALAMAN: DATABASE SENYAWA
# ================================================================
elif menu == "📋  Database Senyawa":
    st.header("📋 Database Senyawa Kimia")
    st.write("Data tersimpan dalam **dictionary bersarang** (Bab V – Struktur Data)")
    st.divider()

    cari = st.text_input("🔍 Cari senyawa (ketik rumus kimia):",
                          placeholder="Contoh: HCl, NaOH, KMnO4 …")

    if cari:
        cari_key = cari.strip()
        # BAB III – if/else untuk pengecekan kunci dictionary
        if cari_key in DATABASE_SENYAWA:
            data = DATABASE_SENYAWA[cari_key]
            st.success(f"✅ **{cari_key}** ditemukan dalam database")
            c1, c2, c3, c4 = st.columns(4)
            c1.metric("Nama",           data["nama"])
            c2.metric("Berat Molekul",  f"{data['BM']} g/mol")
            c3.metric("Jenis",          data["jenis"])
            c4.metric("Valensi",        data["valensi"])
        else:
            st.warning(f"⚠️ Senyawa **'{cari}'** tidak ditemukan dalam database.")

    st.divider()
    st.subheader("Semua Senyawa")

    # BAB IV – for loop untuk menampilkan seluruh isi dictionary
    for rumus, info in DATABASE_SENYAWA.items():
        with st.expander(f"**{rumus}** — {info['nama']}"):
            c1, c2 = st.columns(2)
            c1.write(f"**Berat Molekul:** {info['BM']} g/mol")
            c1.write(f"**Jenis:**         {info['jenis']}")
            c2.write(f"**Valensi:**       {info['valensi']}")
