# PlayShakespeare.com XML Specification

**Version:** 0323
**Source authority:** the XML files in this repository.
**Scope:** this document describes the files in `playshakespeare_editions/`. It is generated from PlayShakespeare.com's internal specification, which also covers data these files do not carry.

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
13. [Known Enumeration Values Summary](#13-known-enumeration-values-summary)
14. [Dialect Indicators (scenedialect, dialect)](#14-dialect-indicators-scenedialect-dialect)
15. [TEI Alignment & Legacy Reference (PDF/DTD)](#15-tei-alignment--legacy-reference-pdfdtd)
16. [Characters Outside ASCII](#16-characters-outside-ascii)

---

## 1. Overview and File Types

The PlayShakespeare XML format encodes Shakespeare's plays, poems and sonnets: 39 plays, the Sonnets
and six other poems, in modern spelling.

Each work is one file, `playshakespeare_editions/ps_<work_name>.xml`. The root element is `<play>`
or `<poem>`. `tei_playshakespeare_editions/` holds a TEI P5 copy of each file; this document describes
the originals, not those copies.

---

## 2. Document Structure

### 2.1 Play File Top-Level Structure

```xml
<?xml version="1.0" encoding="UTF-8" ?>

<play variant="ps" unique="hamlet">
  <titleStmt>...</titleStmt>
  <authors>...</authors>
  <fileDesc>...</fileDesc>
  <castList>...</castList>
  <act num="1">
    <prologue actnum="1" num="0">...</prologue>   <!-- if present -->
    <scene actnum="1" num="1">...</scene>
    ...
  </act>
  ...
  <epilogue>...</epilogue>   <!-- if present -->
</play>
```

### 2.2 Poem File Top-Level Structure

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

---

## 3. Root Elements

### `<play>`

The root element for all play files.

| Attribute | Required | Type | Description |
|---|---|---|---|
| `variant` | Required | Enum | Edition type. See [Known Variant Values](#131-variant-values). |
| `unique` | Optional | String | Unique slug identifier for the work (e.g., `"hamlet"`, `"midsummer-nights-dream"`). |

**Example:**
```xml
<play variant="ps" unique="hamlet">
```

### `<poem>`

The root element for all poem and sonnet files.

| Attribute | Required | Type | Description |
|---|---|---|---|
| `variant` | Required | Enum | Always `"ps-poems"`. |
| `unique` | Optional | String | Unique slug identifier: `"sonnets"`, `"venus-and-adonis"`, `"rape-of-lucrece"`, `"passionate-pilgrim"`, `"lovers-complaint"`, `"phoenix-turtle"`, `"to-the-queen"`. |

---

## 4. Title and Metadata Block

### `<titleStmt>`

Container for all title elements. Immediately follows the root element.

### `<title>`

A title entry. Multiple `<title>` elements appear within `<titleStmt>`.

| Attribute | Required | Type | Description |
|---|---|---|---|
| `type` | Required | Enum | Type of title. Values: `common`, `main`, `short`, `abbr`, `translated`. A `<title>` inside a poem (the number above a stanza of *The Passionate Pilgrim*) has no `type`. |
| `xml:lang` | Conditional | BCP 47 language tag | Required when `type="translated"`. |

**Observed `type` values and their meanings:**

| Value | Meaning |
|---|---|
| `common` | The common, familiar title (e.g., "Hamlet") |
| `main` | The full formal title (e.g., "The Tragedy of Hamlet, Prince of Denmark") |
| `short` | Short display title |
| `abbr` | Standard abbreviation (e.g., `Ham`, `MND`, `Mac`) |
| `translated` | Title in another language; requires `xml:lang` attribute |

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

### `<subtitle>`

A secondary title inside a poem, in *The Passionate Pilgrim*, *The Phoenix and the Turtle* and *The
Rape of Lucrece*.

**Example:** `<subtitle>Threnos</subtitle>`

### `<authors>`

Container for one or more `<author>` elements.

| Attribute | Required | Type | Description |
|---|---|---|---|
| `status` | Optional | Enum | `"apocrypha"`, on *Sir Thomas More* only. |

### `<author>`

The name of an author. Text content only. Multiple `<author>` elements appear when co-authorship is
established or likely.

**Example:**
```xml
<authors>
  <author>William Shakespeare</author>
  <author>John Fletcher</author>
</authors>
```

---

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
| `<availability>` | Contains `<license>` with the text of the licence statement. `status` is `"free"`: these editions are published under the GFDL. TEI allows `"free"`, `"restricted"` or `"unknown"`. |

### `<editionStmt>`

Contains file version information.

Child element: `<edition n="...">` — the file version number (currently `n="6.2"`).

---

## 6. Cast List (castList)

The cast list (`<castList>`) contains the dramatis personae.

### `<castList>`

Container for all cast entries.

| Attribute | Required | Type | Description |
|---|---|---|---|
| `playtitle` | Optional | String | The play title, for display in the cast list heading. |

### `<castItem>`

Represents a single character in the cast.

| Attribute | Required | Type | Description |
|---|---|---|---|
| `gender` | Required | Enum | Character gender. Values: `male`, `female`; for an animal, its species: `dog`, `bear`, `asps`. |
| `id` | Required | UUID | A unique UUID for this character. |

Child elements of `<castItem>`:

| Element | Description |
|---|---|
| `<role>` | Character name and short identifier. |
| `<persaliases>` | Container for alternate names/identities. |
| `<roleDesc>` | Character description. |

### `<role>`

The character's name. Used both in `<castItem>` and in `<persaliases>`.

| Attribute | Required | Type | Description |
|---|---|---|---|
| `short` | Required | String | The abbreviated speaker tag used in `<speaker>` elements (e.g., `"HAM."`, `"1. CLO."`). Every speech tag matches one of these, except some bare `<speaker>ALL.</speaker>`, for which see below. |
| `nameChange` | Optional | Enum | Reason for alias. Values: `"disguise"`, `"ghost"`, `"accession"`. |

Text content: The full character name (e.g., "Hamlet", "Claudius, King of Denmark").

### `<persaliases>`

Container for alternate names or identities for a character (disguises, multiple characters
speaking together, title changes). Contains one or more `<role>` elements.

**A tag several characters speak under is declared on each of them.** `ALL LORDS.`, `ALL SERV.`,
`ALL. CIT.` and others of that family each appear as a `<role>` inside the `<persaliases>` of every
character who joins in, so the speech tag still resolves to cast members.

**The one tag that usually resolves to nobody is a bare `ALL.`** It means whoever is on stage at that
moment, which is not a fixed set, so it is normally not a cast member. Anything that joins speeches
to characters must expect it and attribute the speech to the scene's present company rather than
dropping it.

### `<roleDesc>`

A prose description of the character. May contain inline markup such as `<name>`.

---

## 7. Play Structure: Acts, Scenes, Prologues, Epilogues

### `<act>`

One act of the play.

| Attribute | Required | Type | Description |
|---|---|---|---|
| `num` | Required | Integer | Act number (1–5 typically). |

### `<acttitle>`

The display title for the act (e.g., "Act 1").

### `<scene>`

One scene within an act.

| Attribute | Required | Type | Description |
|---|---|---|---|
| `actnum` | Optional | Integer | The act number this scene belongs to (same as the parent `<act>` `num` value). |
| `num` | Optional | Integer | Scene number within the act. |

Child elements within `<scene>`:

| Element | Description |
|---|---|
| `<scenetitle>` | Display title of the scene. |
| `<scenelocation>` | Location description for the scene. Left out of a prologue, chorus or induction section with no place (e.g. *The Winter's Tale* 4.1, Time). |
| `<scenepersonae>` | List of characters in this scene. |
| `<stage>` | Stage direction. |
| `<sp>` | A character speech. |

### `<scenetitle>`

The display title for a scene. Every scene, prologue and epilogue has one.

### `<scenepersonae>`

Container for character entries within a scene. Must contain at least one `<scenepersona>`.

**Who is listed.** Each character is listed under their own cast item. A joint speech tag from
`<persaliases>` (`ALL LORDS.`) is never a `<scenepersona>`; its members are listed one by one
instead. A silent group (Soldiers, Lords, Attendants) is a cast item like any other.

### `<scenepersona>`

One character in a scene.

| Attribute | Required | Type | Description |
|---|---|---|---|
| `short` | Required | String | The abbreviated character tag (e.g., `"KING."`, `"1. GENT."`). |
| `alias` | Optional | String | The tag the character is listed under *in this scene* when it differs from `short`: a disguise, a ghost, or a name taken on (`<scenepersona short="HEL." alias="PIL.">`, Helena as the Pilgrim). The same value appears on the `<actor>` / `<recipient>` of that scene's stage directions. |
| `type` | Optional | Enum | `"dead"` for a corpse carried on stage. |

Text content: Full character name.

### `<prologue>`

A prologue speech block, appearing within `<act>` at the same level as `<scene>`. Attributes are identical to `<scene>`:

| Attribute | Description |
|---|---|
| `actnum` | Act number this prologue introduces. |
| `num` | `0`; the second part of *The Taming of the Shrew*'s two-part induction has `00`. |

Contains the same child elements as `<scene>`: `<scenetitle>`, `<scenelocation>`, `<scenepersonae>`, `<stage>`, `<sp>`.

### `<epilogue>`

An epilogue speech block, appearing after all `<act>` elements at the top level of `<play>`. It
carries no attributes.

Contains `<scenetitle>`, `<scenepersonae>`, `<stage>`, `<sp>`.

---

## 8. Dialogue: Speeches and Lines

### `<sp>` (Speech)

The wrapper for a single character's speech. Contains one `<speaker>` and one or more `<l>` lines, and
may contain a `<stage>`. It carries no attributes.

### `<speaker>`

The abbreviated speaker name.

| Attribute | Required | Type | Description |
|---|---|---|---|
| `long` | Optional | String | The full character name (e.g., `"Barnardo"`). |
| `alias` | Optional | String | Former name of the character (for name changes), or abbreviation when multiple characters speak simultaneously. |

Text content: The abbreviated speaker name (e.g., `"BAR."`, `"KING."`, `"1. CLO."`).

### `<lg>` (Line Group)

A grouping of lines in the sonnets and poems: a structural unit (stanza, quatrain, couplet). Speeches
in the plays hold their `<l>` elements directly.

| Attribute | Required | Type | Description |
|---|---|---|---|
| `type` | Required | Enum | `"stanza"`, `"stanzasmall"`, `"quatrain"` or `"couplet"`. See the table below. |
| `num` | Optional | Integer | Sequential number of the unit (for quatrains in sonnets, and for stanzas). |

**`type` values:**

| Value | Meaning | Where it occurs |
|---|---|---|
| `type="stanza"` | A stanza of a poem. Numbered with `num`. | poems |
| `type="stanzasmall"` | A sub-stanza inside a stanza, holding its own groups: a quatrain and a couplet, or a quatrain alone. Unnumbered. | *The Passionate Pilgrim* |
| `type="quatrain"` | A four-line group. Numbered with `num` in the sonnets (1–3). | sonnets, poems |
| `type="couplet"` | A two-line group: the closing couplet of a sonnet, or the closing pair of a stanza. | sonnets, poems |

A three-line group is a `<tercet>` element rather than an `<lg>`.

**Speech:**
```xml
<sp>
  <speaker long="Barnardo">BAR.</speaker>
  <l gn="1" n="1" form="verse">Who&#8217;s there?</l>
</sp>
```

**Song:**
```xml
<sp>
  <speaker long="Ariel">ARI.</speaker>
  <l gn="478" n="376" form="lyric" rend="indent(1)">Come unto these yellow sands,</l>
  ...
</sp>
```

### `<l>` (Line)

A single line of text (verse, prose, lyric, or rhyme).

| Attribute | Required | Type | Description |
|---|---|---|---|
| `gn` | Required | Integer | Global line number within the whole work. |
| `n` | Optional | Integer | Scene-level line number. The parts of a line shared between speakers carry the same number. |
| `form` | Optional | Enum | Line form. Values: `"verse"`, `"prose"`, `"rhyme"`, `"lyric"`. |
| `rend` | Optional | String | `"indent(N)"`, N from 1 to 10: how far the line is set in, for the later parts of a shared line and for verse layout. |
| `type` | Optional | Enum | `"argument"`: the Argument before *The Rape of Lucrece*. |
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

---

## 9. Stage Directions

Stage directions encode character action, movement, and production notes.

### `<stage>`

Container for a stage direction. Normally holds a `<dir>` and one or more `<action>` elements. A few
have no `<dir>`: they record a presence or a departure the edition prints no direction for.

| Attribute | Required | Type | Description |
|---|---|---|---|
| `sgn` | Optional | Decimal | Global stage direction number (decimal notation: previous line's `gn` + two-digit sequential suffix, e.g., `"1322.01"`). |
| `sn` | Optional | Decimal | Scene-level stage direction number. |
| `lb` | Optional | Integer | `"1"` to start the direction on a new line. Used for the items of *Henry VIII* 4.1's coronation procession, each of which is its own `<stage>`. |

Stage directions can appear:
- Between speeches (at scene level)
- Within a `<sp>`, before, between or after its lines

### `<dir>`

The actual stage direction text. May contain `<foreign>`.

**It carries no attributes.** What a direction *does* is classified on its sibling `<action>`
elements, never on the `<dir>` itself.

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
| `type` | Required | Enum | Type of action. See [Known Action Types](#133-action-types). |
| `offstage` | Optional | Enum | `"true"` if the action occurs offstage. |

Contains `<actor>` and/or `<recipient>` elements.

### `<actor>` (within `<stage>/<action>`)

The character performing the action.

| Attribute | Required | Type | Description |
|---|---|---|---|
| `alias` | Optional | String | A second tag for a character who goes by another name in the scene: a disguise, a ghost, a name taken on. **Two shapes occur** and a reader must accept both: most files put the cast-list tag in the element and the scene tag in `alias` (`<actor alias="PIL.">HEL.</actor>`); some do the reverse. |

Text content: the `short` of a cast item, or of a `<persaliases>` role (an alias, or a joint tag such
as `ALL LORDS.`). A silent part is referred to by its `short` like anyone else
(`<actor>ATTENDANTS.</actor>`).

A direction that moves **one unnamed member** of a crowd ("Exit an Attendant") names the crowd's cast
item.

### `<recipient>` (within `<stage>/<action>`)

The character receiving or being acted upon.

| Attribute | Required | Type | Description |
|---|---|---|---|
| `alias` | Optional | String | As on `<actor>`. |

Text content: as on `<actor>`.

A character who is carried, dragged, led out or brought on, who does not move under their own power, is
the `<recipient>` of the `enter` or `exit`, not an `<actor>` of it.

### `<death>` (within `<action>`)

The manner of a death. It is given only for the two servants Richard kills in *Richard II* 5.5; every
other `<action type="death">` records only that a death occurs. No attributes.

**The usual form** (*Hamlet* 5.2):
```xml
<stage sgn="3350.01" sn="243.01">
  <dir>King dies.</dir>
  <action type="death">
    <actor>KING.</actor>
  </action>
</stage>
```

**With a `<death>` element** (*Richard II* 5.5). The blow is a separate `fight` action:
```xml
<stage sgn="2736.01" sn="106.01">
  <dir>Snatches an axe from a Servant and kills him.</dir>
  <action type="fight">
    <actor>K. RICH.</actor>
    <recipient>1. EXT. SERV.</recipient>
  </action>
  <action type="death">
    <actor>1. EXT. SERV.</actor>
    <death>axe</death>
  </action>
</stage>
```

---

## 10. Poem Structure

### `<poemintro>`

The front matter of *Venus and Adonis* and *The Rape of Lucrece*. Contains:
- `<intro>` — an introductory phrase (the Latin epigraph of *Venus and Adonis*).
- `<dedication>` — the dedication.

### `<intro>`

A subsection of `<poemintro>` for introductory text such as an epigraph. Contains `<l>` elements with `gn` attributes.

### `<dedication>`

A subsection of `<poemintro>` for the dedication. Contains `<l>` elements with `gn` attributes and a `<dedauthor>` element.

### `<dedauthor>`

The author signature at the end of a dedication.

### `<poembody>`

The main body of a poem. Contains `<lg type="stanza" num="N">` elements, and in some poems a
`<subtitle>`; in *The Rape of Lucrece*, also the Argument, a single `<l type="argument">`.

### Poem `<lg>` Structure

```xml
<lg type="stanza" num="1">
  <l gn="7" n="1" rhyme="a" form="verse">Even as the sun...</l>
  <l gn="8" n="2" rhyme="b" form="verse">Had ta&#8217;en his last leave...</l>
  ...
  <lg type="couplet">
    <l gn="11" n="5" rhyme="c" rend="indent(2)" form="verse">Sick-thoughted Venus...</l>
    ...
  </lg>
</lg>
```

### `<tercet>`

A three-line stanza unit, in *The Passionate Pilgrim*. No attributes.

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

```xml
<sonnet num="1" ...>
  <lg type="quatrain" num="1">
    <l gn="1" n="1" rhyme="a" form="verse">From fairest creatures...</l>
    ...
  </lg>
  ...
  <lg type="couplet">
    <l gn="13" n="13" rend="indent(2)" rhyme="g" form="verse">Pity the world...</l>
    ...
  </lg>
</sonnet>
```

Note: Couplet lines conventionally use `rend="indent(2)"`.

---

## 12. Inline Markup and Formatting

These elements appear within `<l>`, `<dir>`, `<roleDesc>`, and similar text-bearing elements.

### `<name>`

Marks the title of a work named in the text, and the editor's name in `<publicationStmt>`. Names of
people and places are not tagged.

| Attribute | Required | Type | Description |
|---|---|---|---|
| `type` | Required | Enum | `"title"`, or `"person"` for the editor. |
| `rend` | Optional | Enum | `"italic"`, on every `type="title"`. |
| `role` | Optional | String | `"editor"`, in `<publicationStmt>`. |

**Example:**
```xml
<l gn="1419" n="354" form="prose">Dost thou hear me, old friend? Can you play <name type="title" rend="italic">&#8220;The Murder of Gonzago&#8221;</name>?</l>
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

**Language codes used:** `la` (Latin), `fr` (French), `it` (Italian), `nl` (Dutch), `es` (Spanish), `el` (Greek), `cy` (Welsh), `gd` (Scottish Gaelic), `ga` (Irish Gaelic), `art` (invented language).

---

## 13. Known Enumeration Values Summary

### 13.1 Variant Values

Values for the `variant` attribute on `<play>` and `<poem>`:

| Value | Description |
|---|---|
| `ps` | Plays |
| `ps-poems` | Poems and sonnets |

### 13.2 Character Gender Values

Values for `gender` on `<castItem>`:
`male`, `female`, `dog`, `bear`, `asps`

### 13.3 Action Types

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
| `death` | Character dies |
| `dance` | Characters dance |
| `dumbshow` | A dumbshow (mime sequence) |

Group exits also use `exit`; there is no `exeunt`.

### 13.4 Name Change (alias) Values

Values for `nameChange` on `<role>`:

| Value | Description |
|---|---|
| `disguise` | Character appears under a disguise name |
| `ghost` | Character appears as a ghost |
| `accession` | Character has changed title/name due to succession or office |

### 13.5 Line Form Values

Values for `form` on `<l>`:

| Value | Description |
|---|---|
| `verse` | Blank verse (iambic pentameter or other metrical verse) |
| `prose` | Prose |
| `rhyme` | Rhyming verse |
| `lyric` | Lyric/song verse (sung lines) |

### 13.6 Speaker/Stage Rend Values

| Value | Context | Description |
|---|---|---|
| `indent(N)` | `<l>` | Line set in by N, from 1 to 10 |
| `italic` | `<name>` | Always on `type="title"` |

---

## 14. Dialect Indicators (scenedialect, dialect)

A scene-level indicator of a non-standard English dialect spoken in a scene, in *Henry V* and *The
Merry Wives of Windsor*.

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

## 15. TEI Alignment & Legacy Reference (PDF/DTD)

This document supersedes two legacy descriptions of the format: `PlayShakespeare-XML-Specification.pdf`
(v0323), which uses old element names and lists elements that were never used, and
`playshakespeare.dtd`, a placeholder that never described these files.

**TEI heritage.** The schema is loosely modeled on TEI P5. Many element names are used directly with
their TEI meaning: `<sp>`, `<speaker>`, `<l>`, `<lg>`, `<stage>`, `<castList>`, `<castItem>`, `<role>`, `<roleDesc>`, `<titleStmt>`, `<fileDesc>`, `<publicationStmt>`, `<editionStmt>`, `<foreign>`, `<name>`, `<date>`.
Others, such as `<scenepersonae>`, `<scenedialect>` and `<recite>`, have no direct TEI equivalent. The
files in `tei_playshakespeare_editions/` are valid TEI P5; see the guidelines at
<https://tei-c.org/release/doc/tei-p5-doc/en/html/>.

---

## 16. Characters Outside ASCII

The files are UTF-8, but in the text of the works characters outside ASCII are normally written as
decimal character references (`&#8217;` for an apostrophe). An ampersand is `&#38;`. Translated titles
(`<title type="translated">`) are written as plain characters instead. Both spellings parse to the same
character.

These are all the characters outside ASCII that the files use, translated titles apart:

| Reference | Character | Description |
|---|---|---|
| `&#8212;` | — | Em dash |
| `&#8216;` | ‘ | Left single quotation mark |
| `&#8217;` | ’ | Right single quotation mark, also the apostrophe |
| `&#8220;` | “ | Left double quotation mark |
| `&#8221;` | ” | Right double quotation mark |
| `&#8288;` | (none) | Word joiner, invisible: keeps a dash on the same line as the word before it |
| `&#199;` | Ç | Capital c with cedilla |
| `&#201;` | É | Capital e with acute |
| `&#224;` | à | a with grave |
| `&#226;` | â | a with circumflex |
| `&#231;` | ç | c with cedilla |
| `&#232;` | è | e with grave |
| `&#233;` | é | e with acute |
| `&#234;` | ê | e with circumflex |
| `&#235;` | ë | e with diaeresis |
| `&#238;` | î | i with circumflex |
| `&#241;` | ñ | n with tilde |
