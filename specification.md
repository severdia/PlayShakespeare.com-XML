# PlayShakespeare.com XML Specification

**Version:** 0323
**Source authority:** `PlayShakespeare XML Specification.xlsx` (Elements and Special Glyphs sheets), cross-referenced with actual XML files in `/plays/`.

---

## Table of Contents

1. [Overview and File Types](#1-overview-and-file-types)
2. [Document Structure](#2-document-structure)
3. [Root Elements](#3-root-elements)
4. [Title and Metadata Block](#4-title-and-metadata-block)
5. [Editions Block](#5-editions-block)
6. [Performances Block](#6-performances-block)
7. [Statistics Block](#7-statistics-block)
8. [Locations Block](#8-locations-block)
9. [Songs and Soliloquies Indexes](#9-songs-and-soliloquies-indexes)
10. [Sources (listBibl)](#10-sources-listbibl)
11. [File Description (fileDesc)](#11-file-description-filedesc)
12. [Cast List (castList)](#12-cast-list-castlist)
13. [Play Structure: Acts, Scenes, Prologues, Epilogues](#13-play-structure-acts-scenes-prologues-epilogues)
14. [Dialogue: Speeches and Lines](#14-dialogue-speeches-and-lines)
15. [Stage Directions](#15-stage-directions)
16. [Poem Structure](#16-poem-structure)
17. [Sonnet Structure](#17-sonnet-structure)
18. [Inline Markup and Formatting](#18-inline-markup-and-formatting)
19. [Foreign Language Tags](#19-foreign-language-tags)
20. [First Folio / Quarto / Historical Editions Format](#20-first-folio--quarto--historical-editions-format)
21. [Special Glyphs and Entities](#21-special-glyphs-and-entities)
22. [Known Enumeration Values Summary](#22-known-enumeration-values-summary)
23. [Character Relationships (listRelation)](#23-character-relationships-listrelation)
24. [Textual Apparatus (app, lem, rdg)](#24-textual-apparatus-app-lem-rdg)
25. [Dialect Indicators (scenedialect, dialect)](#25-dialect-indicators-scenedialect-dialect)
26. [Source Metadata (textsources, playsourcedate)](#26-source-metadata-textsources-playsourcedate)
27. [Additional Cast Grouping (castGroup, persgroup, pernamestitle)](#27-additional-cast-grouping-castgroup-persgroup-pernamestitle)
28. [Additional Historical / First Folio Markup](#28-additional-historical--first-folio-markup)
29. [Attribute Addenda](#29-attribute-addenda)
30. [Generating Open-Source Editions from Pro XML](#30-generating-open-source-editions-from-pro-xml)
31. [TEI Alignment & Legacy Reference (PDF/DTD)](#31-tei-alignment--legacy-reference-pdfdtd)
32. [Editorial Conventions and Catalogue Rules](#32-editorial-conventions-and-catalogue-rules)

---

## 1. Overview and File Types

The PlayShakespeare XML format encodes Shakespeare's plays, poems, sonnets, and apocryphal works for the PlayShakespeare.com website. There are two structurally distinct formats:

### 1.1 Standard PS Editions (plays, poems, sonnets)

Located in `/plays/<work_name>/<work_name>.xml`. These files use a rich encoding that includes cast statistics, scene descriptions, character data, modern translations, glossary links, and relationship graphs. The root element is `<play>` or `<poem>`.

### 1.2 Historical Editions (First Folio, Quartos, Manuscripts)

Located in `/plays/first_folio_editions/`. These files use a simplified structure that prioritizes faithful transcription of the original text over modern analysis. The root element is `<play>` with a different `variant` value.

**Key structural differences between standard and historical editions:**

| Feature | Standard (PS) | Historical (FF/Q) |
|---|---|---|
| Root element | `<play variant="ps">` | `<play variant="first-folio">` etc. |
| `<titleStmt>` | Full with translations | Abbreviated |
| Cast list | Rich (with stats, descriptions, scenes) | Minimal (role names and aliases only) |
| Lines (`<l>`) | Inside `<lg>` groups when modern translations are present; direct inside `<sp>` otherwise | Direct inside `<sp>`, no modern variant |
| Stage directions | Structured `<stage>/<dir>/<action>` | Plain `<stage>` text element |
| Speaker | `<speaker long="...">` | `<speaker short="...">` |
| Scene alignment | `<actref>` / `<sceneref>` for mismatches | `corresp` attribute for cross-referencing |
| End matter | None | Optional `<endpersonae>`, `<finis>` |
| `<dropcap>` | Not used | Used for first letter of speeches |

---

## 2. Document Structure

### 2.1 Standard Play File Top-Level Structure

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<?xml-stylesheet type="text/xsl" href="../xsl/plays.xsl"?>

<play variant="ps" unique="hamlet">
  <titleStmt>...</titleStmt>
  <authors>...</authors>
  <editions>...</editions>
  <performances>...</performances>
  <synopsis>...</synopsis>
  <statistics>...</statistics>
  <locations>...</locations>
  <songs>...</songs>             <!-- plays only, if applicable -->
  <soliloquies>...</soliloquies> <!-- plays only, if applicable -->
  <longestspeech>...</longestspeech>
  <listBibl type="sources">...</listBibl>
  <fileDesc>...</fileDesc>
  <castList>...</castList>
  <act num="1">
    <prologue> or <scene>
    ...
  </act>
  ...
  <epilogue>...</epilogue>   <!-- if present -->
</play>
```

### 2.2 Standard Poem File Top-Level Structure

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<?xml-stylesheet type="text/xsl" href="../xsl/poems.xsl"?>

<poem variant="ps-poems" unique="venus-and-adonis" numberOfLines="1194">
  <titleStmt>...</titleStmt>
  <authors>...</authors>
  <editions>...</editions>
  <performances>...</performances>  <!-- may contain only <media> -->
  <listBibl type="sources">...</listBibl>
  <fileDesc>...</fileDesc>
  <statistics>                      <!-- genre and verse form only; see §7 -->
    <category type="genre">Narrative poem</category>
    <category subtype="form">Rhyme Royal</category>
  </statistics>
  <poemdescription>...</poemdescription>
  <poemintro>...</poemintro>
  <poembody>
    <desc>...</desc>
    <lg type="stanza" num="1">...</lg>
    ...
  </poembody>
</poem>
```

### 2.3 Sonnet File Top-Level Structure

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<?xml-stylesheet type="text/xsl" href="../xsl/sonnets.xsl"?>

<poem variant="ps-poems" unique="sonnets">
  <titleStmt>...</titleStmt>
  <authors>...</authors>
  <editions>...</editions>
  <listBibl type="sources">...</listBibl>
  <fileDesc>...</fileDesc>
  <statistics>
    <category type="genre">Sonnet sequence</category>
    <category subtype="form">Shakespearean sonnet</category>
  </statistics>
  <sonnets>
    <sonnet num="1" ...>
      <desc>...</desc>
      <themes>...</themes>
      <lg type="quatrain" num="1">...</lg>
      <lg type="quatrain" num="2">...</lg>
      <lg type="quatrain" num="3">...</lg>
      <lg type="couplet">...</lg>
    </sonnet>
    ...
  </sonnets>
</poem>
```

### 2.4 Historical Edition File Top-Level Structure

```xml
<?xml version="1.0" encoding="UTF-8"?>
<?xml-stylesheet type="text/xsl" href="../xsl/folios-and-quartos.xsl"?>

<play variant="first-folio" unique="hamlet">
  <titleStmt>...</titleStmt>
  <authors>...</authors>
  <edition>First Folio of 1623</edition>
  <fileDesc>...</fileDesc>
  <castList>...</castList>
  <act num="1" corresp="act-1">
    <acttitle>...</acttitle>
    <scene actnum="1" num="1" corresp="scene-1-1">...</scene>
    <sceneref actnum="1" num="4" corresp="scene-1-4">...</sceneref>
  </act>
  <actref num="3" corresp="act-3">
    <sceneref>...</sceneref>
  </actref>
  <finis>...</finis>
  <endpersonae>...</endpersonae>  <!-- if present -->
</play>
```

---

## 3. Root Elements

### `<play>`

The root element for all play files (both standard PS and historical editions).

| Attribute | Required | Type | Description |
|---|---|---|---|
| `variant` | Required | Enum | Edition type. See [Known Variant Values](#221-variant-values). |
| `unique` | Optional | String | Unique slug identifier for the work (e.g., `"hamlet"`, `"midsummer-nights-dream"`). |
| `trans` | Optional | Enum (`yes`/`no`) | Whether translations are available. Found on apocrypha plays. |

**Example:**
```xml
<play variant="ps" unique="hamlet">
<play variant="ps-apocrypha" unique="arden-of-faversham" trans="no">
<play variant="first-folio" unique="hamlet">
<play variant="manuscript" unique="second-maidens-tragedy">
```

### `<poem>`

The root element for all poem and sonnet files.

| Attribute | Required | Type | Description |
|---|---|---|---|
| `variant` | Required | Enum | Always `"ps-poems"` for standard editions. |
| `unique` | Optional | String | Unique slug identifier (e.g., `"sonnets"`, `"venus-and-adonis"`). |
| `numberOfLines` | Optional | Integer | Total line count for the poem. |

---

## 4. Title and Metadata Block

### `<titleStmt>`

Container for all title elements. Immediately follows the root element.

### `<title>`

A title entry. Multiple `<title>` elements appear within `<titleStmt>`.

| Attribute | Required | Type | Description |
|---|---|---|---|
| `type` | Required | Enum | Type of title. Values: `common`, `main`, `short`, `abbr`, `translated`, `register`. |
| `xml:lang` | Conditional | BCP 47 language tag | Required when `type="translated"`. |

**Observed `type` values and their meanings:**

| Value | Meaning |
|---|---|
| `common` | The common, familiar title (e.g., "Hamlet") |
| `main` | The full formal title (e.g., "The Tragedy of Hamlet, Prince of Denmark") |
| `short` | Short display title |
| `abbr` | Standard abbreviation (e.g., `Ham`, `MND`, `Mac`) |
| `translated` | Title in another language; requires `xml:lang` attribute |
| `register` | The title as it appears in the Stationers' Register entry |

**Example:**
```xml
<titleStmt>
  <title type="common">Hamlet</title>
  <title type="main">The Tragedy of Hamlet, Prince of Denmark</title>
  <title type="short">Hamlet</title>
  <title type="abbr">Ham</title>
  <title type="translated" xml:lang="fr">Hamlet</title>
  <title type="translated" xml:lang="de">Hamlet: Prinz von Dänemark</title>
</titleStmt>
```

**Observed translation languages:** `ar`, `zh`, `cs`, `da`, `nl`, `fr`, `de`, `el`, `hi`, `hu`, `it`, `ja`, `lv`, `pt`, `sr`, `sk`, `sw`, `es`, `uk`.

In historical editions, `<titleStmt>` contains only `type="short"` and `type="main"`, and the `<title type="main">` may contain `<lb />` for line breaks in the original title page.

### `<subtitle>`

Used for secondary titles in poems and historical edition front matter.

**Example:** `<title type="sub">The Moor of Venice</title>`

### `<synopsis>`

A brief prose synopsis of the work. Plain text, no child elements. Present in all standard play editions.

### `<authors>`

Container for one or more `<author>` elements.

| Attribute | Required | Type | Description |
|---|---|---|---|
| `status` | Optional | Enum | Used on apocrypha works: `"apocrypha"`. |

### `<author>`

The name of an author. Text content only. Multiple `<author>` elements appear when co-authorship is established or likely.

**Example:**
```xml
<authors status="apocrypha">
  <author>William Shakespeare</author>
  <author>Thomas Kyd</author>
  <author>Christopher Marlowe</author>
  <note when="2023-08-18">There is strong evidence...</note>
</authors>
```

### `<note>` (within `<authors>`)

A scholarly note about attribution. May include a `when` attribute with an ISO date for when the note was added.

---

## 5. Editions Block

### `<editions>`

Container for publication history data.

### `<written>`

Approximate year or date range when the work was written. Text content (e.g., `"1600-3"`, `"1606"`).

| Attribute | Required | Type | Description |
|---|---|---|---|
| `rend` | Optional | Enum | `"long"` to display the full date range. |

The app catalogue (`shakespeare.plist`, key `date`) carries a single year for sorting: the
**earliest** year of this range (`1600-3` → `1600`). See §32.

### `<register>`

The Stationers' Register entry date.

| Attribute | Required | Type | Description |
|---|---|---|---|
| `when` | Optional | ISO date | Date in `YYYY-MM-DD` format. |
| `name` | Optional | String | Name of the registrant. |
| `type` | Optional | Enum | `"transfer"` if this was a rights transfer rather than initial registration. |

Following `<register>`, there may be a `<title type="register">` giving the title as it appeared in the register entry.

### `<edition>`

Describes a single edition of the work.

| Attribute | Required | Type | Description |
|---|---|---|---|
| `format` | Conditional | Enum | Physical format: `Quarto`, `Folio`, `Octavo`. Required unless `variant` or `glossary` is set. |
| `n` | Optional | Integer | Sequential edition number within that format (e.g., `n="1"` for First Quarto). |
| `pssource` | Required | Enum (`yes`/`no`) | Whether this edition was used as a source for the PlayShakespeare.com text. |
| `order` | Optional | Integer | Order within the First Folio (applies to `format="Folio" n="1"`). |
| `authorized` | Optional | Enum | `"bad"` for unauthorized/pirated editions, `"illegal"` for unlicensed prints. |
| `variant` | Optional | Enum | `"modern"` for the modern PS edition entry, or other variant markers. |
| `glossary` | Optional | Enum (`yes`/`no`) | Marks the glossary edition entry. |

Child elements of `<edition>`:

| Element | Description |
|---|---|
| `<date>` | Year or date of publication. May have `when` attribute in `YYYY-MM-DD` format. Text content is the human-readable date. |
| `<title>` | Title as it appeared on the title page. |
| `<printer>` | Name of the printer. |
| `<publisher>` | Name of the publisher. |
| `<note>` | Short note about this edition. |
| `<leaves>` | Number of leaves in the edition. |

**Example:**
```xml
<editions>
  <written>1600-3</written>
  <register when="1602-07-26" name="James Robertes">July 26, 1602</register>
  <title type="register">the Revenge of Hamlett Prince Denmarke...</title>
  <edition format="Quarto" n="1" authorized="bad" pssource="yes">
    <date>1603</date>
    <title>The Tragicall Historie of Hamlet Prince of Denmarke.</title>
    <printer>Valentine Simmes</printer>
    <publisher>Nicholas Ling and John Trundell</publisher>
  </edition>
  <edition format="Folio" n="1" order="32" pssource="yes">
    <date when="1623-12-05">December 5, 1623</date>
    <title>The Tragedy of Hamlet Prince of Denmarke.</title>
    <printer>Isaac Jaggard and William Jaggard</printer>
    <publisher>John Heminges and Henry Condell</publisher>
  </edition>
  <edition variant="modern" pssource="no" />
  <edition glossary="yes" pssource="no" />
</editions>
```

---

## 6. Performances Block

### `<performances>`

Container for performance records and media links.

### `<performance>`

A single documented performance.

Child elements:

| Element | Description |
|---|---|
| `<date>` | Year of performance (text content). Optional `when` attribute for precise ISO date. |
| `<company>` | Name of the acting company. |
| `<location>` | Venue or location of the performance. |
| `<cast>` | Container for cast members in this performance. Contains `<actor>` elements. |

### `<actor>` (within `<performances>/<performance>/<cast>`)

A performer in a performance.

| Attribute | Required | Type | Description |
|---|---|---|---|
| `role` | Optional | String | The character short name this actor played (e.g., `"HAM."`). |

Text content: The actor's real name.

### `<media>`

A link to a media resource (e.g., YouTube video).

| Attribute | Required | Type | Description |
|---|---|---|---|
| `url` | Required | URL | The URL of the media resource. |

Child element: `<desc>` — a short text description (e.g., "Watch on YouTube").

---

## 7. Statistics Block

### `<statistics>`

Contains pre-computed statistics for the play. Appears at the play level and also within individual `<castItem>` elements.

### `<num>`

A single statistical value. Self-closing element.

| Attribute | Required | Type | Description |
|---|---|---|---|
| `commodity` | Required | Enum | What is being counted. See [Known Commodity Values](#227-commodity-values). |
| `type` | Required | Enum | Format: `"cardinal"` for counts, `"percentage"` for percentages. |
| `value` | Required | String/Number | The numeric value. |
| `rank` | Optional | Integer | The relative rank of this value among all plays. |

**Example:**
```xml
<statistics>
  <num commodity="minutesRunning" type="cardinal" value="238" rank="1" />
  <num commodity="numberOfWords" type="cardinal" value="29761" />
  <num commodity="numberOfScenes" type="cardinal" value="20" />
  <num commodity="numberOfCharacters" type="cardinal" value="33" />
  <num commodity="numberOfLines" type="cardinal" value="3436" />
  <num commodity="numberOfUniqueWords" type="cardinal" value="4173" rank="1" />
  <num commodity="verse" type="percentage" value="72" />
  <num commodity="prose" type="percentage" value="28" />
  <category type="genre">Tragedy</category>
  <category subtype="period">Elizabethan</category>
  <common>
    <words type="verb">go, know, love</words>
    <words type="noun">father, man, heaven</words>
    <words type="adjective">dead, sweet, fat</words>
  </common>
</statistics>
```

**Counting rules.** `numberOfCharacters` is the number of `<castItem>` entries minus those with
`category="extra"` and `category="animal"`. `numberOfLines` is the count of numbered (`gn`)
original lines; `numberOfScenes` counts scenes, prologues and epilogues. `verse` and `prose`
percentages are by words, not lines. See §32 for the other conventions.

### `<category>` (within `<statistics>`)

A categorical classification for the work.

| Attribute | Required | Type | Description |
|---|---|---|---|
| `type` | Conditional | Enum | `"genre"` — primary genre of the work. |
| `subtype` | Conditional | Enum | Secondary classification type: `"period"` or `"subgenre"` (plays), `"form"` (poems). |

**Known `type="genre"` values (plays):** `Comedy`, `Tragedy`, `History`

**Known `type="genre"` values (poems):** `Narrative poem`, `Lyric poem`, `Anthology`, `Occasional poem`, `Sonnet sequence`, `Elegy`

**Known `subtype="period"` values:** `Elizabethan`, `Jacobean`, `Roman`

**Known `subtype="subgenre"` values:** `Late Romance`, `Problem`, `Roman`

**Known `subtype="form"` values (poems):** `Rhyme Royal`, `Sixain`, `Quatrains and tercets`, `Mixed`, `Tercets`, `Shakespearean sonnet`, `Ten-line stanza`, `Heroic quatrains`

**Poems.** In poem and sonnet files `<statistics>` sits directly after `</fileDesc>` and contains only the two `<category>` elements — one `type="genre"` and one `subtype="form"` — with no `<num>` or `<common>` children. The form names the work's dominant stanza; a work of mixed forms (The Passionate Pilgrim) uses `Mixed`. TEI equivalent: `teiHeader/profileDesc/textClass/keywords/term`.

### `<common>`

Contains lists of commonly used words in this play.

### `<words>`

A comma-separated list of common words of a given part of speech.

| Attribute | Required | Type | Description |
|---|---|---|---|
| `type` | Required | Enum | Part of speech: `"verb"`, `"noun"`, `"adjective"`. |

---

## 8. Locations Block

### `<locations>`

A summary list of distinct scene locations used in the play.

| Attribute | Required | Type | Description |
|---|---|---|---|
| `numberOfLocations` | Optional | Integer | Count of distinct locations. |

### `<placeName>` (within `<locations>`)

A single location.

| Attribute | Required | Type | Description |
|---|---|---|---|
| `id` | Required | UUID | Identifies the location; every section set there carries the same id on its `<scenelocation>` (§13), as a soliloquy's `<sp id>` matches its index entry. |
| `numberOfWords` | Optional | Integer | Total word count spoken in sections set at this location: the sum of `numberOfVerseWords` + `numberOfProseWords` over every `<scene>`, `<prologue>` and `<epilogue>` whose `<scenelocation id>` matches. |

Text content: The location description. A section's heading may be worded a little differently (a town name added, "a room in the palace" against "a palace room"); the id, not the wording, ties them together.

---

## 9. Songs and Soliloquies Indexes

These elements appear at the play level (after `<statistics>`) and provide index data for songs and soliloquies within the play. They are not present in poem files.

### `<songs>`

Index of songs in the play.

| Attribute | Required | Type | Description |
|---|---|---|---|
| `numberOfSongs` | Optional | Integer | Total number of songs. |
| `male` | Optional | Integer | Number of songs sung by male characters. |
| `female` | Optional | Integer | Number of songs sung by female characters. |

### `<song>` (within `<songs>`)

A single song entry.

| Attribute | Required | Type | Description |
|---|---|---|---|
| `act` | Optional | Integer | Act number where the song occurs. |
| `scene` | Optional | Integer | Scene number where the song occurs. |

Child elements:
- `<name type="song">` — The title or first line of the song.
- `<castItem short="...">` — The character who sings it; `short` is the abbreviated character name. Text content is the full character name.

### `<soliloquies>`

Index of soliloquies in the play.

| Attribute | Required | Type | Description |
|---|---|---|---|
| `numberOfSoliloquies` | Optional | Integer | Total number of soliloquies. |
| `male` | Optional | Integer | Count of male soliloquies. |
| `female` | Optional | Integer | Count of female soliloquies. |

### `<soliloquy>` (within `<soliloquies>`)

A single soliloquy entry.

| Attribute | Required | Type | Description |
|---|---|---|---|
| `act` | Optional | Integer | Act number. |
| `scene` | Optional | Integer | Scene number. `0` indicates a prologue scene (see note below). |
| `l` | Optional | Integer | Scene-level line number where the soliloquy begins. |
| `soliloquyNumberOfLines` | Optional | Integer | Number of lines in the soliloquy. |
| `form` | Optional | Enum | Verse form: `"verse"`, `"prose"`. |

**Note:** `scene="0"` is valid and refers to prologue scenes. Soliloquies with `act=N, scene=0` occur within an act's Chorus or Prologue block. This is structurally correct and not an error.

Child elements:
- `<l>` — The first line of the soliloquy (text content only, no attributes).
- `<castItem short="...">` — The speaker; `short` is the abbreviated name. Text content is the full name.

### `<longestspeech>`

A reference to the longest speech in the play.

| Attribute | Required | Type | Description |
|---|---|---|---|
| `act` | Optional | Integer | Act number. |
| `scene` | Optional | Integer | Scene number. |
| `longNumberOfWords` | Optional | Integer | Word count of the longest speech. |
| `form` | Optional | Enum | Verse form: `"verse"`, `"prose"`. |

Child elements:
- `<l>` — The first line of the speech.
- `<castItem short="...">` — The speaker.

---

## 10. Sources (listBibl)

### `<listBibl>`

Container for bibliographic sources used by Shakespeare in writing the work.

| Attribute | Required | Type | Description |
|---|---|---|---|
| `type` | Required | Enum | Always `"sources"`. |

### `<bibl>`

A single bibliographic source.

Child elements:

| Element | Description |
|---|---|
| `<title>` | Title of the source work. |
| `<author>` | Container for the author's name. Contains `<name>` element. |
| `<name>` (within `<author>`) | The author's name (text content). |
| `<date>` | Date of the source. Optional `when` attribute. Text content is the human-readable date. |

---

## 11. File Description (fileDesc)

### `<fileDesc>`

Container for publication, licensing, and version information for the XML file itself.

### `<publicationStmt>`

Container for publisher and editorial information.

Child elements:

| Element | Description |
|---|---|
| `<publisher>` | The publisher name (e.g., "PlayShakespeare.com"). May have a `ref` attribute with URL. |
| `<name type="person" role="editor">` | Editor's name. |
| `<email>` | Contact email address. |
| `<date from="..." to="...">` | Copyright date range. Text content is human-readable. |
| `<availability>` | Contains `<license>` with text of the copyright/license statement. Has `status` attribute (e.g., `"restricted"`). |
| `<note type="editorial">` | Optional editorial note. Used in historical editions to describe the transcription methodology. |

### `<editionStmt>`

Contains file version information.

Child element: `<edition n="...">` — the file version number (e.g., `n="5.4"`).

### `<idno>`

An identifier for this work.

| Attribute | Required | Type | Description |
|---|---|---|---|
| `type` | Required | Enum | `"pscatid"` — the PlayShakespeare.com category ID; `"psid"` — the PlayShakespeare.com item ID. |

Text content: The numeric ID.

---

## 12. Cast List (castList)

The cast list (`<castList>`) contains the dramatis personae. Its structure differs significantly between standard PS editions and historical editions.

### `<castList>`

Container for all cast entries.

| Attribute | Required | Type | Description |
|---|---|---|---|
| `playtitle` | Optional | String | The play title, for display in the cast list heading. |

### 12.1 Standard PS Edition Cast Items

### `<castItem>`

Represents a single character in the cast. In standard editions, this contains rich metadata.

| Attribute | Required | Type | Description |
|---|---|---|---|
| `gender` | Required | Enum | Character gender. Values: `male`, `female`, `horse`, `dog`, `bear`, `lion`, `snake`, `asps`, `crocodile`. |
| `id` | Required | UUID | A unique UUID for this character, consistent across editions of the same play. |
| `category` | Required | Enum | Role size category. Values: `major`, `supporting`, `minor`, `ensemble`, `extra`, `animal`. |
| `archetype` | Optional | Enum | Narrative archetype. Values: `hero`, `villain`, `clown`, `lover`. |
| `death` | Optional | Enum | `"yes"` if this character dies in the play. |

Child elements of `<castItem>` (standard edition):

| Element | Description |
|---|---|
| `<role>` | Character name and short identifier. |
| `<persaliases>` | Container for alternate names/identities. |
| `<roleDesc>` | Character description. May contain `<note>` for extended text visible only to registered users. |
| `<languages>` | Languages spoken by the character. Contains `<language>` elements. |
| `<statistics>` | Character-level statistics. |
| `<persscenes>` | List of scenes the character appears in. |
| `<performers>` | Known historical performers of this role. |

### `<role>`

The character's name. Used both in `<castItem>` and in `<persaliases>`.

| Attribute | Required | Type | Description |
|---|---|---|---|
| `short` | Required | String | The abbreviated speaker tag used in `<speaker>` elements (e.g., `"HAM."`, `"1. CLO."`). |
| `numberOfLines` | Optional | Integer | Total lines for this character. |
| `numberOfVerseLines` | Optional | Integer | Verse lines. |
| `numberOfProseLines` | Optional | Integer | Prose lines. |
| `numberOfLyricsLines` | Optional | Integer | Lyric lines. |
| `nameChange` | Optional | Enum | Reason for alias. Values: `"disguise"`, `"ghost"`, `"accession"`. |

Text content: The full character name (e.g., "Hamlet", "Claudius, King of Denmark").

### `<persaliases>`

Container for alternate names or identities for a character (disguises, multiple characters speaking together, title changes). Contains one or more `<role>` elements.

### `<roleDesc>`

A prose description of the character. May contain:
- Plain text
- `<note>` — Extended description visible only to Pro/Registered users (inline within the `<roleDesc>` text).

### `<language>` (within `<languages>`)

A language spoken by the character.

| Attribute | Required | Type | Description |
|---|---|---|---|
| `short` | Required | String | BCP 47 language code (e.g., `"en"`, `"la"`, `"fr"`). |

Text content: The full language name (e.g., "English", "Latin").

### Character-Level `<statistics>`

Within `<castItem>`, the `<statistics>` element contains:

```xml
<statistics>
  <lines numberOfLines="1099" numberOfVerseLines="885"
         numberOfProseLines="214" numberOfLyricsLines="0" />
  <words>
    <word totalCharacter="239" totalPlay="547">I</word>
    ...
  </words>
  <speeches>
    <longestspeech scene="2.2" line="361">466</longestspeech>
  </speeches>
</statistics>
```

**`<lines>`** (self-closing): Counts of lines by form.

| Attribute | Description |
|---|---|
| `numberOfLines` | Total lines. |
| `numberOfVerseLines` | Verse lines. |
| `numberOfProseLines` | Prose lines. |
| `numberOfLyricsLines` | Lyric/song lines. |

**`<word>`**: A frequently used word for this character.

| Attribute | Description |
|---|---|
| `totalCharacter` | Number of times this word appears in this character's speeches. |
| `totalPlay` | Number of times this word appears in the entire play. |

Text content: The word itself.

**`<longestspeech>`** (within `<speeches>`): Location of the character's longest speech.

| Attribute | Description |
|---|---|
| `scene` | Act.scene notation (e.g., `"2.2"`). |
| `line` | Scene-level line number where speech begins. |

Text content: Word count of the longest speech.

### `<persscenes>`

Container listing all scenes in which the character appears.

| Attribute | Required | Type | Description |
|---|---|---|---|
| `numberOfScenes` | Optional | Integer | Total count of scenes. |

### `<persscene>`

A single scene appearance entry.

| Attribute | Required | Type | Description |
|---|---|---|---|
| `numberOfLines` | Optional | Integer | Lines spoken in this scene. |
| `numberOfVerseLines` | Optional | Integer | Verse lines in this scene. |
| `numberOfProseLines` | Optional | Integer | Prose lines in this scene. |
| `numberOfLyricsLines` | Optional | Integer | Lyric lines in this scene. |
| `numberOfAsides` | Optional | Integer | Number of asides in this scene. |
| `numberOfSoliloquies` | Optional | Integer | Number of soliloquies in this scene. |
| `numberOfWords` | Optional | Integer | Word count in this scene. |
| `nameChange` | Optional | Enum | `"disguise"`, `"ghost"`, or `"accession"` if character appears under a different name in this scene. |
| `death` | Optional | String | Description of how the character dies in this scene (e.g., `"stabbed and poisoned"`). |

Text content: Act.scene notation (e.g., `"1.2"`, `"3.4"`). May also be a textual title like a prologue scene name.

### `<performers>`

Contains historical performance records for this character role.

### `<performer>`

A single documented performer.

| Attribute | Required | Type | Description |
|---|---|---|---|
| `evidence` | Optional | Enum | `"documented"` or `"likely"`. |

Child elements: `<actor>` (performer name), `<company>` (company name), `<theatre>` (venue name).

### 12.2 Historical Edition Cast Items

In historical editions (`first-folio`, `first-quarto`, etc.), `<castItem>` has only:
- `gender` attribute
- `category` attribute (always `"minor"` in observed data)
- `id` attribute (UUID, matching the standard edition)
- `<role short="...">` — character name and abbreviated tag
- `<persaliases>` — containing `<role short="...">` elements with no text content, listing all spelling variants for the character's abbreviated name in that edition

**Example (historical edition):**
```xml
<castItem gender="male" category="minor" id="91d29aa8-e85f-4d04-9a40-bb85c88d1e35">
  <role short="HAM.">Hamlet</role>
  <persaliases>
    <role short="Ham"/>
    <role short="Ha."/>
    <role short="Ham."/>
    <role short="Hamlet."/>
  </persaliases>
</castItem>
```

---

## 13. Play Structure: Acts, Scenes, Prologues, Epilogues

### `<act>`

One act of the play.

| Attribute | Required | Type | Description |
|---|---|---|---|
| `num` | Required | Integer | Act number (1–5 typically). |
| `numberOfWords` | Optional | Integer | Total word count for this act. |
| `corresp` | Optional | String | Cross-reference ID for historical editions (e.g., `"act-1"`). |

### `<acttitle>`

The display title for the act (e.g., "Act 1", or the original Latin title in historical editions).

| Attribute | Required | Type | Description |
|---|---|---|---|
| `id` | Optional | String | Used in folios/quartos for menu navigation (e.g., `"scene1_1"`). |
| `rend` | Optional | Enum | `"borders"` to render with decorative border lines; `"word"` to show only the text without borders. |

### `<scene>`

One scene within an act.

| Attribute | Required | Type | Description |
|---|---|---|---|
| `actnum` | Optional | Integer | The act number this scene belongs to (same as the parent `<act>` `num` value). |
| `num` | Optional | Integer | Scene number within the act. |
| `minutesRunning` | Optional | Integer | Estimated running time in minutes. |
| `numberOfProseWords` | Optional | Integer | Prose word count. |
| `numberOfVerseWords` | Optional | Integer | Verse word count. |
| `numberOfLines` | Optional | Integer | Total line count. |
| `corresp` | Optional | String | Cross-reference ID for historical editions (e.g., `"scene-1-1"`). |

Child elements within `<scene>` (standard editions):

| Element | Description |
|---|---|
| `<scenetitle>` | Display title of the scene. |
| `<scenelocation>` | Location description for the scene, with `id` = the `<placeName id>` of its entry in the locations index (§8). Empty, and without an id, for a prologue, chorus or induction section with no place (e.g. *The Winter's Tale* 4.1, Time); an induction with a place (*The Taming of the Shrew*) has both. Historical editions carry no id (they have no index). |
| `<scenetime>` | Time setting (e.g., "At midnight."). |
| `<scenepersonae>` | List of characters in this scene. |
| `<scenelanguage>` | Languages used in this scene (with nested `<language>` and `<statistics>`). |
| `<desc>` | Prose description/synopsis of the scene's action. |
| `<stage>` | Stage direction. |
| `<sp>` | A character speech. |

### `<scenetitle>`

The display title for a scene. In standard PS editions this is typically present in every `<scene>`. In first_folio_editions files, `<scenetitle>` is **not required** — its absence is valid and should not be flagged.

| Attribute | Required | Type | Description |
|---|---|---|---|
| `type` | Optional | Enum | `"act-title"` for folio/quarto titles that double as act and scene markers; `"prologue"` for prologue scene titles; `"epilogue"` for epilogue scene titles. |
| `idName` | Optional | String | Identifier for prologue scenes: `"Prologue Scene 1"`, `"Prologue Scene 2"`, etc. |

### `<scenepersonae>`

Container for character entries within a scene. Must contain at least one `<scenepersona>`.

### `<scenepersona>`

One character in a scene.

| Attribute | Required | Type | Description |
|---|---|---|---|
| `short` | Optional | String | The abbreviated character tag (e.g., `"KING."`, `"1. GENT."`). |

Text content: Full character name.

### `<scenelanguage>`

Languages present in the scene. Contains:
- `<language short="...">` elements (same structure as in `<castItem>`)
- `<statistics>` containing a `<words>` block of most common words in this scene

Word statistics within `<scenelanguage>/<statistics>/<words>`:
```xml
<word totalScene="35" totalPlay="505">it</word>
```

| Attribute | Description |
|---|---|
| `totalScene` | Occurrences in this scene. |
| `totalPlay` | Occurrences in the entire play. |

### `<prologue>`

A prologue speech block, appearing within `<act>` at the same level as `<scene>`. Attributes are identical to `<scene>`:

| Attribute | Description |
|---|---|
| `actnum` | Act number this prologue introduces. |
| `num` | Always `0`. |
| `minutesRunning` | Estimated running time. |
| `numberOfProseWords` | Prose word count. |
| `numberOfVerseWords` | Verse word count. |
| `numberOfLines` | Total line count. |

Contains same child elements as `<scene>`: `<scenetitle type="prologue">`, `<scenepersonae>`, `<scenelanguage>`, `<desc>`, `<stage>`, `<sp>`.

### `<epilogue>`

An epilogue speech block, appearing after all `<act>` elements at the top level of `<play>`. Attributes same as `<prologue>`.

Contains `<scenetitle type="epilogue">`, `<scenepersonae>`, `<scenelanguage>`, `<desc>`, `<stage>`, `<sp>`.

### `<finis>`

Optional closing statement at the end of a work. Used in historical editions and occasionally in standard editions. Not required — its absence is not an error in either play-type FF files or main play files.

| Attribute | Required | Type | Description |
|---|---|---|---|
| `rend` | Optional | Enum | `"word"` to display only the word without border lines. |

Contains `<finistitle>` — the finis text (e.g., "FINIS."). May contain `<emph>` for italic formatting.

### `<actfinis>`

Used within an `<act>` to indicate a closing statement at the end of an individual act (in historical editions).

---

## 14. Dialogue: Speeches and Lines

### `<sp>` (Speech)

The wrapper for a single character's speech. Contains one `<speaker>` and one or more lines. Lines may be wrapped in `<lg>` groups (when modern translations are present) or appear as direct `<l>` children.

| Attribute | Required | Type | Description |
|---|---|---|---|
| `id` | Optional | UUID | Unique identifier for this speech, consistent across editions. |
| `type` | Optional | Enum | `"soliloquy"` or `"aside"`. |
| `alias` | Optional | String | The alternate abbreviated name used by a character speaking under a different identity or when two characters speak simultaneously. |
| `rend` | Optional | Enum | `"parens"` to wrap the entire speech in parentheses. |

**Note:** `<lg>` wrappers are used when modern translation lines (`<l variant="modern">`) are present, pairing each original line with its translation. When no translations are available (e.g., historical editions, apocrypha with `trans="no"`, and some standard plays), `<sp>` contains `<l>` elements directly without `<lg>` wrappers.

### `<speaker>`

The abbreviated speaker name.

| Attribute | Required | Type | Description |
|---|---|---|---|
| `long` | Optional | String | The full character name (e.g., `"Barnardo"`). |
| `alias` | Optional | String | Former name of the character (for name changes), or abbreviation when multiple characters speak simultaneously. |
| `short` | Optional | String | Used in historical editions in place of `long`. The abbreviated form matching the `<role short>` value. |
| `rend` | Optional | Enum | `"hidden"` to hide the name (folios/quartos where it doesn't appear in the original); `"smallcaps"` to render in small caps; `"center"` to center-align (historical editions). |

Text content: The abbreviated speaker name as it appears in the text (e.g., `"BAR."`, `"KING."`, `"1. CLO."`).

### `<lg>` (Line Group)

A grouping of lines. In standard PS editions, each `<l>` is wrapped in its own `<lg>` to allow pairing with a `<l variant="modern">` translation. In sonnets and poems, `<lg>` represents structural units (quatrain, couplet, stanza).

| Attribute | Required | Type | Description |
|---|---|---|---|
| `type` | Optional | Enum | In poems/sonnets: `"quatrain"`, `"couplet"`, `"stanza"`. |
| `num` | Optional | Integer | Sequential number of the unit (for quatrains in sonnets). |
| `id` | Optional | UUID | Unique identifier (used in poem stanzas). |

**Standard play structure:**
```xml
<sp id="...">
  <speaker long="Barnardo">BAR.</speaker>
  <lg>
    <l gn="1" n="1" form="verse">Who's there?</l>
    <l variant="modern">Who goes there?</l>
  </lg>
</sp>
```

**Song/lyric structure:**
```xml
<sp id="...">
  <speaker long="Ariel">ARI.</speaker>
  <lg>
    <l gn="478" n="376" form="lyric" rend="indent(1)">Come unto these yellow sands,</l>
    <l variant="modern">Come to these yellow shores,</l>
  </lg>
</sp>
```

### `<l>` (Line)

A single line of text (verse, prose, lyric, or rhyme).

| Attribute | Required | Type | Description |
|---|---|---|---|
| `gn` | Optional | Integer or Decimal | Global line number for this line within the entire play. Unique per play. Stage direction global numbers use decimal notation (e.g., `"1322.01"`). |
| `n` | Optional | Integer or Decimal | Scene-level line number. Shared lines use the same integer with different iamb/rend values. |
| `form` | Optional | Enum | Line form. Values: `"verse"`, `"prose"`, `"rhyme"`, `"lyric"`. |
| `rend` | Optional | String | Visual rendering hint. `"indent(N)"` where N is 0–9 indicating syllable offset for shared lines; `"indent"` for a single paragraph indent. |
| `iamb` | Optional | Integer | Syllable count value for verse lines, indicating how many syllables precede this line in a shared line (used with `rend="indent(N)"`). |
| `order` | Optional | Enum | Position for dropcap formatting: `"first"`, `"second"`, `"third"`, `"fourth"`. |
| `variant` | Optional | Enum | `"modern"` for modern English translation lines. |
| `lb` | Optional | Integer | Line break count (used for long prose passages that span multiple print lines). |
| `rhyme` | Optional | String | Rhyme scheme letter (e.g., `"a"`, `"b"`, `"g"`). Used in sonnets and poems. |
| `lyric` | Optional | String | Identifies when a character is singing or incanting (see also `form="lyric"`). |
| `part` | Optional | Enum | `"m"` for middle part of a shared line (TEI-compatible). |

**Modern translation lines** appear immediately after the original line within the same `<lg>`:
```xml
<lg>
  <l gn="1" n="1" form="verse">Who's there?</l>
  <l variant="modern">Who goes there?</l>
</lg>
```

### `<recite>`

Identifies a line or passage where a character is reading aloud or reciting text. Wraps the read text within a `<l>` element.

**Example:**
```xml
<l gn="324" n="1" form="prose" lb="2">
  <recite>"They met me in the day of success..."</recite>
</l>
```

### `<song>` (within a speech)

The wrapper for song lines within a speech. Same structure as `<sp>` but indicates singing. Contains `<speaker>` and `<lg>/<l>` elements with `form="lyric"`.

---

## 15. Stage Directions

Stage directions encode character action, movement, and production notes.

### 15.1 Standard Edition Stage Directions

### `<stage>`

Container for a stage direction. Must contain a `<dir>` element and typically an `<action>` element.

| Attribute | Required | Type | Description |
|---|---|---|---|
| `sgn` | Optional | Decimal | Global stage direction number (decimal notation: previous line's `gn` + two-digit sequential suffix, e.g., `"1322.01"`). |
| `sn` | Optional | Decimal | Scene-level stage direction number. |
| `rend` | Optional | Enum | Visual alignment: `"center"`, `"alignright"`, `"coronation"`. |

Stage directions can appear:
- Between speeches (at scene level)
- Within a `<sp>` between `<speaker>` and `<lg>` elements (e.g., for read actions)

### `<dir>`

The actual stage direction text. May contain inline markup such as `<term>`, `<foreign>`, and `<name>`.

### `<action>`

Structured encoding of a stage direction action.

| Attribute | Required | Type | Description |
|---|---|---|---|
| `type` | Required | Enum | Type of action. See [Known Action Types](#225-action-types). |
| `offstage` | Optional | Enum | `"true"` if the action occurs offstage. |

Contains `<actor>` and/or `<recipient>` elements.

### `<actor>` (within `<stage>/<action>`)

The character performing the action.

| Attribute | Required | Type | Description |
|---|---|---|---|
| `short` | Optional | String | Abbreviated character name. |
| `long` | Optional | String | Full character name. |

Text content: The abbreviated character name.

### `<recipient>` (within `<stage>/<action>`)

The character receiving or being acted upon.

| Attribute | Required | Type | Description |
|---|---|---|---|
| `short` | Optional | String | Abbreviated character name. |
| `long` | Optional | String | Full character name. |

Text content: The abbreviated character name.

### `<death>` (within `<action>`)

When `<action type="death">` is used, a `<death>` element can specify the manner of death.

| Attribute | Required | Type | Description |
|---|---|---|---|
| `cause` | Optional | String | Cause or manner contributing to death (e.g., `"treason"`, `"suicide"`). |

Text content: Method of death (e.g., `"stabbing"`, `"poisoning"`, `"drowning"`).

**Known death methods (from spec):** poisoning, stabbing, suicide, grief, hanging, beheading, illness, eaten by a bear, in battle, old age, treason, drowning, suffocation, burned alive, burned at the stake, struck by lightning, jump from castle, insanity, murdered, murdered in sleep, axe, lynching, buried up to his neck, limb amputation, cannonball in face, concussion, arrow in the neck, thrown from a horse.

**Stage direction example:**
```xml
<stage sgn="0.01" sn="0.01">
  <dir>Enter Barnardo and Francisco, two sentinels, meeting.</dir>
  <action type="enter">
    <actor>BAR.</actor>
    <actor>FRAN.</actor>
  </action>
</stage>
```

**Death example:**
```xml
<stage sgn="3436.01" sn="320.01">
  <dir>King dies.</dir>
  <action type="death">
    <actor>KING.</actor>
    <death cause="poisoning">stabbing</death>
  </action>
</stage>
```

### 15.2 Historical Edition Stage Directions

In historical (folio/quarto) editions, `<stage>` is a simple text element:

```xml
<stage sgn="0.01" sn="0.01" rend="center">Enter Barnardo and Francisco two Centinels.</stage>
<stage sgn="19.01" sn="19.01" rend="right">Exit Fran.</stage>
```

No `<dir>` or `<action>` child elements are used in historical editions.

---

## 16. Poem Structure

### `<poemdescription>`

An introductory description of the poem (not to be confused with per-stanza `<desc>` in `<poembody>`). Contains `<title>` and `<l>` elements.

### `<poemintro>`

The front matter of a poem (e.g., dedication, epigraph). Contains:
- `<intro>` — an introductory phrase (e.g., Latin epigraph). Contains `<l>` elements.
- `<dedication>` — the dedication text. Contains `<l>` elements and `<dedauthor>`.

### `<intro>`

A subsection of `<poemintro>` for introductory text such as an epigraph. Contains `<l>` elements with `gn` attributes.

### `<dedication>`

A subsection of `<poemintro>` for the dedication. Contains `<l>` elements with `gn` attributes and a `<dedauthor>` element.

### `<dedauthor>`

The author signature at the end of a dedication.

### `<poembody>`

The main body of a poem, containing the poem's stanzas.

Child elements:
- `<desc>` — a prose description with optional `corresp` attribute (e.g., `corresp="stanzas-1-10"`) and optional `<lineref>` inline.
- `<lg type="stanza" num="N" id="...">` — a stanza.

### `<desc>` (within `<poembody>` or `<scene>`)

A prose description or synopsis. In `<poembody>`, may have:

| Attribute | Required | Type | Description |
|---|---|---|---|
| `corresp` | Optional | String | Identifies which stanzas this description covers (e.g., `"stanzas-1-10"`). |

May contain `<lineref>` inline.

### `<lineref>`

Used within `<desc>` to indicate line reference labels (e.g., "Stanzas 1-10 (Lines 1-60):").

### Poem `<lg>` Structure

```xml
<lg type="stanza" num="1" id="63f08700-...">
  <lg>
    <l gn="7" n="1" rhyme="a" form="verse">Even as the sun...</l>
    <l variant="modern">Just as the sun...</l>
  </lg>
  <lg>
    <l gn="8" n="2" rhyme="b" form="verse">Had ta'en his last leave...</l>
    <l variant="modern">Bid its final farewell...</l>
  </lg>
  <lg type="couplet">
    <lg>
      <l gn="11" n="5" rhyme="c" rend="indent(2)" form="verse">Sick-thoughted Venus...</l>
      <l variant="modern">Love-sick Venus...</l>
    </lg>
  </lg>
</lg>
```

---

## 17. Sonnet Structure

### `<sonnets>`

Container for all sonnets in the sonnets file.

### `<sonnet>`

A single sonnet.

| Attribute | Required | Type | Description |
|---|---|---|---|
| `num` | Required | Integer | Sequential number (1–154). |
| `chronnum` | Optional | Integer | Chronological ordering number. |
| `id` | Optional | UUID | Unique identifier for this sonnet. |

Child elements:
- `<desc>` — Prose description of the sonnet's theme/argument.
- `<themes>` — Container for `<theme>` elements.
- `<lg type="quatrain" num="1">` — First quatrain.
- `<lg type="quatrain" num="2">` — Second quatrain.
- `<lg type="quatrain" num="3">` — Third quatrain.
- `<lg type="couplet">` — Closing couplet.

### `<themes>` / `<theme>`

`<themes>` contains one or more `<theme>` elements (text content only, e.g., "death", "fair youth", "procreation").

### Sonnet `<lg>` Internal Structure

Each quatrain/couplet `<lg>` contains nested `<lg>` elements, each wrapping one original line and its modern translation:

```xml
<lg type="quatrain" num="1">
  <lg>
    <l gn="1" n="1" rhyme="a" form="verse" iamb="10">From fairest creatures...</l>
    <l variant="modern">We want beautiful people to reproduce,</l>
  </lg>
  <lg>
    <l gn="2" n="2" rhyme="b" form="verse" iamb="10">That thereby beauty's rose...</l>
    <l variant="modern">So beauty will never die,</l>
  </lg>
  ...
</lg>
<lg type="couplet">
  <lg>
    <l gn="13" n="13" rend="indent(2)" rhyme="g" form="verse" iamb="10">Pity the world...</l>
    <l variant="modern">Take pity on the world...</l>
  </lg>
  ...
</lg>
```

Note: Couplet lines conventionally use `rend="indent(2)"`.

---

## 18. Inline Markup and Formatting

These elements appear within `<l>`, `<dir>`, `<roleDesc>`, `<desc>`, and similar text-bearing elements.

### `<term>`

A word linked to the PlayShakespeare.com glossary ("Shakespeare's Words").

| Attribute | Required | Type | Description |
|---|---|---|---|
| `id` | Required | Integer | Primary glossary entry ID. |
| `id2` | Optional | Integer | Secondary glossary entry ID. |
| `id3` | Optional | Integer | Tertiary glossary entry ID. |
| `word` | Required | String | Display version of the term. |
| `word2` | Optional | String | Display version of secondary term. |
| `word3` | Optional | String | Display version of tertiary term. |

Text content: The word as it appears in the text.

**Example:** `<term id="47947" word="unfold">unfold</term>`

### `<name>`

Marks a named entity in the text. `<name>` records *what* the words are; it carries no
formatting of its own. Appearance is recorded separately in `rend`, so the same tag serves
the modern editions (where names are set in roman) and the historical editions (where the
original often sets them in italic).

| Attribute | Required | Type | Description |
|---|---|---|---|
| `type` | Required | Enum | Entity type. Values: `"title"`, `"person"`, `"deity"`, `"religious"`, `"historical"`, `"place"`, `"song"`. |
| `subtype` | Optional | String | Further classification. For `"deity"`: `"greek-roman"`, `"Roman"`. For `"religious"`: `"biblical"`. For `"historical"`: `"folklore"`. |
| `rend` | Optional | Enum | How the name is set, where that differs from its surroundings. `"italic"` or `"noitalic"`. See the rules below. |
| `role` | Optional | String | In `<publicationStmt>`, used to mark the editor's role (e.g., `role="editor"`). |

#### `rend` values

A name inherits the style of the text around it. `rend` is used only where the name is set
differently from that text.

| Value | Meaning | Typical use |
|---|---|---|
| *(absent)* | The name looks like the text around it. | Names in the modern editions. Names inside historical stage directions, which are already italic. Names in header blocks (`<publicationStmt>`, `<listBibl>`, `<performances>`). |
| `"italic"` | The name is set in italic inside roman text. | Names in the verse and prose of the historical editions, where the original prints them in italic. Every `type="title"` and `type="song"` (see below). |
| `"noitalic"` | The name is set in roman inside italic text. | A name the original prints in roman inside an italic stage direction, an italic letter, or a character description. |

`rend` is a statement about the source, not a request to the stylesheet. In the historical
editions it records what the printer did; the stylesheets follow it. In the modern editions no
name carries `rend` except titles and songs.

#### Titles and songs

`type="title"` and `type="song"` always take `rend="italic"`, in every file type and in every
block (dialogue, synopsis, notes, bibliography, the `<songs>` index). Titles of works and of
songs are italic by editorial convention, not by the typography of any one source, and the
attribute makes that explicit rather than leaving it to the stylesheet to infer from `type`.
This holds even where the surrounding text is already italic, such as a song named inside a
historical stage direction: the attribute is kept for consistency, and the stylesheet shows the
title the same as the text around it.

```xml
<l gn="1419" n="354" form="prose">Can you play <name type="title" rend="italic">&#8220;The Murder of Gonzago&#8221;</name>?</l>
<name type="song" rend="italic">Come Away</name>
```

#### Partly italic names (historical editions)

The tag always covers the whole name, even when the original sets part of it differently.
The part that differs is marked inside the name with `<emph>`:

- a roman initial inside an italic name: `<name type="person" rend="italic"><emph rend="noitalic">H</emph>amlet</name>`
- a roman plural or possessive ending: `<name type="person" rend="italic">Hamlet<emph rend="noitalic">s</emph></name>`
- an italic initial inside a roman name: `<name type="person"><emph>H</emph>amlet</name>`

Do not start the tag after the initial or end it before the ending (`P<name>roximus</name>`,
`<name>Hamlet</name>s`). A tag that covers only the italic letters is a formatting tag, and the
name it holds is not the name.

**Examples:**
```xml
<!-- modern edition: no rend -->
<l gn="12" n="12">Well, good night. If you do meet <name type="person">Horatio</name> and <name type="person">Marcellus</name>,</l>

<!-- historical edition, italic name in roman verse -->
<l gn="12" n="12">Well, goodnight. If you do meet <name type="person" rend="italic">Horatio</name> and</l>

<!-- historical edition, stage direction: the direction is italic, the names follow it -->
<stage sgn="14.01" sn="14.01" rend="center">Enter <name type="person">Horatio</name>, and <name type="person">Marcellus</name>.</stage>

<!-- historical edition, stage direction with a name the printer set in roman -->
<stage sgn="390.02" sn="0.01" rend="center">Enter <name type="person" rend="noitalic">Hamlet</name>.</stage>

<!-- other types -->
<name type="deity" subtype="greek-roman">Zeus</name>
<name type="deity" subtype="Roman">Goddess of Love</name>
<name type="religious" subtype="biblical">Moses</name>
<name type="historical">Hostilius</name>
<name type="historical" subtype="folklore">Merlin</name>
<name type="place">Ireland</name>
```

### `<date>` (inline)

A date reference within spoken text.

| Attribute | Required | Type | Description |
|---|---|---|---|
| `type` | Required | Enum | `"holiday"` for holiday references. |
| `when` | Optional | ISO date | Date in `YYYY-MM-DD` or `--MM-DD` (omitting year) format. |
| `subtype` | Optional | Enum | `"Christian"` or `"Roman"`. |

**Example:**
```xml
<date type="holiday" subtype="Christian" when="--09-29">Michaelmas</date>
```

### `<placeName>`

A place name reference within spoken text.

| Attribute | Required | Type | Description |
|---|---|---|---|
| `type` | Required | String | Type of place: `"city"`, `"country"`, `"monument"`, `"residence"`, etc. |
| `xml:lang` | Optional | BCP 47 | Language of the place name. |

**Example:** `<placeName type="city" xml:lang="it">Cimitero Acattolico</placeName>`

### `<foreign>`

Foreign language text within the dialogue or stage directions.

| Attribute | Required | Type | Description |
|---|---|---|---|
| `xml:lang` | Required | BCP 47 | Language code. |

**Supported language codes:** `la` (Latin), `fr` (French), `it` (Italian), `nl` (Dutch), `es` (Spanish), `el` (Greek), `cy` (Welsh), `gd` (Scottish Gaelic), `de` (German), `ga` (Irish/Irish Gaelic), `art` (Gibberish/custom).

### `<emph>`

Apply or remove italic formatting.

| Attribute | Required | Type | Description |
|---|---|---|---|
| `rend` | Optional | Enum | `"noitalic"` to render as normal (removes default italic). `"ls8"` and similar letter-spacing values may appear in historical editions. |

Default behavior (no `rend`): Renders in italics.

`<emph>` is for italic that is not a name: foreign words, letters, mottoes, quoted matter.
Where the italic text is a proper name, use `<name rend="italic">` instead, so the entity is
recorded and the italic with it. Inside a `<name>`, `<emph rend="noitalic">` marks the letters
the original sets in roman (an initial, a plural or possessive ending); see `<name>`.

### `<bold>`

Apply bold formatting.

| Attribute | Required | Type | Description |
|---|---|---|---|
| `rend` | Optional | Enum | `"nobold"` to remove bold. |

### `<lb />`

A manual line break, used where the source material indicates a line break. Self-closing. No attributes.

### `<nolb>`

Prevent a line or word break for a specific word or phrase. No attributes.

### `<dropcap>`

An initial drop capital letter at the beginning of a speech (used primarily in historical editions).

| Attribute | Required | Type | Description |
|---|---|---|---|
| `type` | Required | Enum | Style: `"floral"` or `"regular"`. |
| `size` | Optional | Enum | Size class. For `"regular"`: `"small"` (2 lines), `"medium"` (3 lines). For `"floral"`: `"xsmall"` (3 lines), `"small"` (4 lines), `"medium"` (5 lines), `"large"` (7 lines). |
| `render` | Optional | Enum | Extra spacing below: `"sp1"` (1 line), `"sp2"` (2 lines), `"sp3"` (3 lines), `"reflowable"`. |

### `<char>`

An alternative character form using a special ligature or glyph.

| Attribute | Required | Type | Description |
|---|---|---|---|
| `value` | Required | String | The ASCII equivalent letter (e.g., `"E"`). |

Text content: The special glyph entity (e.g., `&#57358;`).

### `<swash>`

A swash glyph alternative for letters (used in historical editions for decorative letterforms).

| Attribute | Required | Type | Description |
|---|---|---|---|
| `rend` | Optional | String | HTML entity for the alternate glyph to show instead of the regular letter (e.g., `rend="&#57359;"`). |

Text content: The regular letter character.

### `<choice>` / `<orig>` / `<reg>`

Used to encode original vs. regularized forms of special characters (primarily in historical editions).

```xml
<choice>
  <orig>&#57358;</orig>
  <reg type="unicode">E</reg>
  <reg type="ascii">E</reg>
</choice>
```

`<reg>` has a `type` attribute: `"unicode"` or `"ascii"`.

### `<missing>`

Identifies content that is presumed missing from the original text. No attributes documented.

---

## 19. Foreign Language Tags

The `<foreign>` element uses BCP 47 language codes:

| Code | Language |
|---|---|
| `la` | Latin |
| `fr` | French |
| `it` | Italian |
| `nl` | Dutch |
| `es` | Spanish |
| `el` | Greek |
| `cy` | Welsh |
| `gd` | Scottish Gaelic |
| `de` | German |
| `ga` | Irish / Irish Gaelic |
| `art` | Gibberish (custom/artificial) |

---

## 20. First Folio / Quarto / Historical Editions Format

### 20.1 Overview and File Location

Historical edition files are located in `/plays/first_folio_editions/`. As of 2026-03-23 there are 87 files covering:

| Variant | Count | Description |
|---|---|---|
| `first-folio` | 36 | First Folio of 1623 |
| `first-quarto` | 31 | First Quarto editions |
| `third-folio` | 7 | Third Folio of 1664 |
| `second-quarto` | 6 | Second Quarto editions |
| `manuscript` | 4 | Manuscript copies |
| `second-octavo` | 1 | Second Octavo editions |
| `first-octavo` | 1 | First Octavo editions |
| `fourth-quarto` | 1 | Fourth Quarto editions |

All files use the XSL stylesheet `../xsl/folios-and-quartos.xsl` (not `plays.xsl`).

Historical editions are **companion files** to the main PS edition files — they share character UUIDs with the corresponding main play file and are cross-referenced via `corresp` attributes. They are not replacements or supplements in the editorial sense; they represent distinct source texts encoded in a simplified schema focused on faithful transcription of the original.

**Speech matching across editions.** The `<sp id>` UUID is shared between a historical
edition and its PlayShakespeare edition so that Compare View can keep the two texts in step. The
match is editorial, not mechanical: the editions can be nearly identical, differ in detail, or
overlap very little (*The Taming of A Shrew* against *The Taming of the Shrew*, *King Leir*
against *King Lear*). The same lines may be given to a different speaker, gathered into one
speech in one edition and spread across several with stage directions between them in the
other, or paraphrased rather than repeated. A matching id therefore means "this is the
corresponding passage", and a speaker prefix that differs from the modern text is not by itself
an error. Checking a match needs a reading of the text, not a text comparison.

**Speaker tags in historical editions.** `<speaker short="…">` holds the normalised tag that is
looked up in the edition's own `<castList>` (a `<role short>` or a `<persaliases>` entry); the
element text keeps the printed prefix. A tag that is in no cast entry breaks highlighting and
the speaker filter. When the printed prefix is ambiguous or belongs to another character
(Hamlet Q1 prints "2." for both Barnardo and the Second Clown; Measure for Measure F1 gives the
Boy's song to "Moth"), the `short` is resolved against the PlayShakespeare edition through the
shared `<sp id>`, and the printed form stays as the element text. Group prefixes that the
PlayShakespeare edition carries as aliases (`ALL QUEENS.`, `BOTH WIT.`, `CHIL.`) are added as
aliases on the same cast items; a character the historical cast list lacks is added with the
PlayShakespeare uuid. A bare `ALL.` stays unmapped unless the PlayShakespeare edition itself
lists `ALL.` as an alias (Locrine, Sejanus).

**Manuscripts.** The four `variant="manuscript"` editions (*Sir Thomas More*, *The Second
Maiden's Tragedy*, *To the Queen*, *Shall I Die?*) are facsimile images of handwritten pages.
They are deliberately absent from the search index (`index_fts.db`), because there is no text
to index.

### 20.2 Top-Level File Structure

```xml
<?xml version="1.0" encoding="UTF-8"?>
<?xml-stylesheet type="text/xsl" href="../xsl/folios-and-quartos.xsl"?>

<play variant="first-folio" unique="hamlet">
  <titleStmt>...</titleStmt>
  <authors>...</authors>
  <edition>First Folio of 1623</edition>
  <fileDesc>...</fileDesc>
  <castList playtitle="Hamlet">...</castList>
  <act num="1" corresp="act-1">
    <acttitle>...</acttitle>
    <scene actnum="1" num="1" corresp="scene-1-1">...</scene>
    <sceneref actnum="1" num="4" corresp="scene-1-4">...</sceneref>
  </act>
  <actref num="3" corresp="act-3">
    <sceneref actnum="3" num="1" corresp="scene-3-1">...</sceneref>
  </actref>
  <finis>
    <finistitle>FINIS.</finistitle>
  </finis>
  <endpersonae>...</endpersonae>  <!-- if present -->
</play>
```

Poem-type historical editions (Venus and Adonis Q1, Rape of Lucrece Q1, etc.) use `<poemintro>` and `<poembody>` instead of acts and scenes, matching the pattern of the standard `<poem>` files. Manuscript files may include a `<manuscript>` description block.

### 20.3 Schema Differences from Standard PS Editions

Historical edition files deliberately omit the analytical layer present in standard PS editions:

| Feature | Standard (PS) Edition | Historical Edition |
|---|---|---|
| Root element | `<play variant="ps">` | `<play variant="first-folio">` etc. |
| XSL stylesheet | `plays.xsl` | `folios-and-quartos.xsl` |
| `<titleStmt>` | Full with common/abbr/translated titles | Only `type="short"` and `type="main"`; `<title type="main">` may contain `<lb/>` for original title-page line breaks |
| Editions block | `<editions>` with full publication history | Single `<edition>` element with plain-text label (e.g., `"First Folio of 1623"`) |
| Cast list | Rich: statistics, persscenes, roleDesc, performers | Minimal: `<role short="...">` and `<persaliases>` only |
| Cast item `category` | full range of values | Always `"minor"` or `"ensemble"` |
| Statistics | Play-level and character-level `<statistics>` blocks | Not present |
| Soliloquies index | `<soliloquies>` block | Not present |
| Songs index | `<songs>` block | Not present |
| `<longestspeech>` | Present | Not present |
| `<listBibl>` | Required | Not present |
| `<synopsis>` | Present | Not present |
| `<locations>` | Present | Not present |
| Speaker element | `<speaker long="...">` | `<speaker short="...">` |
| Line grouping | `<l>` inside `<lg>` | `<l>` direct inside `<sp>`, no `<lg>` |
| Modern translation | `<l variant="modern">` | Not present |
| Scene metadata | `<scenelocation>`, `<scenetime>`, `<scenepersonae>`, `<scenelanguage>` | Not present |
| `<scenetitle>` | Present in `<scene>` elements | Not required in `<scene>` elements; omission is valid |
| Stage directions | Structured `<stage>/<dir>/<action>` | Plain `<stage>` text element |
| `<dropcap>` | Not used | Used for the first letter of speeches |
| End matter | Not used | Optional `<endpersonae>` and optional `<finis>` |

### 20.4 `<edition>` (top-level, singular)

In historical edition files (not inside `<editions>`), a top-level `<edition>` element gives the edition description as plain text. It is a direct child of `<play>`, appearing after `<authors>`:

```xml
<edition>First Folio of 1623</edition>
<edition>First Quarto of 1603</edition>
<edition>Manuscript c. 1611</edition>
```

### 20.5 Cast List in Historical Editions

The `<castList>` in a historical edition contains `<castItem>` elements with the same UUID as the corresponding character in the main PS edition file. The structure is simplified:

```xml
<castItem gender="male" category="minor" id="91d29aa8-e85f-4d04-9a40-bb85c88d1e35">
  <role short="HAM.">Hamlet</role>
  <persaliases>
    <role short="Ham"/>
    <role short="Ha."/>
    <role short="Ham."/>
    <role short="Hamlet."/>
  </persaliases>
</castItem>
```

In `<persaliases>`, the `<role short="...">` elements list all spelling variants of the abbreviated speaker tag used in that specific edition. These may have no text content (just the `short` attribute). The `<role>` elements here do not carry statistics attributes.

`category` is always either `"minor"` or `"ensemble"` in historical edition castLists. `gender` is `"male"` or `"female"`. Neither `archetype` nor `death` attributes appear on historical edition castItems.

### 20.6 Scene Alignment: `<actref>`, `<sceneref>`, and `<prologueref>`

Historical editions often do not divide the text into the same act/scene structure as the modern PS edition. Three elements handle alignment:

**`<act>`** — used when the historical source has act division markers at roughly the same locations as the PS edition.

| Attribute | Required | Type | Description |
|---|---|---|---|
| `num` | Required | Integer | Act number. Also acceptable: `actnum` (valid alternative in first_folio_editions files). |
| `corresp` | Optional | String | Cross-reference to PS act (e.g., `"act-1"`). Omitted when no corresponding act exists in other editions. |

**Note:** The `actnum` attribute is a valid alternative to `num` on `<act>` elements in first_folio_editions files. Both forms identify the act number and are treated equivalently.

**`<actref>`** — used when the PS edition has an act division but the historical source does not. The span of text corresponding to the PS act is wrapped in `<actref>` without adding visible act structure.

| Attribute | Required | Type | Description |
|---|---|---|---|
| `num` | Required | Integer | The corresponding PS act number. Also acceptable: `actnum` (valid alternative in first_folio_editions files). |
| `corresp` | Optional | String | Cross-reference string (e.g., `"act-3"`). |

**Note:** The `actnum` attribute is a valid alternative to `num` on `<actref>` elements in first_folio_editions files.

Contains `<sceneref>` (not `<scene>`) elements.

**How the app's table of contents reads these (`shakespeare_FF.plist`).** The historical edition's menu shows a division printed in the facsimile — a `<scene>` with its `<scenetitle>` — under that printed title ("Scena Secunda."), with the modern number in parentheses after it when the two differ ("Scena Tertia. (Scene 2)"). A modern scene that the facsimile does not divide off — a `<sceneref>`, or a `<milestone type="start">` where a modern scene break falls inside a longer original scene — appears as "(Scene N)" in parentheses alone. So "(Scene 5)" after Cymbeline F1's four act-2 scenes is correct: modern editions split F1's Scena Quarta, and the milestone marks where. An act title may be shown either as the section name or as its first entry. Prologues, inductions and epilogues are not entries. When auditing the catalogue against the files, a parenthesised entry with no `<sceneref>` or `<milestone>` behind it, or an unparenthesised one with no `<scene>`, is the mismatch to flag; a different count alone is not.

**`<milestone>`** — two uses. With `type="start"` / `type="end"` and a `corresp`, a pair brackets the stretch of an original scene that modern editions divide off as a scene of their own (Cymbeline F1 2.4 → modern 2.5). Without a `type` (`<milestone actnum="5" num="2" />`), an empty marker at the point where a modern scene would fall that the edition has no text for at all (The Merry Wives Q1 5.1–5.4, The Spanish Tragedy Q1 3.13, Mucedorus Q1 1.1): it keeps the menu's "(Scene N)" entry and gives the Compare View a place to scroll to.

**`<sceneref>`** — used when the PS edition has scene divisions but the historical source does not, or when scene boundaries differ. Marks the span of text corresponding to a PS scene.

| Attribute | Required | Type | Description |
|---|---|---|---|
| `actnum` | Optional | Integer | The corresponding PS act number. |
| `num` | Optional | Integer | The corresponding PS scene number. |
| `corresp` | Optional | String | Cross-reference string (e.g., `"scene-1-4"`). |

Contains direct dialogue (`<stage>`, `<sp>`) just like a `<scene>` element.

**`<prologueref>`** — used when the PS edition has a prologue scene but the historical source does not mark it as a separate scene.

| Attribute | Required | Type | Description |
|---|---|---|---|
| `actnum` | Optional | Integer | The corresponding PS act number. |
| `num` | Optional | Integer | Always `0` for prologue scenes. |
| `corresp` | Optional | String | Cross-reference string (e.g., `"prologue-2-0"`). |

### 20.7 `<milestone>`

A marker for scene transitions in historical editions when scenes in editions overlap or don't align cleanly with PS scene breaks.

| Attribute | Required | Type | Description |
|---|---|---|---|
| `type` | Required | Enum | `"start"` or `"end"`. |
| `actnum` | Required | Integer | Act number. |
| `num` | Required | Integer | Scene number. |

Self-closing element.

### 20.8 `<endpersonae>`

The dramatis personae as it appears at the end of a folio/quarto edition. Present in 8 files. Contains:

- `<persloc>` — Location description (e.g., `"The Scene, an vn-inhabited Island"`).
- `<persnames>` — Title for the names section (e.g., `"Names of the Actors."`).
- `<castItem>` — Simple text-content-only entries for each character (direct text content, no `id` or other attributes in this context).
- `<castItemgroup>` — A grouped subset of characters.

`<castItem>` elements inside `<endpersonae>` are distinct from the `<castItem>` elements in `<castList>`. They have no attributes and use their text content as the character name (e.g., `<castItem>Alonso, K. of Naples</castItem>`).

### `<castItemgroup>`

A group of characters in `<endpersonae>` with a shared title.

| Attribute | Required | Type | Description |
|---|---|---|---|
| `title` | Required | String | Group title (e.g., `"Spirits"`). |
| `items` | Optional | Integer | Number of items in the group. |

**Example:**
```xml
<endpersonae>
  <persloc>The Scene, an vn-inhabited Island</persloc>
  <persnames>Names of the Actors.</persnames>
  <castItem>Alonso, K. of Naples</castItem>
  <castItem>Prospero, the right Duke of Millaine.</castItem>
  <castItemgroup title="Spirits" items="5">
    <castItem>Iris</castItem>
    <castItem>Ceres</castItem>
    <castItem>Juno</castItem>
  </castItemgroup>
</endpersonae>
```

### 20.9 `<frontmatter>`

Some historical editions include front matter from the original publication. This element appears after `<fileDesc>` and before `<castList>`.

Child elements observed:
- `<frontispiece>` — A frontispiece image reference.
- `<titlepage>` — The printed title page.
- `<dedication>` — A dedication. May contain `<dedtitle>`, `<dedsubtitle>`, `<dedsubtitlesub>`, `<dedauthor>`, `<dedbody>`, `<dedclosing>`.
- `<preface>` — An editorial preface.
- `<castList>` — A second cast list as it appeared in the front matter (e.g., `double_falsehood_O1.xml`). When present, this duplicates the UUIDs of the primary `<castList>`.

### 20.10 `<finis>`

Optional closing statement at the end of a historical play edition. `<finis>` is not required — its absence in play-type or main play files is not an error. Many historical edition files include it, but omitting it is valid.

| Attribute | Required | Type | Description |
|---|---|---|---|
| `rend` | Optional | Enum | `"word"` to display without border decoration. |

Contains `<finistitle>` — the text of the closing statement (e.g., `"FINIS."`). May contain `<emph>` for italic formatting.

### 20.11 `<manuscript>`

Used in manuscript editions (variant `"manuscript"`). A top-level container for manuscript description and physical page data.

Child elements:
- `<description>` — Text description of the manuscript.
- `<page>` — A page entry containing scan references.

### `<page>` (within `<manuscript>`)

| Attribute | Required | Type | Description |
|---|---|---|---|
| `id` | Optional | UUID | Unique identifier for this page entry. |

Child elements: `<title>`, `<leaf>`, `<text>`, `<desc>`, `<scan>`.

### `<scan>`

A reference to a scan/image of a manuscript or folio page.

| Attribute | Required | Type | Description |
|---|---|---|---|
| `image` | Required | UUID | Image identifier/UUID. |
| `folio` | Optional | Integer | Folio number. |
| `position` | Optional | Enum | `"recto"` or `"verso"`. |
| `desc` | Optional | String | Description of what the scan shows. |

Self-closing element.

### 20.12 `<pubdate>`

Appears in some historical edition files as a top-level element giving the publication year as plain text (e.g., `<pubdate>1594</pubdate>`). Observed in `rape_of_lucrece_Q1.xml` and `spanish_tragedy_Q1.xml`. This is distinct from the `<date>` elements used in `<fileDesc>`.

### 20.13 Historical Edition Speech Structure

In historical editions, speeches use direct `<l>` elements without `<lg>` wrappers. `<speaker>` uses the `short` attribute (not `long`). The first letter of a speech is often marked with `<dropcap>`.

```xml
<sp>
  <speaker short="BAR." rend="center">Barnardo.</speaker>
  <l gn="1" n="1" order="first">
    <dropcap type="floral" size="small" render="sp1">W</dropcap>ho's there?
  </l>
</sp>

<sp>
  <speaker short="FRAN." rend="center">Fran.</speaker>
  <l gn="2" n="2">Nay answer me: Stand &amp; vnfold your selfe.</l>
  <l gn="3" n="3">Another line in the same speech.</l>
</sp>
```

Historical editions do not include `<l variant="modern">` translations.

### 20.14 Relationship to Main PS Edition Files

Historical edition files share character UUIDs with the corresponding main PS edition file. A `castItem` in `hamlet_FF.xml` with `id="91d29aa8-..."` is the same character as the `castItem` with the same UUID in `hamlet/hamlet.xml`. This cross-file UUID linkage connects the historical text to the full analytical data in the PS edition.

The `corresp` attributes on `<act>`, `<actref>`, `<scene>`, `<sceneref>`, and `<prologueref>` elements map each historical unit to its PS edition equivalent (e.g., `corresp="scene-1-4"` links to PS scene 1.4).

Speeches are linked the same way: a historical `<sp id>` is the UUID of the PS edition speech whose words it carries, which is what the Compare View uses to keep the two editions in step. The link is an editorial judgement on the text, not on the speaker: the same lines may belong to a different character in another edition, one modern speech may be split across several historical ones (they share its id) or several modern speeches run together in one historical speech (it carries the first one's id), and a line may be paraphrased rather than repeated. A speech with no counterpart (the bad quartos, *A Shrew*, *King Leir*) has no id. When auditing the links, compare the words: a link is wrong only when the speech's words are found almost entirely in a different modern speech next to its position and hardly at all in the linked one.

Role names in historical edition castLists may differ from main PS edition names for the same UUID. Differences fall into two categories:
1. **Orthographic variants** — reflecting original spelling in the historical source (e.g., "Courtezan" for "Courtesan", "Halberds" for "Halberdiers"). Expected.
2. **Name mismatches** — where the modern form and the historical form are inconsistently applied (e.g., "Getrude" vs "Gertrude"). These may be data errors.

---

## 21. Special Glyphs and Entities

The Special Glyphs sheet documents the HTML entities and Unicode characters used in the XML files. These entities appear as numeric HTML entity references (e.g., `&#8217;` for a right curly apostrophe).

### Standard Punctuation Entities

| Entity | Glyph | Description |
|---|---|---|
| `&#160;` | (NBSP) | Non-breaking space |
| `&#8211;` | – | En dash / Hyphen |
| `&#8212;` | — | Em dash |
| `&#8213;` | ― | Horizontal bar |
| `&#8216;` | ' | Left curly apostrophe (single) |
| `&#8217;` | ' | Right curly apostrophe (single) |
| `&#8220;` | " | Left curly quotation mark |
| `&#8221;` | " | Right curly quotation mark |
| `&#8222;` | „ | Right low quotation mark |
| `&#8288;` | (WJ) | Word joiner (zero-width non-breaking space; used before hyphens) |

### Accented Characters (selection)

| Entity | Glyph | Description |
|---|---|---|
| `&#198;` | Æ | AE diphthong (uppercase) |
| `&#230;` | æ | ae diphthong (lowercase) |
| `&#338;` | Œ | OE diphthong (uppercase) |
| `&#339;` | œ | oe diphthong (lowercase) |
| `&#383;` | ſ | Long s (looks like italic f) |
| `&#253;` | ý | y with acute (represents "th'") |

### Typographic Ligatures and Special Letterforms

These private-use area characters are used in historical editions to represent specialized printing glyphs:

| Entity | Fallback | Description |
|---|---|---|
| `&#57348;` | ct | ct ligature |
| `&#57352;` | sh | Long s + h ligature (ſh) |
| `&#57356;` | Q | Alternate Q with swash (italic) |
| `&#57357;` | Q | Alternate cursive Q (italic) |
| `&#57358;` | E | Alternate E with rounded sides (italic) |
| `&#57359;` | N | Alternate N with swash (italic) |
| `&#57360;` | P | Alternate P with swash (italic) |
| `&#57361;` | A | Alternate A with swash (italic) |
| `&#57362;` | M | Alternate M with swash (italic) |
| `&#64256;` | ss | ff ligature (double long S) |
| `&#64257;` | fi | fi ligature |
| `&#64258;` | fl | fl ligature |
| `&#64259;` | ffi | ffi ligature |
| `&#64260;` | ffl | ffl ligature |
| `&#64261;` | ft | ft ligature |
| `&#64262;` | st | st ligature |

### Encoding Pattern for Special Characters

When a special glyph character is used in historical edition text, it is typically encoded using the `<choice>` element:

```xml
<choice>
  <orig>&#57358;</orig>
  <reg type="unicode">E</reg>
  <reg type="ascii">E</reg>
</choice>
```

---

## 22. Known Enumeration Values Summary

### 22.1 Variant Values

Values for the `variant` attribute on `<play>` and `<poem>`:

| Value | Description |
|---|---|
| `ps` | Standard PlayShakespeare.com edition (canonical plays) |
| `ps-poems` | PlayShakespeare.com poems and sonnets |
| `ps-apocrypha` | Apocrypha plays and poems |
| `first-folio` | First Folio of 1623 edition |
| `first-quarto` | First Quarto edition |
| `second-quarto` | Second Quarto edition |
| `fourth-quarto` | Fourth Quarto edition |
| `first-octavo` | First Octavo edition |
| `second-octavo` | Second Octavo edition |
| `third-folio` | Third Folio edition |
| `manuscript` | Manuscript edition |
| `modern` | Modern edition (used inside `<edition>` element, not as root attribute) |

### 22.2 Character Gender Values

Values for `gender` on `<castItem>`:
`male`, `female`, `horse`, `dog`, `bear`, `lion`, `snake`, `asps`, `crocodile`

### 22.3 Character Category Values

Values for `category` on `<castItem>`:

| Value | Description |
|---|---|
| `major` | Characters with substantial lines and plot importance |
| `supporting` | Secondary characters with significant roles |
| `minor` | Named characters with few lines but distinct functions |
| `ensemble` | Named characters with no lines |
| `extra` | Unnamed background characters |
| `animal` | Non-human characters |

### 22.4 Character Archetype Values

Values for `archetype` on `<castItem>`:
`hero`, `villain`, `clown`, `lover`

### 22.5 Action Types

Values for `type` on `<action>`:

| Value | Description |
|---|---|
| `enter` | Character(s) enter the scene |
| `exit` | Character(s) exit the scene (individual or group) |
| `action` | Generic physical action |
| `aside` | Aside action indication |
| `read` | Character reads aloud |
| `sound` | Sound effect or music |
| `fight` | Fight or combat action |
| `speak` | Character speaks (offstage or otherwise) |
| `song` | Character sings |
| `death` | Character dies; should contain `<death>` child element |
| `dance` | Characters dance |
| `dumbshow` | A dumbshow (mime sequence) |
| `see` | Character observes something |

**Note:** The spec documentation also mentions `exeunt` as a conceptual action type, but in actual XML files all group exits use `type="exit"`.

### 22.6 Name Change (alias) Values

Values for `nameChange` on `<role>` and `<persscene>`:

| Value | Description |
|---|---|
| `disguise` | Character appears under a disguise name |
| `ghost` | Character appears as a ghost |
| `accession` | Character has changed title/name due to succession or office |

### 22.7 Commodity Values

Values for `commodity` on `<num>` within `<statistics>`:

| Value | Description |
|---|---|
| `minutesRunning` | Estimated running time in minutes |
| `numberOfWords` | Total word count |
| `numberOfScenes` | Total scene count |
| `numberOfCharacters` | Total character count |
| `numberOfLines` | Total line count |
| `numberOfUniqueWords` | Count of unique words |
| `verse` | Percentage of verse lines |
| `prose` | Percentage of prose lines |

### 22.8 Line Form Values

Values for `form` on `<l>`:

| Value | Description |
|---|---|
| `verse` | Blank verse (iambic pentameter or other metrical verse) |
| `prose` | Prose |
| `rhyme` | Rhyming verse |
| `lyric` | Lyric/song verse (sung lines) |

### 22.9 Genre Values

Values for `<category type="genre">` in plays:
`Comedy`, `Tragedy`, `History`

Values for `<category type="genre">` in poems:
`Narrative poem`, `Lyric poem`, `Anthology`, `Occasional poem`, `Sonnet sequence`, `Elegy`

### 22.10 Period/Subgenre Values

Values for `<category subtype="period">`:
`Elizabethan`, `Jacobean`, `Roman`

Values for `<category subtype="subgenre">`:
`Late Romance`, `Problem`, `Roman`

Values for `<category subtype="form">` (poems only):
`Rhyme Royal` (7-line ababbcc: Lucrece, A Lover's Complaint), `Sixain` (6-line ababcc: Venus and Adonis), `Quatrains and tercets` (Phoenix and Turtle), `Mixed` (Passionate Pilgrim), `Tercets` (To the Queen), `Shakespearean sonnet` (Sonnets), `Ten-line stanza` (Shall I Die), `Heroic quatrains` (Funeral Elegy)

### 22.11 Speaker/Stage Rend Values

| Value | Context | Description |
|---|---|---|
| `center` | `<stage>`, `<speaker>`, `<acttitle>` | Center-align (historical editions) |
| `alignright` | `<stage>` | Right-align |
| `right` | `<stage>` | Right-align |
| `borders` | `<acttitle>` | Render with decorative horizontal border lines |
| `word` | `<acttitle>`, `<finis>` | Show only the word, without border lines |
| `hidden` | `<speaker>` | Hide the character name |
| `smallcaps` | `<speaker>` | Display in small caps |
| `coronation` | `<stage>` | Special coronation scene formatting |
| `parens` | `<sp>` | Wrap speech in parentheses |
| `indent(N)` | `<l>` | Indent by N syllables (shared verse lines) |
| `indent` | `<l>` | Single paragraph indent |
| `italic` | `<name>` | Name set in italic inside roman text; always on `type="title"` and `type="song"` |
| `noitalic` | `<name>` | Name set in roman inside italic text |
| `noitalic` | `<emph>` | Remove default italic formatting; inside `<name>`, the roman letters of a partly italic name |
| `nobold` | `<bold>` | Remove default bold formatting |
| `ls8` etc. | `<emph>` | Letter-spacing value (historical editions) |

---

## 23. Character Relationships (listRelation)

A **Pro-only** top-level block (removed from open-source editions) that encodes the
character-relationship graph used by the app's relationship visualizations. It appears
before `<listBibl type="sources">` (which is followed by `<fileDesc>` and `<castList>`),
after the statistics block that closes with `</longestspeech>`. The markup follows the TEI P5
`<listRelation>`/`<relation>` model.

Every character with a `<castItem>` in `<castList>` (all categories, including
`ensemble` and `extra`) appears in at least one `<relation>`.

Each relation records a **standing relationship** — the answer to *"who is this
person to that person?"* (kinship, marriage, office, service, bond, enmity) — never a
single scene's action. Othello is the Duke's *officer* (the general retained by
Venice); the Duke is not Othello's "judge" merely because he once hears a charge
against him.

### `<listRelation>`

Container for `<relation>` entries. Contains no comments or other content.

| Attribute | Required | Type | Description |
|---|---|---|---|
| `type` | Required | String | Always `personal` (interpersonal relationships). |

### `<relation>`

One relationship between two characters. Characters are referenced by pointer
(`#` + the `id` of their `<castItem>`). Directed relations use `active`/`passive`;
symmetric relations use a two-pointer `mutual` attribute instead, and are recorded
once per pair (no inverse duplicates in either case).

```xml
<listRelation type="personal">
<relation type="family" name="parent" active="#5db5cfeb-0a12-404e-83d6-e84234d52633" passive="#56025a8a-15b9-4af8-9754-c58ba23a4b54">
	<desc>Egeon is the father of Antipholus of Syracuse.</desc>
</relation>
<relation type="marriage" name="spouse" mutual="#f1909468-2724-4517-b82c-08820f029e35 #eb464c46-1301-43dd-834d-dd253dd04384">
	<desc>Antipholus of Ephesus and Adriana are husband and wife.</desc>
</relation>
</listRelation>
```

| Attribute | Required | Type | Description |
|---|---|---|---|
| `type` | Required | Enum | Relationship category. One of `family`, `marriage`, `romance`, `service`, `allegiance`, `social`, `enmity`, `violence`. |
| `name` | Required | Enum | The specific relationship, from the controlled vocabulary below. States what the **active** party is (or does) to the **passive** party: `name="parent"` means *active is passive's parent*; `name="killer"` means *active kills passive*. |
| `active` | Directed only | Pointer | `#` + `castItem id` of the relationship's subject. |
| `passive` | Directed only | Pointer | `#` + `castItem id` of the relationship's object. |
| `mutual` | Symmetric only | Pointers | Two space-separated `#` + `castItem id` pointers. Used instead of `active`/`passive` for symmetric names. |

Child element `<desc>` (required): one sentence stating the relationship in prose,
opening with the *who-is-to-whom* statement, optionally followed by brief context.

#### Controlled vocabulary (`name` by `type`)

| `type` | Directed `name` values (active → passive) | Symmetric `name` values (`mutual`) |
|---|---|---|
| `family` | `parent`, `grandparent`, `uncle`, `aunt`, `parent-in-law`, `guardian`, `godparent` | `sibling`, `half-sibling`, `twin`, `cousin`, `kinsman`, `sibling-in-law` |
| `marriage` | `widow` (active is passive's widow) | `spouse`, `former-spouse`, `betrothed` |
| `romance` | `suitor` (woos), `admirer` (loves unrequited/at a distance) | `lover` |
| `service` | `servant`, `attendant`, `page`, `steward`, `nurse`, `tutor`, `physician`, `counsellor`, `chaplain`, `officer`, `soldier`, `messenger`, `herald`, `envoy`, `guard`, `jailer`, `executioner`, `entertainer`, `summoner` — active serves passive in that capacity | — |
| `allegiance` | `subject`, `follower`, `supporter`, `rebel` (active rebels against passive) | `ally`, `conspirator` |
| `social` | `host`, `patron`, `debtor` (active owes passive), `presenter` (active narrates passive's story — Chorus/Gower figures) | `friend`, `companion`, `comrade`, `neighbor` |
| `enmity` | `betrayer`, `accuser`, `deceiver` — only where this defines the pair across the play (Iago is Othello's deceiver) | `enemy`, `rival` |
| `violence` | `killer`, `assailant`, `captor` | — |

Direction conventions: the subordinate party is always `active` in `service`
relations (the servant, not the master); employment follows who *retains* the
service (musicians hired by Cassio are Cassio's entertainers, whoever they play
under); household servants relate to the household's principals.

---

## 24. Textual Apparatus (app, lem, rdg)

Inline critical-apparatus markup used in a few edited texts to record a variant
reading against the chosen (lemma) reading. **Pro-only** (removed from open-source
editions — the lemma text is *not* retained; the whole `<app>` is dropped).

### `<app>`

An apparatus entry wrapping a lemma and one or more variant readings, inline within `<l>`.

```xml
<l>Like the base <app><lem>Indian</lem><rdg>Judean</rdg></app>, threw a pearl away</l>
```

### `<lem>`

The lemma — the reading adopted in this edition. Text content only.

### `<rdg>`

A variant reading (from another witness). Text content only.

---

## 25. Dialect Indicators (scenedialect, dialect)

A scene-level indicator of a non-standard English dialect spoken in a scene, parallel
to `<scenelanguage>`/`<language>` (see §13). **Pro-only** (removed from open-source
editions).

### `<scenedialect>`

Container placed inside `<scene>` (near `<scenelanguage>`). Holds one or more `<dialect>`.

### `<dialect>`

```xml
<scenedialect><dialect short="cy">Welsh</dialect></scenedialect>
```

| Attribute | Required | Type | Description |
|---|---|---|---|
| `short` | Required | String | ISO-639 language/dialect code (e.g. `cy` for Welsh). |

Text content: the human-readable dialect name.

---

## 26. Source Metadata (textsources, playsourcedate)

Alternative/legacy source-metadata elements found inside `<listBibl>`/`<bibl>` in some
files. **Pro-only** (removed from open-source editions along with the rest of `<listBibl>`).

### `<textsources>` / `<textsource>`

```xml
<textsources><textsource title="Quarto" edition="1" date="1598">First Quarto</textsource></textsources>
```

| Attribute (on `<textsource>`) | Required | Type | Description |
|---|---|---|---|
| `title` | Optional | String | Source form (e.g. `Quarto`, `Folio`). |
| `edition` | Optional | String | Edition number. |
| `date` | Optional | String | Publication year of the source. |

### `<playsourcedate>`

Inside `<bibl>`; the source date of a play. Often empty. No attributes.

---

## 27. Additional Cast Grouping (castGroup, persgroup, pernamestitle)

Grouping wrappers used inside `<castList>` (mainly in apocrypha and historical editions)
to group characters under a heading. **Pro-only** grouping wrappers (open-source editions
flatten the cast list).

### `<castGroup>`

Groups related `<castItem>`s under a title (e.g. the spirits in *The Tempest*).

```xml
<castGroup title="Spirits" items="5">
  <castItem>Iris</castItem>
  <castItem>Ceres</castItem>
</castGroup>
```

| Attribute | Required | Type | Description |
|---|---|---|---|
| `title` | Optional | String | Group heading. |
| `items` | Optional | Integer | Number of members. |

> In historical (First Folio) editions the same concept is spelled `<castItemgroup>` (see §20.8).

### `<persgroup>`

An older grouping wrapper (e.g. in *Double Falsehood*) containing a `<title>` and `<castItem>`s.

```xml
<persgroup><title>MEN.</title><castItem gender="male" ...><role short="DUKE.">Duke</role></castItem></persgroup>
```

### `<pernamestitle>`

A heading for the dramatis personae list in historical editions (e.g. `THE ACTORS NAMES.`).
May contain `<lb/>`. No attributes.

---

## 28. Additional Historical / First Folio Markup

Typographic and structural elements that appear in First Folio / Quarto / manuscript
editions (supplementing §15.2 and §20). All are **Pro/historical-only**; they do not
appear in open-source modern editions.

| Element | Description | Attributes |
|---|---|---|
| `<flourish />` | A typographic flourish/ornament rule (self-closing). | none |
| `<hangword>` | A hanging catchword (word printed at the foot of a page). | none |
| `<lowquote>` | A low/inverted quotation mark used to flag *sententiae* (commonplace lines). Text is the mark (e.g. `&#8221;`). | none |
| `<rightmarg>` | Right-margin content (e.g. a `<stage>` printed in the right margin). | none |
| `<sup>` | Superscript text (e.g. abbreviations like `S`^`r`). | none |
| `<inline>` | A short inline interjection/fragment printed within another speaker's line (common in Folio compositor layout). | none |
| `<hand>` | Identifies the scribal hand in a manuscript (e.g. *Sir Thomas More*). | none |
| `<argument>` | An "Argument" section preceding a poem (e.g. *The Rape of Lucrece*); contains `<subtitle>` and `<l>`s. | none |
| `<body>` | Body wrapper used inside some historical poem/dedication editions. | none |
| `<salutation>` | The salutation of a dedicatory letter (e.g. `To the Right HONOURABLE ...`). | none |
| `<closing>` | The closing of a dedicatory letter (e.g. `Your most Devoted ... Servant`). | none |
| `<printing>` | An imprint/colophon on a title page (e.g. `LONDON: Printed by ...`). | none |
| `<toptitle>` | A top title block on a frontispiece; contains `<subtitle>`. | none |
| `<year>` | A publication year printed on a frontispiece/title page. | none |
| `<price>` | An inline price (e.g. a tavern bill in *1 Henry IV*, `<price>ii,d.</price>`). | none |
| `<epilogueref>` | A cross-reference/link to an epilogue in aligned historical editions (parallels `<actref>`/`<sceneref>`/`<prologueref>`, see §20.6). | `corresp` |

> See also §21 for `<dropcap>`, `<char>`, `<swash>`, `<choice>`/`<orig>`/`<reg>`, and §20.11 for `<manuscript>`/`<leaf>`/`<leaves>`/`<page>`/`<scan>`.

---

## 29. Attribute Addenda

Attributes observed in the Pro corpus that were previously undocumented on their host
elements:

| Element | Attribute | Description |
|---|---|---|
| `<sp>` | `id` | UUID for the speech (Pro-only; stripped in open-source editions). |
| `<sp>` | `type` | Speech kind, e.g. `soliloquy`, `song`, `aside`. |
| `<sp>` | `continues` | `yes` when the speech continues a shared/split verse line from the previous speaker. |
| `<l>` | `id` | UUID for the line (Pro-only). |
| `<l>` | `variant` | `modern` marks a modern-translation paraphrase line (Pro-only; removed in open source). Also `original`. |
| `<l>` | `iamb` | Scansion hint (syllable count, e.g. `10`). |
| `<l>` | `part` | Shared-line part: `I` (initial), `M` (medial), `F` (final). |
| `<l>` | `irend` | Internal render hint. |
| `<l>` | `order` | `first` marks the opening line of a section (used with `<dropcap>`). |
| `<lg>` | `id` | UUID for a line group / stanza (Pro-only; the open-source `num` may carry this value). |
| `<role>` | `nameChanges` | Count of in-play name changes for the character. |
| `<emph>` | `red` | `yes` to render the emphasis in red (rubrication, historical editions). |
| `<scan>` | `mounted` | Whether the page scan is mounted/inset. |
| `<relation>` | `target` | See §23. |

`xml:lang` (on `<title type="translated">`, `<foreign>`, etc.) uses ISO-639 codes and is
preserved in open-source editions.

---

## 30. Generating Open-Source Editions from Pro XML

The **Pro** app XML files are the authoritative superset. The public open-source editions
(`playshakespeare_editions/` and `apocrypha/`) are produced from them by a deterministic
reduction plus a licence swap. The reference implementation is
[`tools/generate_open_source.py`](tools/generate_open_source.py); the full derivation and
validation notes are in [`tools/README_conversion.md`](tools/README_conversion.md).

> **Scope:** this transform applies to modern editions and apocrypha only. The
> `first_folio_editions/` corpus is authored/maintained separately (it carries a richer
> transcription schema — TOC, engravings, small-caps, etc.) and is **not** generated from
> the Pro First Folio files.

The reduction rules:

1. **Remove the stylesheet PI** `<?xml-stylesheet ... plays.xsl?>`.
2. **Remove Pro-only top-level blocks:** `<editions>`, `<performances>`, `<synopsis>`,
   `<statistics>`, `<locations>`, `<songs>`, `<soliloquies>`, `<longestspeech>`,
   `<listRelation>`, `<listBibl>`, `<poemdescription>`, `<textsources>`. (Kept:
   `<titleStmt>`, `<authors>`, `<fileDesc>`, `<castList>`, and the body — `<act>`s /
   `<poembody>` / `<sonnets>` with `<prologue>`/`<epilogue>`/`<finis>`.)
3. **Drop modern-translation lines:** every `<l variant="modern">`.
4. **Unwrap untyped `<lg>`:** the per-line wrapper that pairs an original line with its
   modern line (poems/sonnets) and the play-speech line group are removed, promoting the
   surviving `<l>`s. **Typed** `<lg>` (`type="stanza"|"quatrain"|"couplet"|...`) is kept;
   `<lg type="tercet">` becomes `<tercet>`.
5. **Unwrap inline glossary/markup, keeping the text:** `<term>`, `<placeName>`,
   `<lineref>`, and (inline) `<song>`.
6. **Remove editorial `<note>`s** wherever they occur (including inside `<roleDesc>`; a
   `<roleDesc>` left empty is then removed).
7. **Reduce `<castList>`:** on `<castItem>` keep only `gender`/`id` and the `<role>`,
   `<persaliases>`, and (non-empty) `<roleDesc>` children; drop `<languages>`,
   `<statistics>`, `<persscenes>`, `<performers>` and the `category`/`archetype`/`death`/
   `ghost`/`short` attributes.
8. **Filter attributes** on every element to the open-source whitelist (see the script);
   `xml:lang`/`xml:id` are always kept.
9. **Rewrite `<fileDesc>`:** replace the "all rights reserved" `<license>` text with the
   GFDL 1.3 licence, keep `<editionStmt>`/`<edition n=...>`, and drop `<idno>`.
10. **Re-serialize** with a UTF-8 declaration and 2-space indentation.

Validation: for the 67 modern + apocrypha works the generator reproduces the committed
open-source structure of **58 files exactly** (element-for-element). The other 9 differ
only by small manual copy-edits made to the committed files after they were first
generated (e.g. an added `<finis>` in *A Funeral Elegy*, a merged speech, a corrected
line) and by ongoing editorial updates to the Pro text — not by any missing rule.

---

## 31. TEI Alignment & Legacy Reference (PDF/DTD)

This document supersedes two legacy files in the repository:

- **`PlayShakespeare-XML-Specification.pdf`** (v0323) — the original tabular schema
  reference. It is **out of date**: it uses superseded element names (`<playwrights>`/
  `<playwright>` → `<authors>`/`<author>`; `<titleshort>`/`<maintitle>` →
  `<title type="short">`/`<title type="main">`; `<personagroup>` → `<castGroup>`;
  `<sonnetnum>`/`<stanzanum>` → `num` attributes) and lists a number of **proposed but
  never-implemented** elements that do not occur in any actual XML file (e.g.
  `<prologuetitle>`, `<epiloguetitle>` — both marked "Currently not used" — plus
  `<actortitle>`, `<fulldesc>`, `<notice>`, `<playsource*>`, `<poemquarto>`, `<specialq>`,
  `<stagedir>`, `<trailer>`, `<docAuthor>`/`<docDate>`/`<docEdition>`, `<teiHeader>`).
  Every element that the PDF documents **and that actually appears in the XML** is covered
  by this specification under its current name. The PDF may be removed.
- **`playshakespeare.dtd`** — a placeholder containing only generic XML tutorial examples
  (`note`, `NEWSPAPER`, `CATALOG`); it never described the PlayShakespeare schema and can
  be removed.

**TEI heritage.** The schema is loosely modeled on TEI P5. Many element names are used
directly with their TEI meaning: `<sp>`, `<speaker>`, `<l>`, `<lg>`, `<stage>`,
`<castList>`, `<castItem>`, `<role>`, `<roleDesc>`, `<titleStmt>`, `<fileDesc>`,
`<publicationStmt>`, `<editionStmt>`, `<idno>`, `<listBibl>`, `<bibl>`, `<foreign>`,
`<emph>`, `<name>`, `<placeName>`, `<date>`, `<milestone>`, `<lb/>`. PlayShakespeare
adds domain-specific elements (statistics, relationships, songs/soliloquy indexes,
per-character scene breakdowns, modern-translation lines, glossary `<term>`s, and the
historical-edition typographic set) that have no direct TEI equivalent. The PDF's
"TEI Equivalent" column is preserved here in spirit by this note; consult the TEI P5
Guidelines (https://tei-c.org/release/doc/tei-p5-doc/en/html/) for the base elements.

---

## 32. Editorial Conventions and Catalogue Rules

Rules confirmed by the editor (2026-09 to 2026-11) that the markup alone does not make
obvious. They are the baseline for any statistics regeneration or cross-reference check.

**Cast and speakers**

- `numberOfCharacters` = cast items minus `category="extra"` minus `category="animal"` (§7).
- Group nouns in `<scenepersonae>` and in stage-direction `<actor>` elements (Lords, Soldiers,
  Citizens) carry no `short` and need no `<castItem>`.
- `ALL.` is dynamic — everyone on stage at that moment — and is never a `<persaliases>` entry.
  A fixed subset gets its own named alias (`ALL LORDS.`, `ALL WITCHES`, `ALL COBB.` for the
  three cobblers in Locrine 2.3, `ALL SEN.` for the six senators in Sejanus 1.2). Line and word
  statistics credit `ALL.` speeches to nobody; a speech tagged with an alias is credited to
  every cast item that lists the alias.
- Every `<castItem death="yes">` has exactly one `<persscene death="…">` row on the scene where
  the death happens or is reported, even if the character is absent there (a zero-line row
  without `numberOfWords`). The wording is lowercase free text that reuses existing terms
  (stabbed, killed in battle, hanged, poisoned, suicide by stabbing, old age, illness …).
- Every cast item with at least one spoken line has a `<languages>` block (English plus whatever
  it speaks); extras and other silent entries have none.
- A character with a single foreign loanword still lists that language in `<languages>`.
  Accented English (Fluellen, Evans, Jamy, Macmorris, Caius) is a dialect (`cy`, `ga`, `gd`
  with `type="dialect"`), never a language. `art` is Gibberish.

**Indexes**

- `<songs male="…" female="…">` count singers, so a song with a mixed cast is counted under
  both and the two can sum to more than `numberOfSongs`.
- The `<soliloquies>` index lists only the first part of a soliloquy split by stage business
  (later parts carry `continues`); `soliloquyNumberOfLines` sums all parts. An entry may point
  inside a speech (`l` = first line spoken alone).
- Prologue rows in `<persscenes>` are labelled `"A. Prologue 1"` (`num="0"`) and
  `"A. Prologue 2"` (`num="00"`); epilogue rows `"Epilogue"`. *Thomas Lord Cromwell* keeps its
  `2.0` / `3.0` / `4.0` labels for act prologues. The `<soliloquy>` index uses `act="A"
  scene="0"` for the same prologue.
- The historical editions' table of contents (`shakespeare_FF.plist`) puts facsimile divisions
  under their printed titles and modern-only scenes in parentheses (§20.6); a `<scenelocation>`
  may be worded differently from its index entry and share the entry's id regardless.
- The locations index (§8) is joined to the sections by id (`<placeName id>` = `<scenelocation id>`,
  since 2026-11-02); its `numberOfWords` is the sum of the matching sections' verse and prose words.
- A song sung on stage with no printed words (Lady Mortimer's Welsh song in *Henry IV Part 1*
  3.1, Lucius in *Julius Caesar* 4.3, Marina in *Pericles* 5.1) still has a `<song>` entry, named
  descriptively ("A Welsh song (words not given)"). A one-line snatch quoted in the text ("When
  Cynthia with her borrowed light, etc.") is an entry too.
- A character's `<languages>` block lists English plus the `xml:lang` of every `<foreign>` span
  inside that character's own speeches. A foreign phrase read out of a stage direction (the Latin
  conjuration in *Henry VI Part 2* 1.4) does not count.
- Every `<action type="death">` whose `<actor>`/`<recipient>` is a cast member corresponds to
  `death="yes"` on that cast item and a `death` wording on the scene's `<persscene>` row (the
  stage-play death of "Pyramus" in *A Midsummer Night's Dream* 5.1 is the one deliberate
  exception). Deaths reported offstage carry the flag and row without an action.
- A prologue, chorus or dumbshow section has no `<scenetime>` (the Henry V choruses, Locrine's
  Ate dumbshows, The Spanish Tragedy 1.1); only scenes with action in a time and place carry one.
- The quotes database (`quotes_sqlite3.sql`) stores each quote's local and global line number;
  they are regenerated from the text by locating the line that carries the quote's first words
  (a quote may begin at the tail of a line), and go stale whenever a scene is re-lineated. The
  quote text follows the PlayShakespeare wording (`beggar'd`, `woo'd`, `scepterd`), not a
  modernised spelling.
- A glossary `<term word="…">` carries the corrected headword even where the line prints a
  compositor's error; the historical editions keep the printed form, so headword and text can
  differ by design.
- The `form` attribute on lines follows the editor's judgement of the original, which is itself
  inconsistent in some apocrypha (The Birth of Merlin); the verse and prose percentages are
  computed from the markup as it stands.
- `lexicon.db` stores each glossary id's play, act and scene; after a scene is renumbered the
  column is rewritten from the position of the `<term id>` in the XML. A glossary id must be used
  once; two occurrences of one headword in different scenes need two ids.

**Poems**

- `numberOfLines` on `<poem>` counts every `gn`-numbered line including intro, dedication and
  argument where those are numbered (*Venus and Adonis* 1200). *A Funeral Elegy* is the
  exception: 580 = its 579 numbered lines plus the dedication, which is not numbered because it
  is not part of the poem.
- Sonnet 126 (two `(. . .)` lines as the couplet) and Sonnet 145 (`iamb="10"` on tetrameter)
  are intentional.
- Stanza `id`s on `<lg type="stanza">` are present on every poem for consistency; nothing reads
  them yet.

**Header vocabulary**

- Company names keep the article: `The King's Men`, `The Lord Chamberlain's Men`.
- Printer and register spellings: `James Robertes`, `Thomas Millington`, `Cuthbert Burby`,
  `Matthew Law`, `Augustine Mathewes`, `Valentine Simmes`, `Richard Meighen`, `Nathaniel
  Butter`, `Thomas Thorpe`, `Abel Jeffes`, `Simon Stafford`, `Isaac Jaggard and William
  Jaggard`, `John Heminges and Henry Condell`.
- An unregistered work has `<register>Not registered</register>`; an unknown venue is
  `<location>Unknown location</location>`; `<idno>0000</idno>` in the apocrypha stays.

**Catalogue (`shakespeare.plist`)**

- `date` is the earliest year of the work's `<written>` range, as a single year.
- A play's epilogue is flagged on the work (`has_epilogue` at the top level), never on its last
  act; the twelve plays with an `<epilogue>` all follow this.
- Only the modern editions and the historical editions with transcribed text are in the search
  index; manuscripts are not (§20.1).

**Things that are not defects**

Bare `rend="indent"`; empty `<date when="">`; `<action type="see">`; the Lucrece argument
`<l>` without `n`; empty `<scan position="">`; anything inside an XML comment (strip comments
before scanning); repeated `<sp id>` in historical editions; dialect spellings; an empty
`<speaker>` in a historical edition; an empty `<scenelocation>` on a prologue or chorus.

---

*End of PlayShakespeare.com XML Specification*
