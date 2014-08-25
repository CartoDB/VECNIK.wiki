# vecnik use cases

these are a few use cases created from cartodb, we should support them. For the momento there is not one with labels. In some of them there is some small pieces of code to explain what the user should be able to do

### points
**NEW** http://cartodb.github.io/VECNIK/examples/points.html

### lines
**NEW** http://cartodb.github.io/VECNIK/examples/lines.html

### lines with complex style
http://cartodb.github.io/VECNIK/examples/network.html

- tasks:

```
  layer.filter({ cartodb_id: 80714 }).style('line-width': 10);
  layer.filter({ highway: 'motorway' }).fadeOut();
```

### bubble map
**NEW** http://cartodb.github.io/VECNIK/examples/bubble.html

- task to perform:

    - on hover
```
        layer.on('mouseover', function() {
            this.animate().scale(3) // bubble size * 3
        })

        layer.on('mouseout', function() {
            this.animate().scale(1) // original size
        })
```

  - filtering

```
        layer.filter({ region: 150 }).fadeOut()
```


### medium polygon with category map
the thing with this dataset is that russia polygon is inside a lot of tiles

**NEW** http://cartodb.github.io/VECNIK/examples/polygons.html

### huge polygons choropleth
**NEW** http://cartodb.github.io/VECNIK/examples/choropleth.html

- tasks to perform:
  - show/hide part of the polygons:
```
    layer.filter(function(f) { f.aland10 < 17397316751 }).fadeOut()
```
  - polygon outline highlight on hover
  - change style:

```
    layer.filter(function(f) { f.aland10 < 17397316751 }).animate().style('polygon-fill', #333);

    //animate from current color to #333
```

### density 
**NEW** http://cartodb.github.io/VECNIK/examples/density.html

### previous examples

**large polygons (world borders)**
[http://cartodb.github.io/VECNIK/examples/index.html#world](http://cartodb.github.io/VECNIK/examples/index.html#user=osmbuildings&table=world_borders&columns=name%2Clon&lat=48.34165&lon=15.99609&zoom=3&cartocss=%0A%23layer%20%5B%20lon%20%3C%3D%20179.219%5D%20%7B%0A%20%20%20polygon-fill%3A%20%23B10026%3B%0A%7D%0A%23layer%20%5B%20lon%20%3C%3D%2096.839%5D%20%7B%0A%20%20%20polygon-fill%3A%20%23E31A1C%3B%0A%7D%0A%23layer%20%5B%20lon%20%3C%3D%2043.772%5D%20%7B%0A%20%20%20polygon-fill%3A%20%23FC4E2A%3B%0A%7D%0A%23layer%20%5B%20lon%20%3C%3D%2023.654%5D%20%7B%0A%20%20%20polygon-fill%3A%20%23FD8D3C%3B%0A%7D%0A%23layer%20%5B%20lon%20%3C%3D%209.555%5D%20%7B%0A%20%20%20polygon-fill%3A%20%23FEB24C%3B%0A%7D%0A%23layer%20%5B%20lon%20%3C%3D%20-11.792%5D%20%7B%0A%20%20%20polygon-fill%3A%20%23FED976%3B%0A%7D%0A%23layer%20%5B%20lon%20%3C%3D%20-65.167%5D%20%7B%0A%20%20%20polygon-fill%3A%20%23FFFFB2%3B%0A%7D%0A%0A%23layer%20%7B%0A%20%20text-name%3A%20%5Bname%5D%3B%0A%20%20text-fill%3A%20%23000000%3B%0A%20%20text-halo-fill%3A%20%23ffffff%3B%0A%20%20text-halo-radius%3A%203%3B%0A%20%20text-face-name%3A%20sans-serif%3B%0A%20%20text-size%3A%2010px%3B%0A%20%20text-align%3A%20center%3B%0A%20%20line-color%3A%20%23ffffff%3B%0A%20%20line-width%3A%205%3B%0A%7D%0A%0A%23layer%3A%3Ahover%20%7B%0A%20%20polygon-fill%3A%20green%3B%0A%20%20line-color%3A%20%23ffffff%3B%0A%20%20line-width%3A%204%3B%0A%20%20text-name%3A%20%5Bname%5D%3B%0A%20%20text-fill%3A%20%23ffffff%3B%0A%20%20text-halo-fill%3A%20%23000000%3B%0A%20%20text-halo-radius%3A%203%3B%0A%20%20text-face-name%3A%20sans-serif%3B%0A%20%20text-size%3A%2015px%3B%0A%20%20text-align%3A%20center%3B%0A%7D)

**marker overlapping (populated places)**
[http://cartodb.github.io/VECNIK/examples/index.html#population](http://cartodb.github.io/VECNIK/examples/index.html#user=osmbuildings&table=populated_places&columns=pop_max&lat=48.03402&lon=9.40430&zoom=5&cartocss=%0A%23populated_places%7B%0A%20%20marker-fill-opacity%3A%200.8%3B%0A%20%20marker-line-color%3A%20%23FFF%3B%0A%20%20marker-line-width%3A%201.5%3B%0A%20%20marker-line-opacity%3A%201%3B%0A%20%20marker-width%3A%208%3B%0A%20%20marker-fill%3A%20%23FFFFB2%3B%0A%20%20marker-allow-overlap%3A%20false%3B%0A%7D%0A%23populated_places%20%5B%20pop_max%20%3C%3D%2035676000%5D%20%7B%0A%20%20%20marker-fill%3A%20%23B10026%3B%0A%7D%0A%23populated_places%20%5B%20pop_max%20%3C%3D%20534555%5D%20%7B%0A%20%20%20marker-fill%3A%20%23E31A1C%3B%0A%7D%0A%23populated_places%20%5B%20pop_max%20%3C%3D%20211138%5D%20%7B%0A%20%20%20marker-fill%3A%20%23FC4E2A%3B%0A%7D%0A%23populated_places%20%5B%20pop_max%20%3C%3D%20109023%5D%20%7B%0A%20%20%20marker-fill%3A%20%23FD8D3C%3B%0A%7D%0A%23populated_places%20%5B%20pop_max%20%3C%3D%2059575%5D%20%7B%0A%20%20%20marker-fill%3A%20%23FEB24C%3B%0A%7D%0A%23populated_places%20%5B%20pop_max%20%3C%3D%2031253%5D%20%7B%0A%20%20%20marker-fill%3A%20%23FED976%3B%0A%7D%0A%23populated_places%20%5B%20pop_max%20%3C%3D%2011739%5D%20%7B%0A%20%20%20marker-fill%3A%20%23FFFFB2%3B%0A%7D%0A&filter=)

**composition operations**
[http://cartodb.github.io/VECNIK/examples/index.html#comp-op](http://cartodb.github.io/VECNIK/examples/index.html#user=pluto&table=mn_mappluto_13v1&columns=numfloors&lat=40.73785&lon=-73.98938&zoom=19&cartocss=%23layer%20%7B%0A%20%20marker-fill%3A%20rgb(255%2C100%2C100)%3B%0A%20%20marker-width%3A%20100%3B%0A%20%20marker-line-color%3A%20%23000000%3B%0A%20%20marker-fill-opacity%3A%200.75%3B%0A%20%20marker-comp-op%3A%20lighten%3B%0A%20%20marker-allow-overlap%3A%20true%3B%0A%20%20%23layer%20%5Bnumfloors%20%3C%205%5D%20%7B%0A%20%20%20%20marker-fill%3A%20rgb(100%2C100%2C255)%3B%0A%20%20%7D%0A%7D%0A%0A%2F*%0Asrc-over%0Adst-over%0Asrc-in%0Adst-in%0Asrc-out%0Adst-out%0Asrc-atop%0Adst-atop%0Adarken%0Alighten%0Axor%0A*%2F)

**fill patterns**
[http://cartodb.github.io/VECNIK/examples/index.html#fill-pattern](http://cartodb.github.io/VECNIK/examples/index.html#user=pluto&table=mn_mappluto_13v1&columns=numfloors&lat=40.74602&lon=-73.98060&zoom=18&cartocss=%23layer%20%7B%0A%20%20polygon-fill%3A%20rgba(0%2C%200%2C%200%2C%200.0)%3B%0A%20%20%5Bnumfloors%20%3E%2010%5D%20%7B%0Apolygon-pattern-file%3A%20url(http%3A%2F%2Fthumb9.shutterstock.com%2Fdisplay_pic_with_logo%2F953902%2F125126216%2Fstock-vector-paisley-pattern-125126216.jpg)%3B%0A%20%20%7D%0A%7D)