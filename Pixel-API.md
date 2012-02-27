# Pixel API

The Pixel API needs to return chunks of aligned pixels. Each pixel will have static and dynamic data associated with it. Pixels will be represented as maps:

```clojure
{:mod-v
 :mod-h
 :tres
 :hres
 :sample
 :line
 :start-idx
 :ndvi-ts
 :precl-ts
 :reli-ts
 :gadm-adm2
 :vcf
 :ecoregion-id
 :hansen-05
 :hansen-10}
```