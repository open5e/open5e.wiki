```YAML
id: string # lower case hyphenated (aka kebab-case)
name: string # human readable name
level: integer # values 0 - 9, 0 signifies cantrip
school: string # lowercase, enum with possible values "conjuration", "evocation", "necromancy" etc.
ritual: boolean
casting time: string # possibly string[] for different casting times?
concentration: boolean
duration: string # possibly string[] for different durations?
range: string # possibly string[] for different ranges?
components:
  verbal: boolean
  somatic: boolean
  material: false | string
description: string[] # description split in paragraphs
at higher levels: string[] | null # paragraphs or null, possibly use empty array instead of
meta:
  damageTypes: string[] | null #with possible values "fire", "psychic", "necrotic", etc.
  classes: string[] | null #with possible values "druid", "wizard", "bard", etc.
  rolls: object[]
    index
      text: string #the roll text
      from: int #start position of string
      to: int #end position of string
      field: string #from properties in main section
  ...
links:
  self:
    href: string #link to location on our site
  refs: object[]
    object:
      text: string #link text
      href: string #link url
      start: int #start position of link text
      end: int #end position of link text
  ...
```