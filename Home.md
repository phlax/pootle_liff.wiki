# Project X(LIFF)

## Components

- [PyLIFF](/phlax/pyliff) (pyliff means bland or blunt in Welsh!)
- [DjangoLIFF](/phlax/django_liff)
- [PootleLIFF](/phlax/pootle_liff)

#### other?
- PoLIFF
- PropsLIFF


#### ttk2
- provide way to register above as plugins
- allow comparison/diffing between formats Pootle <> PO, XLIFF <> PO, PO <> properties etc, or 2 files of same format
  - https://github.com/amouat/diffxml
- serialization to plugin formats - ie save to Pootle, export to PO, dump as XLIFF1.2 etc

## Web

- [XLIFF2 db schema](/phlax/django_liff/blob/master/djliff/models.py)
- de/serialization to/from db
- implement existing features in XLIFF or adapters to de/serialize?
  - version history
  - comments
  - submissions
  - suggestions
  - TM
- Pootle layer to provide ~existing functionality against new architecture
- Indexing of files/groups/units to flatten schema
- question of how to deal with XLIFF with multiple `<file>` sections - ie mapping file/headers to Pootle TP structure

## Toolkit

- [XLIFF based ttk](/phlax/pyliff/blob/master/pyliff/__init__.py) - ie objectification closer to XLIFF rather than PO
- currently ttk supports XLIFF1.2 and converting to/from that format
  - as stop-gap its possible to convert OTHER_FORMAT > (PO) > XLIFF1.2 > XSLT to XLIFF2
- [XSLT stylesheets](/phlax/pyliff/blob/master/pyliff/xslt/xliff_1_2.xslt) to convert between XLIFF version formats and potentially XLIFF dialects
- XSLT can also be used for converting to/from other XML formats - ie Java XML
- ideally native XLIFF2 <> OTHER_FORMAT converters
- write tests to ensure integrity of OTHER_FORMAT > XLIFF > OTHER_FORMAT - with as many OTHER_FORMAT src files as poss
- currently no documented standards for converting XLIFF 2 - but some for [XLIFF 1.2](http://docs.oasis-open.org/xliff/v1.2/xliff-profile-po/xliff-profile-po-1.2-cd02.html)

## Problems

### Plurals

- Plural handling in XLIFF is unspecified 
  - additional elements can be defined and added, eg:
```
<pootle:plural type="x">
  <xliff:segment>
   <xliff:source>SOURCE</xliff:source>
   <xliff:target />
</pootle:plural>
```
  - another alternative is to use the id attribute to signify alternate forms:
```
<unit id="unit_id[0]" />
<unit id="unit_id[1]" />
<unit id="unit_id[many]" />
```
  - this is the suggested way to handle plural forms in XLIFF1.2:
    - http://docs.oasis-open.org/xliff/v1.2/xliff-profile-po/xliff-profile-po-1.2-cd02.html#s.detailed_mapping.tu.plural
  - https://wiki.oasis-open.org/xliff/XLIFF2.0/Feature/Plural%20Entries

### Alternate translations:
  - XLIFF1.1 had a `<alt-trans />` 
    - http://www.oasis-open.org/committees/xliff/documents/xliff-specification.htm#alt
  - afaict the current way is using `<mtc:match />` extension:
    - http://docs.oasis-open.org/xliff/xliff-core/v2.0/xliff-core-v2.0.html#matches

### Monolingual formats


Useful links
------------

- XLIFF docs - https://wiki.oasis-open.org/xliff/
