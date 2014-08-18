# vecnik use cases

these are a few use cases created from cartodb, we should support them. For the momento there is not one with labels. In some of them there is some small pieces of code to explain what the user should be able to do

### points
http://cartodb.github.io/VECNIK/examples/points.html

### lines
https://viz2.cartodb.com/viz/78c9ecce-ed61-11e3-b81e-0e73339ffa50/map

### lines with complex style
http://cartodb.github.io/VECNIK/examples/network.html

- tasks:

```
  layer.filter({ cartodb_id: 80714 }).style('line-width': 10);
  layer.filter({ highway: 'motorway' }).fadeOut();
```

### bubble map
http://cartodb.github.io/VECNIK/examples/bubble.html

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
http://cartodb.github.io/VECNIK/examples/polygons.html

### huge polygons choropleth

https://viz2.cartodb.com/viz/3fb1361a-ed5f-11e3-abe6-0e230854a1cb/map
http://cartodb.github.io/VECNIK/examples/choropleth.html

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

https://viz2.cartodb.com/viz/6a6e5e7e-23be-11e4-af57-0edbca4b5057/map