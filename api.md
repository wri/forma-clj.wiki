# what resources do we have?
# use nouns
/IDN/pixels/
/pixels/
/forma/defor/

# default no clouds




/GADM/ # return list of gadm
/GADM/{ISO} # return list of GADM codes for IDN


FORMA
========

formats
--------
* .csv
* .json

aggregates
----------
* iso code
* gadm 1 code
* gadm 2 code
* countries
* provinces (gadm 1)
* subprovinces (gadm 2)
* ranked for countries/provinces/subprovinces

restrictions
------------
* admin by date
* admin by probability threshold
* ranking by date
* ranking by probability threshold
* ranking to top N

pixel queries
-------------
stub: cleared
* latest # most recent
* lat/lon 
* prob most recent
* prob timeseries
* date

/cleared/latest # return all most recent detections

/cleared/{lat}/{lon} # return true/false as of latest period, return date detected
/cleared?ll={lat},{lon}

/cleared/prob/{lat}/{lon} # return prob as of now
/cleared/prob?ll={lat},{lon}

/cleared/prob/all/{lat}/{lon} # return full ts, date start/stop, tres, sres
/cleared/prob/all?ll={lat},{lon}

/cleared/date/{lat}/{lon} # return date above threshold (default 50); else false
/cleared/date/?ll={lat},{lon}
/cleared/date/?ll={lat},{lon}&threshold=50


# aggregate by country
/{ISO} # return one number, representing all time; also include start/end date fields
{'IDN':'40,50', 'startdate':'2006-01-01', 'enddate':'2006-02-16', 'tres':'16', sres='500'}

/{ISO}?dateformat=seconds # ditto, but with unix epoch seconds instead of human readable 
{'IDN':'40,50', 'startdate':'2006-01-01', 'enddate':'2006-02-16', 'tres':'16', sres='500'}

/{ISO}/provinces
/{ISO}/subprovinces
/{ISO}/provinces?top={10}
/{ISO}/provinces/ranked
/{ISO}/provinces/ranked/10


# aggregates for all countries, most recent period
/countries
/countries/ranked/
/countries/ranked/10

/countries/last/year
/countries/last/month
/countries/last/year/5
/countries/last/month/50

/countries?ranked={10}
/countries?ranked=-1 # all
/countries?ranked=all

/countries/ranked/

# aggregates for all provinces
/provinces?top={10}

# aggregates for all subprovinces
/subprovinces

/countries/10


# aggregate by country and year or month
# should this be year:val or years, vals?
/{ISO}/years # return by year, date range
/{ISO}/months # return by month 







/cleared/prob/lat/lon?date= # return prob, date
/cleared/probs/lat/lon/minprob # return date above 50; else false

/prob/lat/lon/ # return defor prob ts; if not forest return error
/pr/

/IDN/?startDate=2000-1-1&endDate=2001-1-1
/IDN/years/?startDate=2000-1-1&endDate=2001-1-1
/IDN/months/?startDate=2000-1-1&endDate=2001-1-1


/IDN/?tres=16 # aggregate 16-day data
/IDN/?tres=months # aggregate to months


/IDN/?res=1000 # aggregate 1000m

# simple things should be simple
# complex things should be possible


# all queries should be based on WGS84 latlon

# I want a pixel TS
# seconds should be for midnight the morning of a given date
ndvi/sres/tres/2000/12/1/lat/lon/json/
{lat:1.00833333, lon:110.00833333, sres:500, tres:16, data:{2,1,2,3,4,2,2,4,5,8}, start:12342345, stop:212341234}

{metadata{lat:1.00833333, lon:110.00833333, sres:500, tres:16, start:12342345, stop:212341234}, data:{2,1,2,3,4,2,2,4,5,8}}

# I want a pixel TS with all cloudy/bad pixels replaced with nodata = -1
ndvi/sres/tres/lat/lon/dropcloudy/
{lat:1.00833333, lon:110.00833333, sres:500, tres:16, data:{2,1,-1,3,4,2,-1,4,5,8}}

?color=red&state=running&location=park


# I want all data for a country
# we don't want to send it all at once - huge, lots of bandwidth
# but I want something like this:

/iso/ndvi/sres/tres/query=count

# this gives
/iso/ndvi/sres/tres/query=vals,next




# I want a graph of a pixel TS
# use google charts?




ndvi/sres/tres/lat/lon/python/
ndvi/sres/tres/lat/lon/human/





# how do we deal with cloud cover?
# make people deal with them themselves?


# I want a bbox TS - should this be a raster?
ndvi/sres/tres/lat/lon/geotiff/
ndvi/sres/tres/ul/lr/json/


# I want a TS for a geographic area
