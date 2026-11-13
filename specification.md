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
| `unique` | Optional | String | Unique slug identifier. The standard editions: `"sonnets"`, `"venus-and-adonis"`, `"rape-of-lucrece"`, `"passionate-pilgrim"`, `"lovers-complaint"`, `"phoenix-turtle"`, `"to-the-queen"`; the apocrypha: `"a-funeral-elegy"`, `"shall-i-die"`. |
| `trans` | Optional | Enum | `"no"` when the work has no modern translation. Set on the two apocryphal poems; the counterpart of `<play trans>`. |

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

| Attribute | Required | Type | Description |
|---|---|---|---|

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
| `<availability>` | Contains `<license>` with the text of the copyright/licence statement. `status` is `"free"`: these editions are published under the GFDL. TEI allows `"free"`, `"restricted"` or `"unknown"`. |

### `<editionStmt>`

Contains file version information.

Child element: `<edition n="...">` — the file version number (e.g., `n="6.0"`).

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
| `short` | Required | String | The abbreviated speaker tag used in `<speaker>` elements (e.g., `"HAM."`, `"1. CLO."`). Every speech tag matches one of these, with one exception: a bare `<speaker>ALL.</speaker>`, for which see below. |
| `nameChange` | Optional | Enum | Reason for alias. Values: `"disguise"`, `"ghost"`, `"accession"`. |

Text content: The full character name (e.g., "Hamlet", "Claudius, King of Denmark").

### `<persaliases>`

Container for alternate names or identities for a character (disguises, multiple characters
speaking together, title changes). Contains one or more `<role>` elements.

**A tag several characters speak under is declared on each of them.** `ALL. SEN.` ("All
Senators"), `ALL. RIOT.`, `ALL. CIT.`, `ALL. TRADES.` and the dozen others of that family each
appear as a `<role>` inside the `<persaliases>` of every character who joins in, so the speech
tag still resolves to cast members.

**The one tag that resolves to nobody is a bare `ALL.`** — 30 speeches across 16 files. It means
whoever is on stage at that moment, which is not a fixed set, so it is deliberately not a cast
member: 15 of those files declare no `ALL.` at all, and only *The Birth of Merlin* happens to
have one. Anything that joins speeches to characters must expect it and attribute the speech to
the scene's present company rather than dropping it.

### `<roleDesc>`

A prose description of the character, as plain text.

### 6.2 Historical Edition Cast Items

In historical editions (`first-folio`, `first-quarto`, etc.), `<castItem>` has only:
- `gender` attribute
- `category` attribute (always `"minor"` in observed data)
- `id` attribute (UUID, matching the standard edition)
- `<role short="...">` — character name and abbreviated tag
- `<persaliases>` — containing `<role short="...">` elements with no text content, listing all spelling variants for the character's abbreviated name in that edition
- `variant` attribute — on an edition that prints a cast list of its own, marks a `<castItem>` belonging to one witness only: `"first-octavo"`, `"first-quarto"`, `"second-quarto"` (*Double Falsehood* O1, *Romeo and Juliet* Q1/Q2)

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
| `alias` | Optional | String | The tag the character is listed under *in this scene* when it differs from `short` — a disguise, a ghost, or a name taken on (`<scenepersona short="HEL." alias="PIL.">`, Helena as the Pilgrim). The same value appears on the `<actor>` / `<recipient>` of that scene's stage directions. |
| `type` | Optional | Enum | `"dead"` for a corpse carried on stage. See §32 for how corpses are catalogued. |

Text content: Full character name.

### `<prologue>`

A prologue speech block, appearing within `<act>` at the same level as `<scene>`. Attributes are identical to `<scene>`:

| Attribute | Description |
|---|---|
| `actnum` | Act number this prologue introduces. |
| `num` | Always `0`. |

Contains the same child elements as `<scene>`: `<scenetitle type="prologue">`, `<scenepersonae>`, `<stage>`, `<sp>`.

### `<epilogue>`

An epilogue speech block, appearing after all `<act>` elements at the top level of `<play>`. It
takes the same attributes as `<prologue>`: `actnum`, `num`, `minutesRunning`,
`numberOfProseWords`, `numberOfVerseWords`, `numberOfLines`, `corresp`.

Contains `<scenetitle type="epilogue">`, `<scenepersonae>`, `<stage>`, `<sp>`.

### `<finis>`

Optional closing statement at the end of a work. Used in historical editions and occasionally in standard editions. Not required — its absence is not an error in either play-type FF files or main play files.

| Attribute | Required | Type | Description |
|---|---|---|---|
| `rend` | Optional | Enum | `"word"` to display only the word without border lines; `"word right"` to set that word to the right (one instance). |

Contains `<finistitle>` — the finis text (e.g., "FINIS."). May contain `<emph>` for italic formatting.
`<finistitle>` takes `rend="handwriting"` where the facsimile's finis is written by hand rather
than printed (*Much Ado About Nothing* Q1).

### `<actfinis>`

Used within an `<act>` to indicate a closing statement at the end of an individual act (in historical editions).

| Attribute | Required | Type | Description |
|---|---|---|---|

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

A grouping of lines: in sonnets and poems, a structural unit (stanza, quatrain, couplet).

| Attribute | Required | Type | Description |
|---|---|---|---|
| `type` | Optional | Enum | In poems/sonnets: `"stanza"`, `"quatrain"`, `"couplet"`. See the table below. |
| `num` | Optional | Integer | Sequential number of the unit (for quatrains in sonnets, and for stanzas). |
| `rhyme` | Optional | String | The group's rhyme scheme in capitals, one letter per line (`"ABAB"`, `"AABB"`, `"AB"`, `"ABABAB"`, `"AAAAA"`). Used on the verse letters and songs inside the historical editions; the per-line `<l rhyme>` carries the same information one line at a time, in lower case. |

**`type` values:**

| Value | Meaning | Where it occurs |
|---|---|---|
| `type="stanza"` | A stanza of a poem. Numbered with `num`. | all poems |
| `type="quatrain"` | A four-line group. Numbered with `num` in the sonnets (1–3). | sonnets, poems |
| `type="couplet"` | A two-line group — the closing couplet of a sonnet, or the closing pair of a stanza. | sonnets, poems |

A three-line group is a `<tercet>` element in these files rather than an `<lg>`.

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
| `type` | Optional | Enum | A line belonging to a titled block rather than the work's verse: `"argument"` (the Argument before *The Rape of Lucrece*), `"ded"` (a line of the prose dedication or epistle in the historical poem quartos), `"couplet"` (*The Tempest* F1). |
| `lb` | Optional | Integer | Line break count (used for long prose passages that span multiple print lines). |
| `rhyme` | Optional | String | Rhyme scheme letter (e.g., `"a"`, `"b"`, `"g"`). Used in sonnets and poems. |
| `edition` | Optional | String | Marks a line that belongs to one early edition of a work that survives in several. Used in Mucedorus, where 27 lines are marked `"Q1"` as found only in the First Quarto. |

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

Container for a stage direction. Normally holds a `<dir>` and an `<action>`. Twenty of the corpus's
10,252 `<stage>` elements have no `<dir>`: they record a presence or a departure the edition prints
no direction for — a character carried over from the previous scene, or one revealed where the
original says nothing (*Romeo and Juliet* 4.5, *Henry IV Part 2* 4.5).

| Attribute | Required | Type | Description |
|---|---|---|---|
| `sgn` | Optional | Decimal | Global stage direction number (decimal notation: previous line's `gn` + two-digit sequential suffix, e.g., `"1322.01"`). |
| `sn` | Optional | Decimal | Scene-level stage direction number. |
| `lb` | Optional | Integer | `"1"` to start the direction on a new line. Used for the items of *Henry VIII* 4.1's coronation procession, each of which is its own `<stage>`. |

Stage directions can appear:
- Between speeches (at scene level)
- Within a `<sp>` between `<speaker>` and `<lg>` elements (e.g., for read actions)

### `<dir>`

The actual stage direction text. May contain inline markup such as `<foreign>` and `<name>`.

**It carries no attributes** — not one `<dir>` in the corpus has any. What a direction *does* is
classified on its sibling `<action>` elements, never on the `<dir>` itself, so code looking for a
`type` on `<dir>` finds nothing and should read the `<action>` children instead.

### `<action>`

Structured encoding of a stage direction action.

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
| `alias` | Optional | String | The tag the character goes by in this scene when it differs from their cast-list name — a disguise, a ghost, a name taken on. Matches the `alias` on that scene's `<scenepersona>`. **Two shapes occur** and a reader must accept both: most files put the cast-list tag in the element and the scene tag in `alias` (`<actor alias="PIL.">HEL.</actor>`, 375 references), while *Henry VI Part 3*, *Richard III*, *Coriolanus*, *A Midsummer Night's Dream*, *Henry VIII* and *Richard II* do the reverse (254). Each file is consistent in itself apart from *Macbeth*, *Henry VI Part 1*, *A Midsummer Night's Dream* and *Thomas of Woodstock*, which carry a handful of each. |

Text content: The abbreviated character name — **except for a mute collective**, which is
named by its `<role>` text instead. Every character of category `major`, `supporting`, `minor`,
`ensemble` or `animal` is referred to by its `short` tag, all 20,698 references without exception;
a cast item of category `extra` is referred to by its display name in 512 of 615 references
(`<actor>Attendants</actor>`, not `<actor>ATTENDANTS.</actor>`), because an unnamed part that
never speaks has no printed speaker tag for a `short` to abbreviate. That covers both a crowd
(Attendants, Lords, Gentlemen) and a single unnamed person (Attendant, Servant, Officer, Guard,
Man): 41 of the 182 `extra` cast items are singular. Eight collectives are still spelled both ways
within one file — Attendants in *Richard II*, *Pericles*, *Titus Andronicus* and *Twelfth Night*,
Lords in *Pericles*, Soldiers in *Henry VI Part 1*, Gentlemen in *Othello* and the Guard in
*Richard III* — so a reader must accept either form.

A direction that moves **one unnamed member** of a crowd ("Exit an Attendant", "Exit one
of his men") names that member in the singular, which matches no cast item at all: 84 such entries
across 14 files. They are deliberate — pointing them at the collective would mark the whole group
as having left — and a presence model should ignore an entry it cannot resolve rather than treat
it as the group.

### `<recipient>` (within `<stage>/<action>`)

The character receiving or being acted upon.

| Attribute | Required | Type | Description |
|---|---|---|---|
| `alias` | Optional | String | As on `<actor>`. |

Text content: The abbreviated character name, with the same mute-collective exception as on
`<actor>` above.

A character who is carried, borne, dragged, led out or brought on — who does not move under
their own power — is the `<recipient>` of the `enter` or `exit`, not an `<actor>` of it. See
§32, which also covers corpses and infants.

### `<death>` (within `<action>`)

**The manner of death may be given by a `<death>` element inside the direction, but rarely is.**
Of the 148 `<action type="death">` entries in the corpus just **three** carry one: *Richard II*'s
two executed servants (`axe`) and *Edward III*'s King of Bohemia (`in battle`). Every other death
direction records only that a death occurs.

The element takes no attributes.

Text content: The manner of death.

**The usual form** — *Hamlet* 5.2. The direction records only that he dies:
```xml
<stage sgn="3350.01" sn="243.01">
  <dir>King dies.</dir>
  <action type="death">
    <actor>KING.</actor>
  </action>
</stage>
```

**With a `<death>` element** — *Richard II* 5.5, one of the three. Note that the blow is a
separate `fight` action:
```xml
<stage sgn="2736.01" sn="106.01">
  <dir>Snatches an axe from a Servant and kills him.</dir>
  <action type="fight">
    <actor>K. RICH.</actor>
    <recipient>Servant</recipient>
  </action>
  <action type="death">
    <actor>Servant</actor>
    <death>axe</death>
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
- `<lg type="stanza" num="N">` — a stanza. It may hold
  `<lg type="stanzasmall">` sub-stanzas, which in turn hold `quatrain`/`couplet` groups.
- `<lg type="stanzalarge" num="N" id="...">` — a long undivided poem whose verse lines are
  direct `<l>` children.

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
| `type` | Required | Enum | Entity type. Values: `"title"`, `"person"`, `"deity"`, `"religious"`, `"historical"`, `"place"`, `"song"`, `"ship"`. |
| `rend` | Optional | Enum | How the name is set, where that differs from its surroundings. `"italic"` or `"noitalic"`. See the rules below. |
| `role` | Optional | String | In `<publicationStmt>`, used to mark the editor's role (e.g., `role="editor"`). |

#### `rend` values

A name inherits the style of the text around it. `rend` is used only where the name is set
differently from that text.

| Value | Meaning | Typical use |
|---|---|---|
| *(absent)* | The name looks like the text around it. | Names in the modern editions. Names inside historical stage directions, which are already italic. Names in the `<publicationStmt>` header. |
| `"italic"` | The name is set in italic inside roman text. | Names in the verse and prose of the historical editions, where the original prints them in italic. Every `type="title"` and `type="song"` (see below). |
| `"noitalic"` | The name is set in roman inside italic text. | A name the original prints in roman inside an italic stage direction, an italic letter, or a character description. |

`rend` is a statement about the source, not a rendering instruction: in the historical editions
it records what the printer did. In the modern editions no name carries `rend` except titles and
songs.

#### Titles and songs

`type="title"` and `type="song"` always take `rend="italic"`, in every file type and in every
block. Titles of works and of songs are italic by editorial convention, not by the typography of
any one source, and the attribute makes that explicit rather than leaving it to be inferred from
`type`. This holds even where the surrounding text is already italic, such as a song named inside
a historical stage direction: the attribute is kept for consistency.

```xml
<l gn="1419" n="354" form="prose">Can you play <name type="title" rend="italic">&#8220;The Murder of Gonzago&#8221;</name>?</l>
<name type="song" rend="italic">Come Away</name>
```

#### Ships

`type="ship"` marks a named vessel: the *Andrew* in *The Merchant of Venice*, the *Tiger* in
*Twelfth Night*, the *Katherine and Hugh* in *The London Prodigal*. A ship is not a person and not a place.

Beware the names that look like vessels and are not. The Tiger, the Phoenix, the Porpentine and the
Centaur in *The Comedy of Errors* are inns, and every other Tiger in the corpus is the animal. Sir
Andrew Aguecheek in *Twelfth Night* is a person, and shares his name with the ship in *The Merchant
of Venice*; the two are told apart by their line, not by their spelling.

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

In historical edition files, a top-level `<edition>` element gives the edition description as plain text. It is a direct child of `<play>`, appearing after `<authors>`:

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
- `<titlePage>` — The printed title page. Note the capital P: the element is `<titlePage>`.
- `<dedication>` — A dedication. May contain `<dedtitle>`, `<dedsubtitle>`, `<dedsubtitlesub>`, `<dedauthor>`, `<dedbody>`, `<dedclosing>`. An `author` attribute names the writer of the dedication where the dedication itself does not sign it.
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

The files are UTF-8, but characters outside ASCII are written as **numeric character
references** (`&#8217;` for a right curly apostrophe, `&#383;` for a long s) rather than as the
characters themselves. This section is the mapping: standard punctuation, accented and modified
letters, and the early-modern letterforms of the historical editions, which need the IM Fell types
to render (§15.4).

The tables below hold every glyph the corpus uses. A few rows are marked *(not used)*: the
letterform exists in the font and is available, but no file calls for it yet.

### 15.1 Entities, not literal characters

Write every non-ASCII character as `&#N;` in decimal, and an ampersand as `&#38;`. Named
entities are not used, `&amp;` included: both spell the same character, and one numeric form keeps
the sources uniform and greppable. Hexadecimal references (`&#x2019;`) are not used either.

The rule governs the **text of the works** — `<l>`, `<stage>` and the other body elements.
Front-matter fields that carry other languages are written as plain characters instead, chiefly
`<title type="translated">`, where the nineteen translated titles bring in Greek, Czech, Hungarian
and much else; so are the Greek passages in The Spanish Tragedy and Sejanus.

Both spellings parse to the same character, so a literal in body text is not an error in the
document — but it is invisible to any tool that reads the raw XML, and a search of the sources for
`&#8217;` silently misses it. The residue, all of it older material, is small:

| Character | Entity | Written literally | Files |
|---|---|---|---|
| right single quotation mark | `&#8217;` | 693 | 4 |
| em dash | `&#8212;` | 36 | 2 |
| left / right double quotation mark | `&#8220;` `&#8221;` | 20 each | 1 |
| e with acute | `&#233;` | 10 | 9 |
| left single quotation mark | `&#8216;` | 5 | 2 |
| e with grave | `&#232;` | 4 | 3 |

A further thirteen characters occur once or twice each as literals — à, ó, ē, ç, ê, ï, ú, ô, ß, ã,
œ, í, and a word joiner — each in one or two files. 804 literals in all, against roughly 400,000
entities.

### 15.2 Punctuation and spacing

| Entity | Glyph | Description | Used in |
|---|---|---|---|
| `&#34;` | " | Straight quotation mark | *(not used — the curly forms below are preferred)* |
| `&#38;` | & | Ampersand (never `&amp;`) | historical editions, apocrypha |
| `&#42;` | * | Asterisk, marking a printer's note | historical editions |
| `&#160;` | (NBSP) | Non-breaking space | historical editions |
| `&#8211;` | – | En dash | historical editions, apocrypha |
| `&#8212;` | — | Em dash | all |
| `&#8213;` | ― | Horizontal bar, for a dash set as a rule. Not in IM Fell, and does not need to be — it falls back to a long horizontal bar in most fonts | historical editions |
| `&#8216;` | ' | Left curly apostrophe (single) | all |
| `&#8217;` | ' | Right curly apostrophe (single) | all |
| `&#8220;` | " | Left curly quotation mark | all |
| `&#8221;` | " | Right curly quotation mark | all |
| `&#8222;` | „ | Low double quotation mark | historical editions |
| `&#8230;` | … | Horizontal ellipsis | modern editions |
| `&#8288;` | (WJ) | Word joiner (zero-width non-breaking space; used before hyphens) | modern editions, apocrypha |

### 15.3 Accented and modified letters

| Entity | Glyph | Fallback | Description | Used in |
|---|---|---|---|---|
| `&#198;` | Æ | AE | AE diphthong (uppercase) | historical editions |
| `&#199;` | Ç | C | C with cedilla | modern editions |
| `&#201;` | É | E | E with acute | modern editions |
| `&#223;` | ß | ss | Sharp s | historical editions |
| `&#224;` | à | a | a with grave | modern editions, apocrypha |
| `&#225;` | á | a | a with acute | historical editions, apocrypha |
| `&#226;` | â | a | a with circumflex | modern editions, historical editions |
| `&#227;` | ã | a | a with tilde (marks an omitted n or m) | historical editions |
| `&#230;` | æ | ae | ae diphthong (lowercase) | all |
| `&#231;` | ç | c | c with cedilla | modern editions |
| `&#232;` | è | e | e with grave (marks a sounded -ed) | all |
| `&#233;` | é | e | e with acute | all |
| `&#234;` | ê | e | e with circumflex | modern editions, historical editions |
| `&#235;` | ë | e | e with diaeresis | modern editions, apocrypha |
| `&#237;` | í | i | i with acute | historical editions, apocrypha |
| `&#238;` | î | i | i with circumflex | modern editions |
| `&#239;` | ï | i | i with diaeresis | apocrypha |
| `&#241;` | ñ | n | n with tilde | all |
| `&#242;` | ò | o | o with grave | historical editions |
| `&#243;` | ó | o | o with acute | historical editions, apocrypha |
| `&#244;` | ô | o | o with circumflex | historical editions |
| `&#249;` | ù | u | u with grave | apocrypha |
| `&#250;` | ú | u | u with acute | apocrypha |
| `&#252;` | ü | u | u with diaeresis (marks a syllable to be sounded, as `&#235;` ë does) | historical editions |
| `&#255;` | ÿ | y | y with diaeresis | historical editions |
| `&#257;` | ā | a | a with macron (marks an omitted n or m) | historical editions |
| `&#259;` | ă | a | a with breve | historical editions |
| `&#275;` | ē | e | e with macron (marks an omitted n or m) | historical editions |
| `&#333;` | ō | o | o with macron (marks an omitted n or m) | historical editions |
| `&#338;` | Œ | OE | OE diphthong (uppercase) | *(not used — only the lowercase œ occurs)* |
| `&#339;` | œ | oe | oe diphthong (lowercase) | historical editions, apocrypha |
| `&#363;` | ū | u | u with macron (marks an omitted n or m) | historical editions |
| `&#383;` | ſ | s | Long s (looks like an italic f) | historical editions |

The macron and tilde letters stand for a letter the compositor left out to save space:
`th&#275;` is *then* or *them*, `c&#333;ming` is *coming*. Expand them to the fallback letter plus
*n* or *m* when a modern reading is needed; the **fallback** column gives only the base letter.

### 15.4 Early-modern letterforms: the IM Fell types

The historical editions reproduce letterforms that the IM Fell types provide and an ordinary font
does not. The two faces used are **IM Fell English Pro** roman (`IMFeENrm29C.otf`) and italic
(`IMFeENit29C.otf`), from the IM Fell family published at
<https://github.com/severdia/IM-Fell-Fonts>. Without that font these characters render as a blank
or a box, and plain-text extraction loses them entirely — so every row below carries the letter to
substitute. Some of the sorts exist only in the italic face; the **face** column says which.

**Borrowed codepoints.** These are ordinary Unicode characters chosen because the IM Fell glyph at
that codepoint is the early-modern form. The Unicode name is *not* the reading.

| Entity | Codepoint | Unicode name | Reads as | Fallback | Face |
|---|---|---|---|---|---|
| `&#253;` | U+00FD | y with acute | *the*, or *th'* before a vowel | th' | both |
| `&#1266;` | U+04F2 | Cyrillic capital U with double acute | *Thou* | Y | both *(not used)* |
| `&#1267;` | U+04F3 | Cyrillic small u with double acute | *thou* | y | both |
| `&#7690;` | U+1E0A | D with dot above | alternate capital D with swash | D | italic *(not used)* |
| `&#7710;` | U+1E1E | F with dot above | alternate capital F | F | both |
| `&#7711;` | U+1E1F | f with dot above | alternate f | f | both *(not used)* |
| `&#7712;` | U+1E20 | G with macron | alternate capital G with swash | G | italic |
| `&#7774;` | U+1E5E | R with line below | alternate capital R without swash | R | italic *(not used)* |
| `&#7811;` | U+1E83 | w with acute | *which* | w | both |
| `&#7814;` | U+1E86 | W with dot above | capital W set as a double V | W | both |
| `&#7815;` | U+1E87 | w with dot above | w set as a double v | w | both |

`&#253;`, `&#1266;`/`&#1267;` and `&#7811;` are the abbreviations a printer set as a letter with a
small letter above it: *yᵉ* for *the*, *yᵘ* for *thou*, *wᶜʰ* for *which*. They stand for whole
words, so a plain-letter substitution leaves nonsense (`ý world` reads *the world*, not
*y world*); substitute the word.

**Private-use letterforms.** Alternate sorts with no Unicode codepoint of their own, mapped into
the private-use area by the font.

| Entity | Codepoint | Fallback | Description | Face |
|---|---|---|---|---|
| `&#57348;` | U+E004 | ct | ct ligature | both |
| `&#57352;` | U+E008 | sh | Long s + h ligature (ſh) | both |
| `&#57356;` | U+E00C | Q | Alternate Q with swash | italic *(not used)* |
| `&#57357;` | U+E00D | Q | Alternate cursive Q | italic |
| `&#57358;` | U+E00E | E | Alternate E with rounded sides | italic |
| `&#57359;` | U+E00F | N | Alternate N with swash | italic |
| `&#57360;` | U+E010 | P | Alternate P with swash | italic |
| `&#57361;` | U+E011 | A | Alternate A with swash | italic |
| `&#57362;` | U+E012 | M | Alternate M with swash | italic *(not used)* |

Because the swash capitals exist only in the italic face, they are used only where the surrounding
text is italic — stage directions, proper names and title pages. The font defines further
private-use glyphs beyond this range that the corpus does not use.

### 15.5 Ligatures

Two of the ligatures have no codepoint of their own and are written as the letters they join; the
IM Fell faces carry the standard and discretionary ligature features, so the font joins them.

| Written as | Glyph | Fallback | Description | Face |
|---|---|---|---|---|
| `&#64256;` | ﬀ | ff | **ff** ligature — see §15.6 | both |
| `&#64257;` | ﬁ | fi | fi ligature | both |
| `&#64258;` | ﬂ | fl | fl ligature | both |
| `&#64259;` | ﬃ | ffi | ffi ligature | both |
| `&#64260;` | ﬄ | ffl | ffl ligature | both |
| `&#64261;` | ﬅ | ft | **ft** ligature — see §15.6 | both |
| `&#64262;` | ﬆ | st | st ligature | italic |
| `&#383;&#383;` | ſſ | ss | Double long s, written as two long s — see §15.6 | both |
| `&#383;t` | ﬅ | st | Long s + t, written as a long s and a t | both |

### 15.6 Two pairs that are easy to confuse: ﬅ / ſt and ﬀ / ſſ

The two readings of this sort are separated by how it is written: `&#64261;` (U+FB05) is the **ft**
ligature, and a long s joined to a t is written as the two letters `&#383;t` and left to the font,
or as `&#64262;` ﬆ in italic. The codepoint's own Unicode name, *latin small ligature long s t*,
says the opposite, which is the source of the confusion — but the convention above is the one to
follow.

Where it sits decides the reading. It occurred 537 times across 36 historical editions, of which
110 were *st* and have been corrected to `&#383;t`; the 427 that remain are all *ft*:

| Where | Occurrences | Reading | |
|---|---|---|---|
| running text — `<l>`, `<stage>` | 427 | **ft** | correct as `&#64261;` |
| running text | 2 | *st* | corrected — both were `fi&#64261;s`, *fists* (The Puritan F3 line 45, Sir John Oldcastle F3 line 93) |
| `<role short="…">` speech prefixes in `<castList>` | 108 | *st* | corrected — every one was a character's name |

Correcting the prefixes also repaired a join. The `<role short>` entries inside `<persaliases>`
record each printed spelling of a speech prefix, and they are matched against the `<speaker>`
bodies, `<actor>`, `<recipient>` and `<scenepersona>` in the same file — which spell these names
with `&#383;t`. 106 of the 108 therefore matched nothing in their own file; after the correction,
all but five do.

The running text is *ft* almost without exception: *after* (97), *soft* (43), *often* (39),
*swift* (19), *bereft*, *gifts*, *theft*, *shift*, *craft*, *thrift*, *witchcraft*, and the less
obvious *Fi&#64261;* (Fift, for *fifth*), *&#64257;&#64261;eene* (fifteene), *ri&#64261;* (drift,
shrift, unthrifts), *tu&#64261;* (tuft, stuft), *cle&#64261;* (cleft), *the&#64261;* (theft),
*li&#64261;ed* (lifted), *&#383;i&#64261;* (sift) and *he&#64261;ed* (hefted). A word test alone
mis-sorts several of these, because the *st* spelling of each is also an English word.

The speech prefixes are the opposite case, and unambiguous, because the cast list gives each
character's full name beside the abbreviation:

| Prefix | Character | Prefix | Character |
|---|---|---|---|
| `Gho&#64261;.` | Ghost | `Pi&#64261;.`, `Pi&#64261;ol` | Pistol |
| `Ho&#64261;.`, `Ho&#64261;e&#64256;e.` | Host, Hostess | `Ba&#64261;.`, `Ba&#64261;ard` | Bastard |
| `Con&#64261;.`, `Con&#64261;ance`, `Con&#64261;able` | Constance, Constable | `Glo&#64261;.`, `Glo&#64261;er.` | Gloster |
| `Fal&#64261;.`, `Fal&#64261;affe` | Falstaffe | `Ha&#64261;.`, `Ha&#64261;ings` | Hastings |
| `Iu&#64261;.`, `Iu&#64261;ice` | Justice | `Prie&#64261;.` | Priest |
| `We&#64261;.` | Westmoreland | `Wor&#64261;.` | Worcester (as *Worster*) |
| `O&#64261;.`, `O&#64261;ler.` | Ostler | `Tap&#64261;er.` | Tapster |
| `Mu&#64261;.` | Mustardseed | `Min&#64261;.`, `Min&#64261;rel.` | Minstrel |
| `Tip&#64261;.` | Tipstaff | `Co&#64261;.` | Costard |
| `Mode&#64261;.`, `Mode&#64261;ia.` | Modestia | `O&#64261;or.`, `O&#64261;orius.` | Ostorius |
| `Philo&#64261;.`, `Philo&#64261;rate.` | Philostrate | `E&#64261;r.`, `E&#64261;rild.` | Estrild |
| `Ne&#64261;.`, `Ne&#64261;or.` | Nestor | `Mi&#64261;. Ba.` | Mistress Ba. |
| `Po&#64261;.` | Post | `Go&#64261;.` | Ghost |

#### `&#64256;` ﬀ and `&#383;&#383;` ſſ

`&#64256;` is the **ff** ligature and a double long s is written `&#383;&#383;`, and the corpus
mixed them the same way, in the same places. Of 1,008 uses, 199 were a double long s and have been
corrected; the 809 that remain are all *ff*:

| Where | Occurrences | Reading | |
|---|---|---|---|
| `<l>` / `<stage>` | 799 | **ff** | correct as `&#64256;` |
| `<l>` | 1 | *ss* | corrected — `kindne&#64256;`, *kindnesse* (The Puritan F3) |
| `<speaker>` bodies | 159 | *ss* | corrected |
| `<speaker>` bodies | 7 | **ff** | correct — *Fal&#383;ta&#64256;e.*, *O&#64256;.*, *O&#64256;icer.* |
| `<role short="…">` prefixes | 39 | *ss* | corrected |
| `<role short="…">` prefixes | 3 | **ff** | correct — the same three names |

The corrected prefixes are *Me&#64256;.* Messenger, *Ba&#64256;.* Bassanio, *Ro&#64256;.*
Rosencrantz, *Ro&#64256;e* Lord Ross, *Ca&#64256;.* Cassandra, *Amba&#64256;.* Ambassador,
*A&#64256;a.* Assaracus, *Nerri&#64256;.* Nerissa, *Ie&#64256;ca.* Jessica, *Vle&#64256;.* Ulysses
and *Ho&#64261;e&#64256;e.* Hostess — which needed both corrections to reach the
`Ho&#383;te&#383;&#383;e.` the text uses.

The running text is *ff* without real exception, and a word test alone is worse here than for
`&#64261;`, because an `&#57348;` ct ligature inside the word hides the reading: `e&#64256;e&#57348;`
is *effect*, not *esse*, and `ru&#64256;el` is *ruffle* (the modern edition's own aligned line reads
"You should not ruffle thus"), not *Russell*. Expand every other ligature in the word before judging
this one.

#### `&#64257;` ﬁ and `&#383;i`

The same slip once more, in six speech-prefix spellings where a `&#64257;` ﬁ stood for a long s
followed by an i: `Doll a&#64257;de.` for `Doll a&#383;ide.`, `&#64257;r Iohn` for
`&#383;ir Iohn`, `Ro&#64257;lio.` for `Ro&#383;ilio.`, `Ambo &#64257;ir,`. All corrected. Elsewhere
`&#64257;` is always a genuine *fi*.

### 15.7 Encoding an alternate form explicitly

A glyph can be wrapped in `<choice>` to record the modern reading alongside the original sort:

```xml
```

This is the exception, not the rule: the corpus uses `<choice>` seven times, in two files
(Henry V and Henry VIII, First Folio). Everywhere else the entity stands on its own and the
fallback comes from the tables above.

### 15.8 Loose ends

Nothing in the body text of the corpus falls outside the tables above: every non-ASCII character is
either written as one of these entities or is Greek, which is written as literal Greek in The
Spanish Tragedy and Sejanus and is deliberately outside this mapping.

Nothing is open in the mapping itself.

Two data matters are left over, both in the historical editions and neither about glyphs. **The
speech-prefix join is sound**: attribution runs through `<speaker short="…">`, whose value matches
a `<role short>` in the cast list, and 59,875 of the 59,882 speeches resolve that way. The seven
that do not are a bare `All.` with `short="ALL."` in five quartos, where no character lists `ALL.`
among its aliases.

Separately, 84 of the 6,004 printed spellings listed in `<persaliases>` never occur in their own
file. They are inert — a listed spelling simply never matches — but they fall into three kinds: 50
have no counterpart in the text at all, 25 differ only by punctuation or case (`Ca&#383;tile`
against `Ca&#383;tile,`; `Alb` against `Alb.`), and 9 disagree about the long s. Those nine are
worth a look because in five of them the **text** has the plain letter where a facsimile wants
`&#383;` (The Spanish Tragedy Q4 prints `Cas.`, `Chris.`, `Embas.`, `Mes.`).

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
| `death` | Character dies. A `<death>` child is optional and rare — 3 of 148 |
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
| `<actref>` | `num` | The act number, optionally with a letter suffix (`"3a"`, `"4a"`, `"5a"` in *Pericles* F3) where the edition prints one act's text in more than one block and each block needs its own reference. |
| `<speaker>` | `rend` | `"center"`, `"hidden"`, `"italic"`, `"handwriting"` — the last for a prefix written in by hand in the facsimile. |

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
