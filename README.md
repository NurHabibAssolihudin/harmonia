![HARMONIA, dengan patung klasik menonjol di atas bingkai ungu](assets/harmonia-banner.png)

Harmonia adalah kerangka proyek untuk membantu AI membuat dan menilai desain. Struktur ini menyiapkan tempat untuk peran agent, metode kerja, referensi, dan evaluasi.

| Folder | Isi yang direncanakan |
| --- | --- |
| `agents/` | Definisi peran agent, misalnya untuk menentukan arah visual atau meninjau desain. |
| `skills/` | Panduan kerja yang dapat dipakai kembali, misalnya untuk hierarki visual, tata letak responsif, atau gerak antarmuka. Setiap skill Codex nantinya memiliki folder sendiri dengan `SKILL.md`. |
| `references/` | Design system, pedoman merek, aturan aksesibilitas, dan referensi visual yang bisa dirujuk saat mengerjakan desain. |
| `templates/` | Format siap isi untuk brief, peninjauan desain, dan serah terima ke pengembang. |
| `examples/` | Contoh desain beserta konteks, alasan di balik keputusan, dan catatan revisi. |
| `evals/` | Skenario uji dan rubrik untuk membandingkan hasil AI dengan dan tanpa panduan Harmonia. |

Folder masih berisi penanda agar strukturnya dapat disimpan di Git. Definisi agent, instruksi skill, dan bahan desain akan diisi saat cakupannya ditentukan.
