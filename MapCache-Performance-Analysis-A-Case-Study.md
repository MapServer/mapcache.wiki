## The story

A satellite imagery provider wants to offer its customers a browser to its product catalog. Each product is an image of a small area on Earth (about 50km wide).

## The design

The solution is built around MapCache serving selected products through its WMS/WMTS map services. Product selection takes place using dimension feature of those services: This is implemented with second level dimensions in MapCache. Products are preprocessed to take the form of SQLite caches or Geopackages directly accessible by MapCache.

## The mockup

In order to compare various implementation choices with respect to MapCache performance, a mockup is created inside a Docker container.