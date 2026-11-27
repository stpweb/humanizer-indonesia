# Humanizer Indonesia

**Skill AI untuk menyunting teks berbahasa Indonesia yang terasa ditulis mesin agar kembali alami, luwes, dan berkarakter, tanpa melanggar EYD.**

Bisa dipakai di Claude (Claude.ai, Claude Desktop, Claude Code) dan agen AI lain yang mendukung format [Agent Skills](https://skills.sh).

*English summary at the bottom.*

---

## Mengapa skill ini dibuat

Pola "tulisan berbau AI" berbeda di setiap bahasa. Humanizer berbahasa Inggris pandai mengenali kata seperti *delve* dan *tapestry*, tetapi tidak mengenali kebiasaan AI berbahasa Indonesia seperti:

- Membuka tulisan dengan "Di era digital yang terus berkembang pesat ini..."
- Menyambung kalimat dengan "Hal ini... Hal tersebut... Hal ini..."
- Memakai "di mana" dan "yang mana" sebagai terjemahan *where* dan *which*
- Menulis "memainkan peran penting", terjemahan harfiah *play an important role*
- Menumpuk "melakukan pengecekan", "memberikan dukungan", "mengadakan pertemuan"
- Menutup dengan "Dengan demikian dapat disimpulkan... Mari bersama-sama kita..."

Humanizer Indonesia mengenali **41 pola**: 29 pola umum dari panduan Wikipedia *Signs of AI writing* yang sudah diadaptasi ke struktur bahasa Indonesia, ditambah **12 pola khas bahasa Indonesia**.

## Contoh singkat

**Sebelum:**
> Di era digital yang terus berkembang pesat ini, digitalisasi UMKM merupakan hal yang sangat penting dan krusial. Hal ini dikarenakan UMKM memainkan peran yang sangat vital dalam perekonomian Indonesia.

**Sesudah:**
> UMKM menopang jutaan lapangan kerja di negeri ini. Kalau warung, bengkel, dan usaha katering bisa bertahan lebih lama, banyak dapur ikut tetap mengepul.

## Cara memasang

### Claude.ai dan Claude Desktop
1. Unduh [`dist/humanizer-indonesia.zip`](https://github.com/stpweb/humanizer-indonesia/raw/main/dist/humanizer-indonesia.zip). Jangan memakai tombol "Download ZIP" dari GitHub, karena susunan foldernya tidak dikenali Claude.
2. Pastikan fitur eksekusi kode aktif di **Settings > Capabilities** ("Code execution and file creation" atau "Create and edit files").
3. Buka **Customize > Skills**, klik **+**, pilih **Create skill**, lalu **Upload a skill** dan unggah berkas ZIP tadi.
4. Pastikan sakelar skill dalam keadaan aktif.

### Claude Code
```bash
npx skills add stpweb/humanizer-indonesia
```
Atau salin manual:
```bash
git clone https://github.com/stpweb/humanizer-indonesia.git ~/.claude/skills/humanizer-indonesia
```

### Agen lain (Codex, Cursor, dan sebagainya)
```bash
npx skills add stpweb/humanizer-indonesia --global --agent '*'
```

## Cara memakai

Cukup minta dengan bahasa sehari-hari:

- "Humanize teks ini: [teks]"
- "Tulisan ini kayak ChatGPT banget, tolong bikin lebih natural."
- "Hapus kesan AI dari caption ini, tapi tetap santai."
- "Rapikan draf siaran pers ini supaya tidak terasa ditulis mesin. Ragamnya tetap baku."

Untuk hasil yang paling mirip gaya Anda, sertakan contoh tulisan sendiri:

- "Humanize teks ini. Ini sampel gaya tulisanku: [sampel]"

Skill akan memberikan Draf Pertama, Audit AI, Versi Final, dan Ringkasan Perubahan. Ketik "versi final saja" bila hanya butuh hasil akhirnya.

## Empat aturan emas

1. **Tidak mengarang fakta.** Bila sebuah klaim kabur dan butuh data, skill memberi tanda `[perlu data: ...]` alih-alih mengarang angka atau sumber.
2. **Makna dan istilah penting tidak berubah.** Nama peraturan, angka, dan istilah teknis dijaga.
3. **Ragam bahasa dihormati.** Dokumen dinas dan akademik tetap baku sesuai EYD.
4. **Etika.** Skill ini memperbaiki mutu tulisan, bukan alat untuk menyembunyikan penggunaan AI di tempat yang mewajibkan pengungkapan.

## Daftar pola

| Kelompok | Pola |
|---|---|
| Konten (1 sampai 6) | Penekanan signifikansi berlebihan, ketokohan dan liputan media, anak kalimat tempelan, bahasa promosi, atribusi kabur, bagian "tantangan dan prospek" yang formulaik |
| Bahasa dan tata bahasa (7 sampai 13) | Kosakata AI, menghindari "adalah", paralelisme negatif, aturan tiga, siklus sinonim, rentang palsu, pasif yang menyembunyikan pelaku |
| Gaya (14 sampai 19) | Tanda pisah berlebihan, huruf tebal berlebihan, daftar berjudul sebaris, kapitalisasi judul tidak sesuai EYD, emoji, tanda petik melengkung |
| Komunikasi (20 sampai 22) | Sisa percakapan chatbot, penafian batas pengetahuan, nada menjilat |
| Pengisi dan keraguan (23 sampai 29) | Frasa pengisi, keraguan bertumpuk, kesimpulan positif generik, campur kode berlebihan, otoritas klise, pengumuman dan penunjuk arah, judul terpecah-pecah |
| **Khas bahasa Indonesia (30 sampai 41)** | Pembuka zaman klise, "hal ini" berantai, penghubung awal kalimat bertumpuk, "di mana" dan "yang mana" sebagai penghubung, terjemahan harfiah dari Inggris, pleonasme, nominalisasi bertumpuk, sapaan kaku atau tidak konsisten, penutup normatif, penguat tanpa dasar, bahasa birokratis bertumpuk, ragam santai yang kaku atau dipaksakan |

Penjelasan lengkap beserta contoh sebelum dan sesudah ada di [`SKILL.md`](SKILL.md).

## Berkontribusi

Menemukan pola AI berbahasa Indonesia yang belum tercakup, atau contoh yang kurang tepat? Silakan buka [Issue](https://github.com/stpweb/humanizer-indonesia/issues) atau kirim Pull Request. Sertakan contoh kalimat "sebelum" dan "sesudah".

## Kredit dan lisensi

- Diadaptasi dari [**Humanizer**](https://github.com/blader/humanizer) karya **Siqi Chen** (lisensi MIT). Struktur kerja dan pola 1 sampai 29 berasal dari karya tersebut.
- Pola 1 sampai 29 bersumber dari [Wikipedia: Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing), dikelola oleh WikiProject AI Cleanup.
- Adaptasi bahasa Indonesia, pola 30 sampai 41, dan penyesuaian EYD oleh **Coach Dhimas Sapto**, [Coach Dhimas Catalyst Institute (CDCI)](https://coachdhimas.id), Yogyakarta.

Dirilis di bawah [lisensi MIT](LICENSE).

---

## English summary

**Humanizer Indonesia** is an Agent Skill that rewrites AI-sounding Indonesian text so it reads naturally while following official Indonesian spelling rules (EYD Edition V). It adapts the 29 patterns of [blader/humanizer](https://github.com/blader/humanizer) by Siqi Chen to Indonesian grammar and adds 12 Indonesian-specific patterns: era clichés ("Di era digital ini"), chained "hal ini", stacked sentence connectors, "di mana/yang mana" used as relative pronouns (calques of *where/which*), literal English calques, pleonasms, stacked nominalizations, stiff or inconsistent forms of address, moralizing closers, unsupported intensifiers, stacked bureaucratic phrasing, and stiff or forced casual register. It never invents facts: vague claims are flagged with `[perlu data: ...]`. It also works for English text.

Install with `npx skills add stpweb/humanizer-indonesia`. MIT licensed.
