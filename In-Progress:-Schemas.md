Issue: https://github.com/eepMoody/open5e/issues/171

# Current proposals

##JSON
* Could create either a light or heavy (structured) version. 
* Most demand has been for the light version but it may lack features users don't yet realize they need. 
* More common and trusted format for APIs. 
* Requires more work to get off the ground. 
* Easier to keep old versions of. 
* Building in Node adds to our toolset and might introduce fragility to the build.

### JSON Lite
[Proposal](https://github.com/eepMoody/open5e/wiki/Schema:-Lite-JSON)
* Could provide basic strings in a semi-structured format.

### JSON Structured
[Proposal](https://github.com/eepMoody/open5e/wiki/Schema:-Non-lite-JSON)
* Would provide more robust structure allowing more in-depth functionality of end-uses.

##Microdata/HTML
* Would provide more detailed structure out of the box and cover most features we could put in the heavy version of JSON. 
* Less familiar and trusted format for APIs. 
* Requires less work to get off the ground. 
* Versioning may need to be more often and could potentially get storage-heavy.

# User Stories

