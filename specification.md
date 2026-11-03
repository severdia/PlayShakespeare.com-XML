# PlayShakespeare.com XML Specification

**Version:** 0323
**Source authority:** `PlayShakespeare XML Specification.xlsx` (Elements and Special Glyphs sheets), cross-referenced with the XML files in this repository.
**Scope:** this document describes the open-source editions in this repository (`playshakespeare_editions/`, `apocrypha/`, `first_folio_editions/`). It is generated from PlayShakespeare.com's full internal specification, which also covers data that the public files do not carry.

---

## Table of Contents

1. [Overview and File Types](#1-overview-and-file-types)
2. [Document Structure](#2-document-structure)
3. [Root Elements](#3-root-elements)
4. [Title and Metadata Block](#4-title-and-metadata-block)
5. [File Description (fileDesc)](#5-file-description-filedesc)
6. [Cast List (castList)](#6-cast-list-castlist)
7. [Play Structure: Acts, Scenes, Prologues, Epilogues](#7-play-structure-acts-scenes-prologues-epilogues)
8. [Dialogue: Speeches and Lines](#8-dialogue-speeches-and-lines)
9. [Stage Directions](#9-stage-directions)
10. [Poem Structure](#10-poem-structure)
11. [Sonnet Structure](#11-sonnet-structure)
12. [Inline Markup and Formatting](#12-inline-markup-and-formatting)
13. [Foreign Language Tags](#13-foreign-language-tags)
14. [First Folio / Quarto / Historical Editions Format](#14-first-folio--quarto--historical-editions-format)
15. [Special Glyphs and Entities](#15-special-glyphs-and-entities)
16. [Known Enumeration Values Summary](#16-known-enumeration-values-summary)
17. [Dialect Indicators (scenedialect, dialect)](#17-dialect-indicators-scenedialect-dialect)
18. [Additional Historical / First Folio Markup](#18-additional-historical--first-folio-markup)
19. [Attribute Addenda](#19-attribute-addenda)
20. [TEI Alignment & Legacy Reference (PDF/DTD)](#20-tei-alignment--legacy-reference-pdfdtd)

---

## 1. Overview and File Types

The PlayShakespeare XML format encodes Shakespeare's plays, poems, sonnets, and apocryphal works. There are two structurally distinct formats:

### 1.1 Standard Editions (plays, poems, sonnets)

Located in `playshakespeare_editions/ps_<work_name>.xml` and `apocrypha/ps_<work_name>.xml`. The root element is `<play>` or `<poem>`.

### 1.2 Historical Editions (First Folio, Quartos, Manuscripts)

Located in `first_folio_editions/`. These files use a simplified structure that prioritizes faithful transcription of the original text over modern analysis. The root element is `<play>` with a different `variant` value.

**Key structural differences between standard and historical editions:**

| Feature | Standard | Historical (FF/Q) |
|---|---|---|
| Root element | `<play variant="ps">` | `<play variant="first-folio">` etc. |
| `<titleStmt>` | Full with translations | Abbreviated |
| Cast list | Roles, aliases and descriptions | Minimal (role names and aliases only) |
| Lines (`<l>`) | Direct inside `<sp>` | Direct inside `<sp>` |
| Stage directions | Structured `<stage>/<dir>/<action>` | Plain `<stage>` text element |
| Speaker | `<speaker long="...">` | `<speaker short="...">` |
| Scene alignment | — | `<actref>` / `<sceneref>` where the original's divisions differ from modern ones |
| End matter | None | Optional `<endpersonae>`, `<finis>` |
| `<dropcap>` | Not used | Used for first letter of speeches |

---

## 2. Document Structure

### 2.1 Standard Play File Top-Level Structure

```xml
<?xml version="1.0" encoding="UTF-8" ?>

<play variant="ps" unique="hamlet">
  <titleStmt>...</titleStmt>
  <authors>...</authors>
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

<poem variant="ps-poems" unique="venus-and-adonis">
  <titleStmt>...</titleStmt>
  <authors>...</authors>
  <fileDesc>...</fileDesc>
  <poemintro>...</poemintro>
  <poembody>
    <lg type="stanza" num="1">...</lg>
    ...
  </poembody>
</poem>
```

### 2.3 Sonnet File Top-Level Structure

```xml
<?xml version="1.0" encoding="UTF-8" ?>

<poem variant="ps-poems" unique="sonnets">
  <titleStmt>...</titleStmt>
  <authors>...</authors>
  <fileDesc>...</fileDesc>
  <sonnets>
    <sonnet num="1" ...>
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

<play variant="first-folio" unique="hamlet">
  <titleStmt>...</titleStmt>
  <authors>...</authors>
  <edition>First Folio of 1623</edition>
  <fileDesc>...</fileDesc>
  <castList>...</castList>
  <act num="1">
    <acttitle>...</acttitle>
    <scene actnum="1" num="1">...</scene>
    <sceneref actnum="1" num="4">...</sceneref>
  </act>
  <actref num="3">
    <sceneref>...</sceneref>
  </actref>
  <finis>...</finis>
  <endpersonae>...</endpersonae>  <!-- if present -->
</play>
```

---

## 3. Root Elements

### `<play>`

The root element for all play files (both standard and historical editions).

| Attribute | Required | Type | Description |
|---|---|---|---|
| `variant` | Required | Enum | Edition type. See [Known Variant Values](#221-variant-values). |
| `unique` | Optional | String | Unique slug identifier for the work (e.g., `"hamlet"`, `"midsummer-nights-dream"`). |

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
</authors>
```

## 5. File Description (fileDesc)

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

## 6. Cast List (castList)

The cast list (`<castList>`) contains the dramatis personae. Its structure differs significantly between standard editions and historical editions.

### `<castList>`

Container for all cast entries.

| Attribute | Required | Type | Description |
|---|---|---|---|
| `playtitle` | Optional | String | The play title, for display in the cast list heading. |

### 6.1 Standard Edition Cast Items

### `<castItem>`

Represents a single character in the cast.

| Attribute | Required | Type | Description |
|---|---|---|---|
| `gender` | Required | Enum | Character gender. Values: `male`, `female`, `horse`, `dog`, `bear`, `lion`, `snake`, `asps`, `crocodile`. |
| `id` | Required | UUID | A unique UUID for this character, the same in every edition of the play. |

Child elements of `<castItem>` (standard edition):

| Element | Description |
|---|---|
| `<role>` | Character name and short identifier. |
| `<persaliases>` | Container for alternate names/identities. |
| `<roleDesc>` | Character description. |

### `<role>`

The character's name. Used both in `<castItem>` and in `<persaliases>`.

| Attribute | Required | Type | Description |
|---|---|---|---|
| `short` | Required | String | The abbreviated speaker tag used in `<speaker>` elements (e.g., `"HAM."`, `"1. CLO."`). |
| `nameChange` | Optional | Enum | Reason for alias. Values: `"disguise"`, `"ghost"`, `"accession"`. |

Text content: The full character name (e.g., "Hamlet", "Claudius, King of Denmark").

### `<persaliases>`

Container for alternate names or identities for a character (disguises, multiple characters speaking together, title changes). Contains one or more `<role>` elements.

### `<roleDesc>`

A prose description of the character, as plain text.

### 6.2 Historical Edition Cast Items

In historical editions (`first-folio`, `first-quarto`, etc.), `<castItem>` has only:
- `gender` attribute
- `category` attribute (always `"minor"` in observed data)
- `id` attribute (UUID, matching the standard edition)
- `<role short="...">` — character name and abbreviated tag
- `<persaliases>` — containing `<role short="...">` elements with no text content, listing all spelling variants for the character's abbreviated name in that edition

**Example (historical edition):**
```xml
<castItem gender="male" id="91d29aa8-e85f-4d04-9a40-bb85c88d1e35">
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

## 7. Play Structure: Acts, Scenes, Prologues, Epilogues

### `<act>`

One act of the play.

| Attribute | Required | Type | Description |
|---|---|---|---|
| `num` | Required | Integer | Act number (1–5 typically). |

### `<acttitle>`

The display title for the act (e.g., "Act 1", or the original Latin title in historical editions).

| Attribute | Required | Type | Description |
|---|---|---|---|

### `<scene>`

One scene within an act.

| Attribute | Required | Type | Description |
|---|---|---|---|
| `actnum` | Optional | Integer | The act number this scene belongs to (same as the parent `<act>` `num` value). |
| `num` | Optional | Integer | Scene number within the act. |

Child elements within `<scene>` (standard editions):

| Element | Description |
|---|---|
| `<scenetitle>` | Display title of the scene. |
| `<scenelocation>` | Location description for the scene. Empty for a prologue, chorus or induction section with no place (e.g. *The Winter's Tale* 4.1, Time). |
| `<scenepersonae>` | List of characters in this scene. |
| `<stage>` | Stage direction. |
| `<sp>` | A character speech. |

### `<scenetitle>`

The display title for a scene. In standard editions this is typically present in every `<scene>`. In historical editions it is not required.

| Attribute | Required | Type | Description |
|---|---|---|---|

### `<scenepersonae>`

Container for character entries within a scene. Must contain at least one `<scenepersona>`.

### `<scenepersona>`

One character in a scene.

| Attribute | Required | Type | Description |
|---|---|---|---|
| `short` | Optional | String | The abbreviated character tag (e.g., `"KING."`, `"1. GENT."`). |

Text content: Full character name.

### `<prologue>`

A prologue speech block, appearing within `<act>` at the same level as `<scene>`. Attributes are identical to `<scene>`:

| Attribute | Description |
|---|---|
| `actnum` | Act number this prologue introduces. |
| `num` | Always `0`. |

Contains the same child elements as `<scene>`: `<scenetitle type="prologue">`, `<scenepersonae>`, `<stage>`, `<sp>`.

### `<epilogue>`

An epilogue speech block, appearing after all `<act>` elements at the top level of `<play>`. Attributes same as `<prologue>`.

Contains `<scenetitle type="epilogue">`, `<scenepersonae>`, `<stage>`, `<sp>`.

### `<finis>`

Optional closing statement at the end of a work. Used in historical editions and occasionally in standard editions. Not required — its absence is not an error in either play-type FF files or main play files.

| Attribute | Required | Type | Description |
|---|---|---|---|
| `rend` | Optional | Enum | `"word"` to display only the word without border lines. |

Contains `<finistitle>` — the finis text (e.g., "FINIS."). May contain `<emph>` for italic formatting.

### `<actfinis>`

Used within an `<act>` to indicate a closing statement at the end of an individual act (in historical editions).

---

## 8. Dialogue: Speeches and Lines

### `<sp>` (Speech)

The wrapper for a single character's speech. Contains one `<speaker>` and one or more `<l>` lines.

| Attribute | Required | Type | Description |
|---|---|---|---|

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

A grouping of lines: in sonnets and poems, a structural unit (quatrain, couplet, stanza, tercet).

| Attribute | Required | Type | Description |
|---|---|---|---|
| `type` | Optional | Enum | In poems/sonnets: `"quatrain"`, `"couplet"`, `"stanza"`. |
| `num` | Optional | Integer | Sequential number of the unit (for quatrains in sonnets). |

**Standard play structure:**
```xml
<sp>
  <speaker long="Barnardo">BAR.</speaker>
    <l gn="1" n="1" form="verse">Who's there?</l>
</sp>
```

**Song/lyric structure:**
```xml
<sp>
  <speaker long="Ariel">ARI.</speaker>
    <l gn="478" n="376" form="lyric" rend="indent(1)">Come unto these yellow sands,</l>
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
| `lb` | Optional | Integer | Line break count (used for long prose passages that span multiple print lines). |
| `rhyme` | Optional | String | Rhyme scheme letter (e.g., `"a"`, `"b"`, `"g"`). Used in sonnets and poems. |

### `<recite>`

Identifies a line or passage where a character is reading aloud or reciting text. Wraps the read text within a `<l>` element.

**Example:**
```xml
<l gn="324" n="1" form="prose" lb="2">
  <recite>"They met me in the day of success..."</recite>
</l>
```

## 9. Stage Directions

Stage directions encode character action, movement, and production notes.

### 9.1 Standard Edition Stage Directions

### `<stage>`

Container for a stage direction. Must contain a `<dir>` element and typically an `<action>` element.

| Attribute | Required | Type | Description |
|---|---|---|---|
| `sgn` | Optional | Decimal | Global stage direction number (decimal notation: previous line's `gn` + two-digit sequential suffix, e.g., `"1322.01"`). |
| `sn` | Optional | Decimal | Scene-level stage direction number. |

Stage directions can appear:
- Between speeches (at scene level)
- Within a `<sp>` between `<speaker>` and `<lg>` elements (e.g., for read actions)

### `<dir>`

The actual stage direction text. May contain inline markup such as `<foreign>` and `<name>`.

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

Text content: The abbreviated character name.

### `<recipient>` (within `<stage>/<action>`)

The character receiving or being acted upon.

| Attribute | Required | Type | Description |
|---|---|---|---|

Text content: The abbreviated character name.

### `<death>` (within `<action>`)

When `<action type="death">` is used, a `<death>` element can specify the manner of death.

| Attribute | Required | Type | Description |
|---|---|---|---|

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

### 9.2 Historical Edition Stage Directions

In historical (folio/quarto) editions, `<stage>` is a simple text element:

```xml
<stage sgn="0.01" sn="0.01" rend="center">Enter Barnardo and Francisco two Centinels.</stage>
<stage sgn="19.01" sn="19.01" rend="right">Exit Fran.</stage>
```

No `<dir>` or `<action>` child elements are used in historical editions.

---

## 10. Poem Structure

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
- `<lg type="stanza" num="N">` — a stanza.

### Poem `<lg>` Structure

```xml
<lg type="stanza" num="1">
    <l gn="7" n="1" rhyme="a" form="verse">Even as the sun...</l>
    <l gn="8" n="2" rhyme="b" form="verse">Had ta'en his last leave...</l>
  <lg type="couplet">
      <l gn="11" n="5" rhyme="c" rend="indent(2)" form="verse">Sick-thoughted Venus...</l>
```

---

## 11. Sonnet Structure

### `<sonnets>`

Container for all sonnets in the sonnets file.

### `<sonnet>`

A single sonnet.

| Attribute | Required | Type | Description |
|---|---|---|---|
| `num` | Required | Integer | Sequential number (1–154). |
| `chronnum` | Optional | Integer | Chronological ordering number. |

Child elements:
- `<lg type="quatrain" num="1">` — First quatrain.
- `<lg type="quatrain" num="2">` — Second quatrain.
- `<lg type="quatrain" num="3">` — Third quatrain.
- `<lg type="couplet">` — Closing couplet.

### Sonnet `<lg>` Internal Structure

Each quatrain/couplet `<lg>` holds its lines:

```xml
<lg type="quatrain" num="1">
    <l gn="1" n="1" rhyme="a" form="verse">From fairest creatures...</l>
    <l gn="2" n="2" rhyme="b" form="verse">That thereby beauty's rose...</l>
  ...
<lg type="couplet">
    <l gn="13" n="13" rend="indent(2)" rhyme="g" form="verse">Pity the world...</l>
  ...
```

Note: Couplet lines conventionally use `rend="indent(2)"`.

---

## 12. Inline Markup and Formatting

These elements appear within `<l>`, `<dir>`, `<roleDesc>`, and similar text-bearing elements.

### `<name>`

Marks a named entity in the text. `<name>` records *what* the words are; it carries no
formatting of its own. Appearance is recorded separately in `rend`, so the same tag serves
the modern editions (where names are set in roman) and the historical editions (where the
original often sets them in italic).

| Attribute | Required | Type | Description |
|---|---|---|---|
| `type` | Required | Enum | Entity type. Values: `"title"`, `"person"`, `"deity"`, `"religious"`, `"historical"`, `"place"`, `"song"`. |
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

### `<lb />`

A manual line break, used where the source material indicates a line break. Self-closing. No attributes.

### `<dropcap>`

An initial drop capital letter at the beginning of a speech (used primarily in historical editions).

| Attribute | Required | Type | Description |
|---|---|---|---|
| `type` | Required | Enum | Style: `"floral"` or `"regular"`. |

### `<char>`

An alternative character form using a special ligature or glyph.

| Attribute | Required | Type | Description |
|---|---|---|---|
| `value` | Required | String | The ASCII equivalent letter (e.g., `"E"`). |

Text content: The special glyph entity (e.g., `&#57358;`).

## 13. Foreign Language Tags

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

## 14. First Folio / Quarto / Historical Editions Format

### 14.1 Overview and File Location

Historical edition files are located in `first_folio_editions/`: the First Folio of 1623 text of 36 plays (`variant="first-folio"`), plus the Folio's front matter (`<frontmatter>` root).

Historical editions are companion files to the modern editions: they share character UUIDs with the corresponding modern play file. They represent distinct source texts encoded in a simplified schema focused on faithful transcription of the original.

### 14.2 Top-Level File Structure

```xml
<?xml version="1.0" encoding="UTF-8"?>

<play variant="first-folio" unique="hamlet">
  <titleStmt>...</titleStmt>
  <authors>...</authors>
  <edition>First Folio of 1623</edition>
  <fileDesc>...</fileDesc>
  <castList playtitle="Hamlet">...</castList>
  <act num="1">
    <acttitle>...</acttitle>
    <scene actnum="1" num="1">...</scene>
    <sceneref actnum="1" num="4">...</sceneref>
  </act>
  <actref num="3">
    <sceneref actnum="3" num="1">...</sceneref>
  </actref>
  <finis>
    <finistitle>FINIS.</finistitle>
  </finis>
  <endpersonae>...</endpersonae>  <!-- if present -->
</play>
```

Poem-type historical editions (Venus and Adonis Q1, Rape of Lucrece Q1, etc.) use `<poemintro>` and `<poembody>` instead of acts and scenes, matching the pattern of the standard `<poem>` files. Manuscript files may include a `<manuscript>` description block.

### 14.3 Schema Differences from Standard Editions

Historical edition files differ from the standard editions as follows:

| Feature | Standard Edition | Historical Edition |
|---|---|---|
| Root element | `<play variant="ps">` | `<play variant="first-folio">` |
| `<titleStmt>` | Full with common/abbr/translated titles | Only `type="short"` and `type="main"`; `<title type="main">` may contain `<lb/>` for original title-page line breaks |
| Edition | — | Single `<edition>` element with plain-text label (e.g., `"First Folio of 1623"`) |
| Cast list | `<role>`, `<persaliases>`, `<roleDesc>` | Minimal: `<role short="...">` and `<persaliases>` only |
| Speaker element | `<speaker long="...">` | `<speaker short="...">` |
| Scene metadata | `<scenelocation>`, `<scenepersonae>` | Not present |
| `<scenetitle>` | Present in `<scene>` elements | Not required in `<scene>` elements; omission is valid |
| Stage directions | Structured `<stage>/<dir>/<action>` | Plain `<stage>` text element |
| `<dropcap>` | Not used | Used for the first letter of speeches |
| End matter | Not used | Optional `<endpersonae>` and optional `<finis>` |

### 14.4 `<edition>` (top-level, singular)

In historical edition files (not inside `<editions>`), a top-level `<edition>` element gives the edition description as plain text. It is a direct child of `<play>`, appearing after `<authors>`:

```xml
<edition>First Folio of 1623</edition>
<edition>First Quarto of 1603</edition>
<edition>Manuscript c. 1611</edition>
```

### 14.5 Cast List in Historical Editions

The `<castList>` in a historical edition contains `<castItem>` elements with the same UUID as the corresponding character in the modern edition file. The structure is simplified:

```xml
<castItem gender="male" id="91d29aa8-e85f-4d04-9a40-bb85c88d1e35">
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

`gender` is `"male"` or `"female"`.

### 14.6 Scene Alignment: `<actref>`, `<sceneref>`, and `<prologueref>`

Historical editions often do not divide the text into the same act/scene structure as the modern modern edition. Three elements handle alignment:

**`<act>`** — used when the historical source has act division markers at roughly the same locations as the modern edition.

| Attribute | Required | Type | Description |
|---|---|---|---|
| `num` | Required | Integer | Act number. Also acceptable: `actnum` (valid alternative in first_folio_editions files). |

**Note:** The `actnum` attribute is a valid alternative to `num` on `<act>` elements in first_folio_editions files. Both forms identify the act number and are treated equivalently.

**`<actref>`** — used when the modern edition has an act division but the historical source does not. The span of text corresponding to the modern act is wrapped in `<actref>` without adding visible act structure.

| Attribute | Required | Type | Description |
|---|---|---|---|
| `num` | Required | Integer | The corresponding modern act number. Also acceptable: `actnum` (valid alternative in first_folio_editions files). |

**Note:** The `actnum` attribute is a valid alternative to `num` on `<actref>` elements in first_folio_editions files.

Contains `<sceneref>` (not `<scene>`) elements.

**`<milestone>`** — two uses. With `type="start"` / `type="end"` and a `corresp`, a pair brackets the stretch of an original scene that modern editions divide off as a scene of their own (Cymbeline F1 2.4 → modern 2.5). Without a `type` (`<milestone actnum="5" num="2" />`), an empty marker at the point where a modern scene would fall that the edition has no text for at all.

**`<sceneref>`** — used when the modern edition has scene divisions but the historical source does not, or when scene boundaries differ. Marks the span of text corresponding to a modern scene.

| Attribute | Required | Type | Description |
|---|---|---|---|
| `actnum` | Optional | Integer | The corresponding modern act number. |
| `num` | Optional | Integer | The corresponding modern scene number. |

Contains direct dialogue (`<stage>`, `<sp>`) just like a `<scene>` element.

**`<prologueref>`** — used when the modern edition has a prologue scene but the historical source does not mark it as a separate scene.

| Attribute | Required | Type | Description |
|---|---|---|---|
| `actnum` | Optional | Integer | The corresponding modern act number. |
| `num` | Optional | Integer | Always `0` for prologue scenes. |

### 14.7 `<milestone>`

A marker for scene transitions in historical editions when scenes in editions overlap or don't align cleanly with modern scene breaks.

| Attribute | Required | Type | Description |
|---|---|---|---|
| `type` | Required | Enum | `"start"` or `"end"`. |
| `actnum` | Required | Integer | Act number. |
| `num` | Required | Integer | Scene number. |

Self-closing element.

### 14.8 `<endpersonae>`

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

### 14.9 `<frontmatter>`

Some historical editions include front matter from the original publication. This element appears after `<fileDesc>` and before `<castList>`.

Child elements observed:
- `<frontispiece>` — A frontispiece image reference.
- `<titlepage>` — The printed title page.
- `<dedication>` — A dedication. May contain `<dedtitle>`, `<dedsubtitle>`, `<dedsubtitlesub>`, `<dedauthor>`, `<dedbody>`, `<dedclosing>`.
- `<preface>` — An editorial preface.
- `<castList>` — A second cast list as it appeared in the front matter (e.g. *Double Falsehood*). When present, this duplicates the UUIDs of the primary `<castList>`.

### 14.10 `<finis>`

Optional closing statement at the end of a historical play edition. `<finis>` is not required — its absence in play-type or main play files is not an error. Many historical edition files include it, but omitting it is valid.

| Attribute | Required | Type | Description |
|---|---|---|---|
| `rend` | Optional | Enum | `"word"` to display without border decoration. |

Contains `<finistitle>` — the text of the closing statement (e.g., `"FINIS."`). May contain `<emph>` for italic formatting.

### 14.11 Historical Edition Speech Structure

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

## 15. Special Glyphs and Entities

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
```

---

## 16. Known Enumeration Values Summary

### 16.1 Variant Values

Values for the `variant` attribute on `<play>` and `<poem>`:

| Value | Description |
|---|---|
| `ps` | Standard PlayShakespeare.com edition (canonical plays) |
| `ps-poems` | PlayShakespeare.com poems and sonnets |
| `ps-apocrypha` | Apocrypha plays and poems |
| `first-folio` | First Folio of 1623 edition |

### 16.2 Character Gender Values

Values for `gender` on `<castItem>`:
`male`, `female`, `horse`, `dog`, `bear`, `lion`, `snake`, `asps`, `crocodile`

### 16.3 Action Types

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

### 16.4 Name Change (alias) Values

Values for `nameChange` on `<role>`:

| Value | Description |
|---|---|
| `disguise` | Character appears under a disguise name |
| `ghost` | Character appears as a ghost |
| `accession` | Character has changed title/name due to succession or office |

### 16.5 Line Form Values

Values for `form` on `<l>`:

| Value | Description |
|---|---|
| `verse` | Blank verse (iambic pentameter or other metrical verse) |
| `prose` | Prose |
| `rhyme` | Rhyming verse |
| `lyric` | Lyric/song verse (sung lines) |

### 16.6 Speaker/Stage Rend Values

| Value | Context | Description |
|---|---|---|
| `center` | `<speaker>` | Center-align (historical editions) |
| `word` | `<finis>` | Show only the word, without border lines |
| `hidden` | `<speaker>` | Hide the character name |
| `smallcaps` | `<speaker>` | Display in small caps |
| `indent(N)` | `<l>` | Indent by N syllables (shared verse lines) |
| `indent` | `<l>` | Single paragraph indent |
| `italic` | `<name>` | Name set in italic inside roman text; always on `type="title"` and `type="song"` |
| `noitalic` | `<name>` | Name set in roman inside italic text |
| `noitalic` | `<emph>` | Remove default italic formatting; inside `<name>`, the roman letters of a partly italic name |
| `ls8` etc. | `<emph>` | Letter-spacing value (historical editions) |

---

## 17. Dialect Indicators (scenedialect, dialect)

A scene-level indicator of a non-standard English dialect spoken in a scene.

### `<scenedialect>`

Container placed inside `<scene>`. Holds one or more `<dialect>`.

### `<dialect>`

```xml
<scenedialect><dialect short="cy">Welsh</dialect></scenedialect>
```

| Attribute | Required | Type | Description |
|---|---|---|---|
| `short` | Required | String | ISO-639 language/dialect code (e.g. `cy` for Welsh). |

Text content: the human-readable dialect name.

---

## 18. Additional Historical / First Folio Markup

Typographic and structural elements that appear in the historical editions (supplementing §9.2 and §14). They do not appear in the modern editions.

| Element | Description | Attributes |
|---|---|---|
| `<flourish />` | A typographic flourish/ornament rule (self-closing). | none |
| `<sup>` | Superscript text (e.g. abbreviations like `S`^`r`). | none |
| `<inline>` | A short inline interjection/fragment printed within another speaker's line (common in Folio compositor layout). | none |
| `<body>` | Body wrapper used inside some historical poem/dedication editions. | none |
| `<salutation>` | The salutation of a dedicatory letter (e.g. `To the Right HONOURABLE ...`). | none |
| `<closing>` | The closing of a dedicatory letter (e.g. `Your most Devoted ... Servant`). | none |
| `<toptitle>` | A top title block on a frontispiece; contains `<subtitle>`. | none |
| `<year>` | A publication year printed on a frontispiece/title page. | none |
| `<price>` | An inline price (e.g. a tavern bill in *1 Henry IV*, `<price>ii,d.</price>`). | none |

> See also §15 for `<dropcap>` and `<char>`.

---

## 19. Attribute Addenda

Attributes previously undocumented on their host elements:

| Element | Attribute | Description |
|---|---|---|
| `<role>` | `nameChanges` | Count of in-play name changes for the character. |

`xml:lang` (on `<title type="translated">`, `<foreign>`, etc.) uses ISO-639 codes.

---

## 20. TEI Alignment & Legacy Reference (PDF/DTD)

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
adds domain-specific elements (scene personae, dialect indicators and the
historical-edition typographic set) that have no direct TEI equivalent. The PDF's
"TEI Equivalent" column is preserved here in spirit by this note; consult the TEI P5
Guidelines (https://tei-c.org/release/doc/tei-p5-doc/en/html/) for the base elements.

---
