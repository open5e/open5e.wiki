Issue: https://github.com/eepMoody/open5e/issues/171

# Current proposals

##JSON
* Could create either a light or heavy (structured) version. 
* Most demand has been for the light version but it may lack features users don't yet realize they need. 
* More common and trusted format for APIs.
* Requires more work to get off the ground. 
* Easier to keep old versions of.
* More well-defined schema, so clients are more likely to be correct.

### JSON Lite
[Proposal](https://github.com/eepMoody/open5e/wiki/Schema:-Lite-JSON)
* Could provide basic strings in a semi-structured format.
* Current implementation uses Node, which adds to our toolset and might introduce fragility to the build.

### JSON Lite with Extras
[Proposal](https://github.com/eepMoody/open5e/wiki/Schema:-Lite-JSON-with-Extras)
* Include basic info in the base structure to reduce logic required for display
* Extras object includes metadata about the item such as damage types, damage dice, classes with access, etc.
** A benefit of this is that none of this needs to be dealt with unless the API consumer wishes to do more complex work.

### JSON Structured
[Proposal](https://github.com/eepMoody/open5e/wiki/Schema:-Non-lite-JSON)
* Would provide more robust structure allowing more in-depth functionality of end-uses.
* Harder to design given the inherent unstructuredness of rules text

## Microdata/HTML
* Would provide more detailed structure out of the box and cover most features we could put in the heavy version of JSON. 
* Less familiar and trusted format for APIs. 
* Requires less work to get off the ground.
* Data is likely to change more often, requiring more versions or backwards-incompatible changes
* Doing versioning correctly will require more work and potentially require more storage
* Schema is potentially less well-defined, maybe causing more client bugs
* Possible to apply iteratively to existing RST without any custom code

# User Stories

I want to create a spellbook app that lets me figure out which spells my character can use.

I want to create a spellbook app that lets me pick a spell based on what it can do, eg. damage, certain effects, range, or other keywords in the descriptions.

I want to create a character-builder app that can level up a character and deal with multi-classing.

I want to build an encounter builder that can also include NPCs based on PC classes.

I'm building a Roll20 plugin and I want to be able to import monster stats automatically for SRD monsters.

I want to build a character sheet generator with support for spellbooks, feats, class, race and background.