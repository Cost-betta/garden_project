# Garden project
#### A project for working with hazelnut varieties, their identification, description, and selection of pollination pairs.


## I. Overview REST API

- `<hostname>/api/v1/identikit_hazelnut/cultivars/` - all cultivars.
- `<hostname>/api/v1/identikit_hazelnut/cultivars/1/` - the first cultivar.
- `<hostname>/api/v1/identikit_hazelnut/cultivars/?expand=allele` - all cultivars with alleles.
- `<hostname>/api/v1/identikit_hazelnut/cultivars/?alleles=3,3/` - all cultivars with alleles `3` or `3/`.
- `<hostname>/api/v1/identikit_hazelnut/cultivars/?expand=nut` - all cultivars with nuts.
- `<hostname>/api/v1/identikit_hazelnut/cultivars/?expand=leaf` - all cultivars with leafs.
- `<hostname>/api/v1/identikit_hazelnut/cultivars/?name=Бар` - all cultivars name containing the word `Бар`. Example: `Барбакан`, `Барра`, `Барселона`, `Губенский-Барселонский` ,,,
- `<hostname>/api/v1/identikit_hazelnut/cultivars/?names=Барс,густ,гигант` - all cultivars names containing the word `Барс`, `густ`, `гигант`. Example: `Барселона`, `Барселонский`. `Гигант Галле`, `Губенский-Барселонский`, `Густав`, ...
- `<hostname>/api/v1/identikit_hazelnut/cultivars/?country=RUS` - all cultivars from `RUSSIA`. May be - `ru` or `RU` or `RUSS` or `RUSSI` or `RUSSIA`.
- `<hostname>/api/v1/identikit_hazelnut/cultivars/?region=sea` - all cultivars from region `BLACK_SEA`. May be - `bl` or `bla` or `BLA` or `BLAC` or `BLACK` or ... 
- `<hostname>/api/v1/identikit_hazelnut/cultivars/?expand=allele&alleles=3,3/` - all cultivars with alleles which contain `3` or `3/`.
- `<hostname>/api/v1/identikit_hazelnut/cultivars/?pollinators=cosford` - all cultivars are pollinators for the `Cosford` cultivar.


## II. Installing
(coming soon)