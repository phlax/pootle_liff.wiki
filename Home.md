# Project X(LIFF)

Web
---

- XLIFF2 db schema
- de/serialization to/from db
- implement version history/submissions in XLIFF or adapters to de/serialize?
- Pootle layer to provide ~existing functionality against new architecture
- Indexing of files/groups/units to flatten schema

Toolkit
-------

- XLIFF based ttk - ie objectification closer to XLIFF rather than PO
- currently ttk supports XLIFF1.2 and converting to/from that format
  - as stop-gap its possible to convert OTHER_FORMAT > (PO) > XLIFF1.2 > XSLT to XLIFF2
- XSLT stylesheets to convert between XLIFF version formats and potentially XLIFF dialects
- XSLT can also be used for converting to/from other XML formats - ie Java XML
- ideally native XLIFF2 <> OTHER_FORMAT converters
