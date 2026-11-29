[Türkçe](README.md) | **English**

<p align="center">
  <img src="docs/assets/banner.en.png" alt="Evrakçı: every document of a mediation file, from one form. A free, open-source Windows app with Word and UYAP (.udf) output; client data never leaves the computer." width="100%">
</p>

<p align="center">
  <a href="https://github.com/cahitarslan/evrakci/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/cahitarslan/evrakci?label=release&color=4B2E83"></a>
  <a href="https://evrakci.cahitarslan.com"><img alt="Site: evrakci.cahitarslan.com" src="https://img.shields.io/badge/site-evrakci.cahitarslan.com-4B2E83"></a>
  <a href="LICENSE"><img alt="License: AGPL-3.0" src="https://img.shields.io/badge/license-AGPL--3.0-4B2E83"></a>
  <img alt="Windows 10 and 11" src="https://img.shields.io/badge/Windows-10%20%7C%2011-5E6270">
  <img alt=".NET 10" src="https://img.shields.io/badge/.NET-10-5E6270">
  <a href="https://github.com/cahitarslan/evrakci/actions/workflows/ci.yml"><img alt="Build and tests" src="https://github.com/cahitarslan/evrakci/actions/workflows/ci.yml/badge.svg"></a>
</p>

<p align="center">
  <a href="https://github.com/cahitarslan/evrakci/releases/latest/download/Evrakci-win-Setup.exe"><b>Download (Windows)</b></a> ·
  <a href="https://evrakci.cahitarslan.com"><b>Product site</b></a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#usage">Usage</a> ·
  <a href="#development">Development</a>
</p>

# Evrakçı

Evrakçı fills in, from a single form, the documents that Turkish mediators (arabulucular) write again for every file: the record appointing the mediator, the invitation to the first meeting, the information and first-session record, the settlement agreement and the final records. You type the parties, amounts and dates once; Evrakçı adjusts Turkish suffixes to each value, writes amounts in words, validates national ID numbers (TCKN) and IBANs, and saves the documents as Word and UYAP files.

Documents are produced offline. Client data never leaves the computer and there is no telemetry. The app goes online only, and only with permission, to ask whether a new version exists (see the [code signing policy and privacy](https://evrakci.cahitarslan.com/kod-imzalama.html), in Turkish).

The app's interface, its templates and its product site are in Turkish, because the documents follow Turkish mediation law. Interface labels below are given in Turkish with an English gloss.

## How it works

<p align="center">
  <img src="docs/assets/demo.en.gif" alt="The five steps of a file in Evrakçı: pick the type, tick the documents to prepare, fill in the form (the amount appears in words), preview (values in yellow, Turkish suffixes in blue), generate the documents as Word and UYAP." width="800">
</p>

```mermaid
flowchart LR
    form[One form<br>parties, amounts, dates] --> check{Checks<br>TCKN, IBAN, date order,<br>instalment total}
    check -- fails --> form
    check -- ok --> fill[Template set<br>Turkish suffixes,<br>amounts in words]
    fill --> docx[Word .docx]
    docx --> udf[UYAP .udf<br>DocxToUdf]
    form -. autosave .-> enc[(Dosyalarım / My files<br>encrypted with DPAPI)]
```

Everything happens on the computer; the network is used only for the optional update check.

<table>
  <tr>
    <td width="50%"><img src="site/public/gorsel/form-tutar.webp" alt="Form screen: while an amount is typed, the way it will appear in the document is shown below it"><br><sub>While an amount is typed, the way it will be written in the document appears below it.</sub></td>
    <td width="50%"><img src="site/public/gorsel/onizleme-ekler.webp" alt="Preview: values highlighted in yellow, Turkish suffixes in blue"><br><sub>In the preview, values are yellow and Turkish suffixes blue.</sub></td>
  </tr>
  <tr>
    <td><img src="site/public/gorsel/dogrulama.webp" alt="Form with red check-digit warnings under the national ID and IBAN fields"><br><sub>A national ID number or IBAN with a wrong check digit is flagged at once.</sub></td>
    <td><img src="site/public/gorsel/sablonlar.webp" alt="Templates screen: ready-made sets grouped by mediation type"><br><sub>Ready-made sets are grouped by type; every document can be edited.</sub></td>
  </tr>
  <tr>
    <td><img src="site/public/gorsel/dosyalarim.webp" alt="My files screen: sample mediation files with their type and status"><br><sub>Each file is listed under the first party's name.</sub></td>
    <td><img src="site/public/gorsel/koyu-onizleme.webp" alt="Preview in the dark theme; the document page stays white"><br><sub>Dark theme; document pages stay white in every theme.</sub></td>
  </tr>
</table>

## Download

- **Installer:** [Evrakci-win-Setup.exe](https://github.com/cahitarslan/evrakci/releases/latest/download/Evrakci-win-Setup.exe) (always the latest version; [release page](https://github.com/cahitarslan/evrakci/releases/latest), [evrakci.cahitarslan.com](https://evrakci.cahitarslan.com)). It needs no administrator rights, installs under `%LocalAppData%\Evrakci` and updates itself.
- **Portable:** `Evrakci-win-Portable.zip` on the same page needs no installation.
- The installer is not code-signed yet. If Chrome blocks the download, open Downloads with Ctrl+J and choose **Keep anyway** from the file's menu; if Windows SmartScreen warns, choose **More info → Run anyway**. You can also build it from source yourself (see *Development*).

## What it does

- **Ready-made sets for 9 mediation types:** employee–employer, commercial, consumer, rent, partition of jointly owned property, condominium, neighbour law, agricultural production contracts and voluntary mediation.
- **Turkish suffix agreement:** where a template says `{{{AD}}}'nın`, the result follows the value: *KAYA'nın*, *YILMAZ'ın*, *2026'da*.
- **Amounts in words:** 64.000,00 TL → *Altmış Dört Bin Türk Lirası*. If the instalments do not add up to the settlement amount, no document is produced.
- **Checks:** national ID number, IBAN, phone number and date order are checked as they are typed.
- **Template editor:** change the text without Word, turn selected text into a variable with one click, build your own sets.
- **Word and UYAP:** `.docx` and `.udf` output from the same template.
- **Privacy:** files are stored encrypted and bound to the Windows user; they move to another computer as an encrypted `.evrak` file.

## Usage

The app opens on the **Dosyalarım** (My files) screen. Every mediation file (e.g. "AYŞE YILMAZ – Kira") is listed here; clicking one continues where you left off.

1. **New file:** choose the type of the file (İşçi – İşveren, Kira, Ticari …).
2. **Hazırlanacak tutanaklar** (documents to prepare): tick the documents this file needs (e.g. "Son Tutanak - Anlaşamama" when there is no settlement). Each one has a **Şablonu düzenle** (edit template) button, so the text can be corrected at this step too.
3. **Tutanak bilgileri** (document details): the form asks only for the fields of the selected documents. Values are validated as they are typed, and below each field you see how it will be written (e.g. `→ 64.000,00 TL · Altmış Dört Bin Türk Lirası`). The eraser icon at the end of a row **leaves the field blank**, the pin icon **remembers** the value (such as the mediator's name, registry number and IBAN; it is filled in automatically in new files of every set that has a field with the same name). If a variable is added to or removed from a template, the form updates at once (changes saved in Word are read when you return to the app).
4. **Önizleme** (preview): values are shown in yellow, Turkish suffixes in blue. Click a suffix to correct it by hand. Paragraphs that will be left out of the document are struck through.
5. **Belgeleri üret** (generate documents): choose the format (Word / UDF / both) and the folder, and the documents are written. Before overwriting an existing file the app asks for confirmation.

**There is no Save button:** everything you type is saved automatically ("✓ Kaydedildi" at the top). Files live in `Belgelerim\Evrakçı\Dosyalar` (Documents), encrypted and bound to the Windows user (DPAPI): no password is asked, but they cannot be opened on another computer or by another user. The file name is taken from the first party's name and the type; from the ⋯ menu at the top a file can be renamed, deleted (it goes to the Recycle Bin) or **exported**. An exported `.evrak` opens on any computer with **İçe aktar** (import); an optional password can be set (AES-256-GCM, key derived from the password with PBKDF2-SHA256 at 600,000 iterations).

The **Şablonlar** (templates) tab at the top is for viewing, copying and editing template sets.

## Template library

The library lives in `Belgelerim\Evrakçı\Şablonlar` and has two parts:

| Folder | Contents |
|---|---|
| `Hazır Şablonlar` | The sets that ship with the app, copied here on first launch. The user may change them; "Orijinaline döndür" (restore original) brings back the first version. An unchanged ready-made set is updated automatically with the templates of a new release. |
| `Setlerim` | The user's own sets, created with "Kopyasını oluştur" (make a copy) or "Yeni set" (new set); they can be renamed and deleted (a deleted set goes to the Recycle Bin). |

Ready-made sets (those for which mediation is a precondition of a lawsuit contain 7 templates each; a file prepares only the ones it needs, e.g. one of the three kinds of final record):

| Type | Legal basis |
|---|---|
| İşçi – İşveren (employee–employer) | Labour Courts Law No. 7036, art. 3 |
| Ticari (commercial) | Turkish Commercial Code No. 6102, art. 5/A (6 + 2 weeks) |
| Tüketici (consumer) | Law No. 6502, art. 73/A |
| Kira, Ortaklığın Giderilmesi, Kat Mülkiyeti, Komşu Hakkı (rent, partition, condominium, neighbour law) | Law No. 6325, art. 18/B |
| Tarımsal Üretim Sözleşmesi (agricultural production contract) | Agriculture Law No. 5488, art. 13 (2 + 1 weeks) |
| İhtiyari (Genel) (voluntary, general) | Law No. 6325 |

In the employee–employer, commercial, consumer and rent sets, the invitation, the information and first-session record and the final records (settlement / no settlement) were written after a practising mediator's real documents: the meeting can be held in person or by teleconference (for a teleconference "Toplantı yeri", the meeting place, is left blank and the teleconference fields are filled in), and the form of signature and the "e-imzalıdır!" (e-signed) note under the signatures are chosen in the form.

Every set contains: Arabulucu Belirleme Tutanağı (appointment of the mediator), İlk Toplantıya Davet (invitation to the first meeting), Bilgilendirme ve İlk Oturum Tutanağı (information and first-session record), Anlaşma Belgesi (settlement agreement), Son Tutanak (final record: settlement / no settlement / non-attendance). The texts are general drafts based on Law No. 6325 and its Regulation; **review them against your own practice before use** (see *Legal note*). The texts are written in `tools\Evrakci.SablonUretici\Program.cs`; after changing them, `dotnet run --project tools\Evrakci.SablonUretici` regenerates `Sablonlar\Hazır`, which is embedded in the app at build time.

On the set screen documents can be added and removed, reordered, renamed, and marked as selected or not in a new file ("Yeni vakada seçili").

## Template editor

**Düzenle** (edit) next to a document on the set screen (or **Şablonu düzenle** in the preview) opens the template for editing inside the app, without Word. It works the same way for Word and UDF templates:

- Text is typed and deleted directly; Enter starts a new paragraph. **Bold / Italic / Underline** and alignment are on the toolbar (Ctrl+B / I / U).
- Variables appear in green as `{{{AD}}}`. Selecting text opens a box with **Değişken yap** (make variable): it asks for the variable name (new or existing), its label in the form, its type and its group, and applies it at the selection, to every identical text in the document, or to every document of the set. It also turns an old filled-in document into a template.
- **Değişken ekle** (add variable) inserts an existing or new variable at the cursor. Right-clicking a variable offers **yeniden adlandır** (rename, across the whole set) and **metne çevir** (turn back into text).
- The editor is a separate window; while it is open the main window can be scrolled and its steps visited, only the buttons that leave the file or set are disabled.
- When opened **from inside a file** there are two ways to save: **Bu dosyaya kaydet** (save to this file, Ctrl+S) uses the change only in that file and leaves the template unchanged (it is stored with the file); **Şablona kaydet** (save to template) also writes the change to the set's template, and every later file uses it.
- **Kaydet** (save, Ctrl+S) writes the template. Untouched paragraphs keep their formatting exactly; an edited paragraph keeps its font and size. Before saving, Ctrl+Z undoes; after saving, **Son kaydı geri al** (undo last save) restores the previous file.
- For advanced changes such as pictures or table structure, the file can also be opened in Word (↗ on the toolbar).

## Output format: Word and UDF

In the "Belgeleri üret" step you choose **Word (.docx)**, **UYAP (.udf)** or **İkisi de** (both); the choice is remembered. A template has a single original: the UDF output is converted from the filled-in Word document (`DocxToUdf`), so a correction made in the app reaches both formats. `.udf` templates added to a set are always produced as UDF.

## Template syntax

| Syntax | Meaning |
|---|---|
| `{{{TARAF1 ADI}}}` | A variable. Case (with Turkish rules) and extra spaces do not matter. |
| `{{{TUTAR:Para}}}` | The type is given in the template: `Metin` (text), `Para` (money), `Tarih` (date), `Sayı` (number), `TCKN`, `IBAN`, `Telefon` (phone) |
| `{{{TUTAR.Yazıyla}}}` | A money amount in words: *Kırk Dört Bin Türk Lirası Yirmi Beş Kuruş* |
| `{{{AD}}}'nın`, `{{{AD}}}’a` | The suffix after the apostrophe is rewritten to fit the value: *CAHİT ARSLAN'ın*, *KAYA'ya*, *TL'nin*, *2026'da* |

Variables may appear in the body, in tables, in text boxes, in headers and footers and in footnotes. Even when Word has split a variable into several pieces it is joined correctly; the value takes the formatting of the place where the variable starts. Documents with macros are rejected, and files larger than 50 MB or unusually compressed are not opened.

Type precedence: the syntax in the template → `set.json` → a guess from the variable name (`…TARİHİ` → date, `…TCKN` → TCKN, `…TUTARI` / `…ÜCRETİ` → money …).

## set.json

Edited from the "Set ayarları" (set settings) window in the app. Advanced fields are written directly to the file. For complete examples see the `Sablonlar\Hazır\*\set.json` files.

```jsonc
{
  "formatVersion": 1,
  "name": "Set adı",
  "category": "Ticari",                // the type it is grouped under in the library
  "delimiters": { "open": "{{{", "close": "}}}" },
  "formats": {
    "date": "dd.MM.yyyy",            // or "d MMMM yyyy" → 15 Ekim 2026
    "money": "{tutar} {simge}",      // "{tutar}.-{simge}" → 64.000,00.-TL
    "phone": "0### ### ## ##"        // each # is one digit (10 in total)
  },
  "currencies": { "TRY": { "symbol": "TL", "main": "Türk Lirası", "sub": "Kuruş" } },
  "outputFolder": "{{{TARAF1 ADI}}} - Kira",               // a subfolder inside the chosen folder
  "documents": [ { "template": "Sözleşme.docx", "output": "{{{SOYAD}}}_Sözleşme.docx",
                   "optional": true,            // not selected by default in a new file
                   "note": "Anlaşma hâlinde" } ],
  "groups": ["Taraflar", "Tutarlar"],                      // order of groups in the form
  "fields": {
    "ALAN ADI": {
      "type": "Para", "label": "Formdaki ad", "group": "Tutarlar", "hint": "Örn. …",
      "default": "9000.00",                 // value filled in for a new file
      "defaultFrom": "BAŞKA ALAN",          // if left blank, that field's value is used
      "computed": "A + B - C",              // computed money field
      "transform": "upper",                 // upper | lower | title (text)
      "pattern": "^\\d{4}/\\d+$",           // regular expression for text
      "currency": "TRY",
      "removeParagraphIfBlank": true,       // if left blank, its paragraph is removed
      "blankByDefault": true                // "leave blank" is ticked in a new file
    }
  },
  "checks": [
    { "kind": "sumEquals", "fields": ["TAKSİT1 TUTARI", "TAKSİT2 TUTARI"], "equals": "TOPLAM", "message": "…" },
    { "kind": "blankTogether", "fields": ["TAKSİT2 TARİHİ", "TAKSİT2 TUTARI"] },
    { "kind": "atMostOne", "fields": ["TOPLANTI YERİ", "TELEKONFERANS"] },   // at most one filled in
    { "kind": "dateOrder", "fields": ["BAŞVURU TARİHİ", "SON OTURUM TARİHİ"] }
  ]
}
```

If a check fails, or a value is missing or invalid (TCKN, IBAN and so on), no document is produced.

## UDF support

`.udf` files (UYAP Document Editor) can be read and written. The format has no official documentation; the app was written against the structure the editor produces: `content.xml` inside a ZIP, a single CDATA text and `startOffset`/`length` elements. The format was compared with the documentation of the open-source [UDF-Toolkit](https://github.com/ataetgi/UDF-Toolkit) (format_id 1.8, `paragraph` / `content` / `tab` / `table` elements), and a test converts every ready-made template to UDF and reads it back. UDF files produced from the 7 templates of the rent set were confirmed to open in the real UYAP editor (3 November 2026). The editor expects font sizes and column widths as integers (`size="12"`; with `12.0` the file does not open).

## Appearance

The ◐ button at the top right chooses the theme: **Sistemle aynı** (same as the system), **Açık** (light) or **Koyu** (dark). Document pages stay white in every theme.

## Brand

The logo (a petition sheet), colours and fonts are in the `Marka` folder; the rules are in `Marka\Marka Rehberi.html`. The accent colour is Seal Purple (#4B2E83; in the dark theme #6A4FB3 on buttons and #B9A7EC for text). The interface text is IBM Plex Sans and headings are IBM Plex Serif; both are embedded in `src\Evrakci.App\Assets\Fonts` (SIL Open Font License). If the settings folder (`%AppData%\Evrakci`) or the encryption keys are changed, old files can no longer be opened.

## Updates

[Velopack](https://velopack.io) is used. On first launch the user is asked whether to allow automatic update checks; if allowed, the app looks for a new version at `https://evrakci.cahitarslan.com/guncelleme` each time it starts (the request carries only the version number and architecture), downloads it in the background, and installs it on exit or restarts at once with **Güncellemeyi yükle** (install update) at the top. The check can be turned off with **Güncellemeleri otomatik denetle** (check for updates automatically) in the theme menu. Updates work only in an app installed with `Evrakci-win-Setup.exe`. The address is in `src\Evrakci.App\Services\Distribution.cs` (installed versions 1.2.0 and earlier use the old `evrakci.netlify.app` address; the site keeps serving the same files there); forks should put in their own address or leave it empty.

Publishing a release (for maintainers): raise `Version` in `src\Directory.Build.props`, push the commit and push a tag with the same number:

```powershell
git tag v1.2.0
git push origin v1.2.0
```

The [release](.github/workflows/release.yml) workflow runs the tests, builds the app, signs it if the SignPath settings are present, packages it with Velopack, uploads it to GitHub Releases and refreshes the update folder on evrakci.cahitarslan.com. The repository settings it needs are listed at the top of the workflow file. Delta packages are off (because of the Turkish letters in the app title), so updates download as full packages. `tools\yayinla.ps1` does the same job unsigned from a local computer; it is for emergencies only.

## Code signing

Releases are unsigned for now. An application to the SignPath Foundation's free signing programme for open source was made in November 2026; it was not accepted because the project is not yet well known, and it will be made again once the project is more visible. The signing setup is ready: once the `SIGNPATH_*` settings are added to the repository, the [release](.github/workflows/release.yml) workflow signs `Evrakci.exe`, `Evrakci.dll`, `Evrakci.Core.dll` and the installer with SignPath (configurations in the `.signpath` folder). Privacy: [evrakci.cahitarslan.com/kod-imzalama.html](https://evrakci.cahitarslan.com/kod-imzalama.html).

## Development

Requirements: Windows 10/11 and the [.NET 10 SDK](https://dotnet.microsoft.com/download).

```powershell
dotnet test tests\Evrakci.Tests                     # 161 tests; end to end with every ready-made set
dotnet run --project src\Evrakci.App                # development build
dotnet run --project tools\Evrakci.SablonUretici   # regenerates the Sablonlar\Hazır folder
dotnet publish src\Evrakci.App -c Release -r win-x64 --self-contained true `
  -p:PublishSingleFile=true -p:IncludeNativeLibrariesForSelfExtract=true `
  -p:EnableCompressionInSingleFile=true -p:DebugType=none -o dist
```

| Folder | Contents |
|---|---|
| `src\Evrakci.Core` | UI-independent engine: DOCX/UDF templates, Turkish suffix agreement, numbers in words, validation, the case file, output, template editing, the library |
| `src\Evrakci.App` | WPF interface (WPF-UI; light/dark theme with the brand colours and fonts) |
| `tests\Evrakci.Tests` | xUnit tests |
| `tools\Evrakci.SablonUretici` | The tool that generates the ready-made template sets (texts and `set.json`) |
| `tools\yayinla.ps1` | Emergency only: packages and publishes an unsigned release locally (normally `.github/workflows/release.yml`) |
| `.signpath` | SignPath signing configurations (pasted into the SignPath project) |
| `Sablonlar\Hazır` | The ready-made sets embedded in the app (generated by `SablonUretici`) |
| `site` | [evrakci.cahitarslan.com](https://evrakci.cahitarslan.com): the product page (static) and the update files |
| `Marka` | Logo, icon and brand guide |

App settings (folder paths only) are kept in `%APPDATA%\Evrakci\ayarlar.json`. Values stored with "Hatırla" (remember) live in `%APPDATA%\Evrakci\hatirlanan.dat`, encrypted and bound to the Windows user (DPAPI); "Hatırlananları temizle" (clear remembered values) in the form deletes them all. Temporary preview files are written under `%TEMP%\Evrakci` and deleted when the app closes.

## Contributing

Bug reports, corrections to template texts, new mediation types and code contributions are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) before you start. Report security vulnerabilities through the channel in [SECURITY.md](SECURITY.md), not in a public issue.

**Do not share documents, screenshots or `.evrak` files that contain real files, names, national ID numbers, IBANs or client information.** Use made-up data in examples.

## Legal note

The ready-made template texts are general drafts based on Law No. 6325 and related legislation; they are not legal advice and the law may change. Checking that a document fits your own file and the current law before use is the user's responsibility. The software is provided "as is", without any warranty (see [LICENSE](LICENSE)).

## License

Evrakçı is licensed under the [GNU Affero General Public License v3.0](LICENSE) (AGPL-3.0). You may use, change and distribute the code; if you distribute a changed version or make it available over a network, you must release its source code under the same license.

Third-party components come with their own licenses: the IBM Plex fonts (SIL Open Font License 1.1, `src\Evrakci.App\Assets\Fonts\OFL.txt`), [WPF-UI](https://github.com/lepoco/wpfui) (MIT), [Velopack](https://github.com/velopack/velopack) (MIT).

The Evrakçı name and logo identify this project; please use a different name and logo in your forks.
