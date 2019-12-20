## Story

A satellite imagery provider wants a browser to display its product catalog. Each product is an image of a small area on Earth (about 50km wide).

## Design

The solution is built around MapCache serving selected products through its WMS/WMTS map services. Products are preprocessed to take the form of SQLite caches or Geopackages directly accessible by MapCache. Product selection takes place using dimension feature of those services. This is implemented with second level dimensions in MapCache, so that ne products can be added without interrupting MapCache service. 

## Mockup

In order to compare various implementation choices with respect to MapCache performance, a mockup is created inside a [[Docker|https://docs.docker.com/install/]] container or a [[Vagrant/|https://www.vagrantup.com/downloads.html]]/[[VirtualBox|https://www.virtualbox.org/]] virtual machine. It is presented here as a succession of iterations. Actual implementation is made available in [[jbo-ads/mapcache-mockup|https://github.com/jbo-ads/mapcache-mockup]] GitHub repository.

### Download

    $ git clone https://github/jbo-ads/mapcache-mockup.git

## Iteration #1

This is a basic container embedding an Apache HTTP server with a MapCache module. An OpenLayers browser is also provided to quickly check whether everything works fine.

### Selection

    $ cd mapcache-mockup
    $ git checkout iter-1

### Installation and startup

#### Docker

    $ sudo docker build --tag mapcache .
    $ sudo docker run

    $ sudo docker run -dit -p 8888:80 -v $(pwd):/share --name mapcache mapcache
    $ sudo docker exec -it mapcache /share/bin/setup.sh

#### Vagrant

    $ vagrant up

### Run

Open link at [[http://localhost:8888/ol/]] when using Docker or [[http://localhost:8080/ol/]] when using Vagrant.

### Basic observations

#### Client-side

On client-side, one can measure how long a tile or a map is served. This feature is provided by "Developer tools" or "Web developer" menu on common graphic web browsers. This is also possible on a Linux command line interface with a combination of `time` and `curl` commands, e.g.:

    $ time curl -s "http://localhost:8888/world/wmts?SERVICE=WMTS&REQUEST=GetTile&LAYER=world&TILEMATRIXSET=GoogleMapsCompatible&TILEMATRIX=0&TILEROW=0&TILECOL=0 > tile

    real    0m0.078s
    user    0m0.035s
    sys     0m0.013s

Client-side observations include all possible delays from local system load to network speed and actual Apache/MapCache execution. This gives information on actual user feeling about MapCache performance.

#### Server-side

On server-side, the main observation point is the Apache error log, which is time-tagged to the microsecond. It can be retrieved with following commands, depending on the MapCache container.

##### Docker

    $ sudo docker exec -it mapcache cp /var/log/apache2/error.log /share

##### Vagrant

    $ vagrant ssh -c "sudo cp /var/log/apache2/error.log /share" 

