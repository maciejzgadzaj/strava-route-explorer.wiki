All available routes can be filtered using several available search fields.


## Type

Filters routes by their type.

For example:
- find all [cycling routes](https://routes.pariscyclinggroup.com/routes?filter%5Btype%5D=1)
- find all [trail running routes](https://routes.pariscyclinggroup.com/routes?filter%5Btype%5D=8)

Note that Strava is not very good at classifying routes to correct sub-types, so in most cases it is better to select top level type only (so either _bike_ or _run_). 
 

## Route

Filters routes by name, ID or description.

It supports _implied boolean logic_ with keyword searching and its [logical operators](#logical-operators).

For example:

- [`Seine Marne`](https://routes.pariscyclinggroup.com/routes?filter%5Bname%5D=Seine+Marne)

  Find routes which name or description contain at least one of these two words.

- [`+Seine +Marne`](https://routes.pariscyclinggroup.com/routes?filter%5Bname%5D=%2BSeine+%2BMarne)

  Find routes which name or description contains both words.

- [`+Seine Marne`](https://routes.pariscyclinggroup.com/routes?filter%5Bname%5D=%2BSeine+Marne)

  Find routes which name or description contains “Seine”, but rank them higher if their name also contains “Marne”.

- [`+Seine -Marne`](https://routes.pariscyclinggroup.com/routes?filter%5Bname%5D=%2BSeine+-Marne)

  Find routes which name or description contains “Seine” but not “Marne”.
  
- [`CC*`](https://routes.pariscyclinggroup.com/routes?filter%5Bname%5D=CC*)

  Find routes with names or descriptions such as “CC*Paris-Evreux 2017” or “CC05 Paris Amiens”.

- [`"15 bosses"`](https://routes.pariscyclinggroup.com/routes?filter%5Bname%5D=%2215+bosses%22)

  Find routes which name or description contains literal string “15 bosses”.


## Distance

Filters routes by minimum and maximum distance (in kilometres).

For example:
- find routes [at least 50 km and at most 100 km long](https://routes.pariscyclinggroup.com/routes?filter%5Bdistance_min%5D=50&filter%5Bdistance_max%5D=100&filter%5Bstart%5D=Porte+de+Ch%C3%A2tillon%2C+14e%2C+Paris%2C+%C3%8Ele-de-France%2C+France+m%C3%A9tropolitaine%2C+75014%2C+France&filter%5Bstart_dist%5D=&filter%5Bstart_latlon%5D=48.8245345%2C2.319247) (which also start at Porte de Châtillon, Paris)


## Ascent

Filters routes by minimum and maximum ascent (elevation gain) (in metres).

For example:
- find routes with [at least 500 m and at most 1000 m of climbing](https://routes.pariscyclinggroup.com/routes?filter%5Bascent_min%5D=500&filter%5Bascent_max%5D=1000&filter%5Bend%5D=Caf%C3%A9+Seguin%2C+Cours+de+l%27%C3%8Ele+Seguin%2C+Boulogne-Billancourt%2C+Hauts-de-Seine%2C+%C3%8Ele-de-France%2C+France+m%C3%A9tropolitaine%2C+92100%2C+France&filter%5Bend_dist%5D=1&filter%5Bend_latlon%5D=48.8274648%2C2.2348084) (which also end within 1 km from our usual end-of-ride beers spot Café Seguin in Boulogne-Billancourt) 


## Athlete

Filters routes by author name or their ID.

For example:
- find routes [by Jeff Balinger](https://routes.pariscyclinggroup.com/routes?filter%5Bathlete%5D=Jeff%20Ballinger&filter%5Bstarred%5D=1) (including his starred routes)
- find routes [by athlete ID 8367659](https://routes.pariscyclinggroup.com/routes?filter%5Bathlete%5D=8367659) (excluding his starred routes)


## Advanced filters

### Start

Filters routes by their start location (or proximity thereof).

For example:
- find routes starting within 100 m from [La Grande Cascade parking lot in Bois de Boulogne](https://routes.pariscyclinggroup.com/routes?filter%5Bstart%5D=La+Grande+Cascade%2C+Paris%2C+%C3%8Ele-de-France%2C+France+m%C3%A9tropolitaine%2C+92150%2C+France&filter%5Bstart_dist%5D=0.1&filter%5Bstart_latlon%5D=48.8634236%2C2.2410624)


### End

Filters routes by their end location (or proximity thereof).

For example:
- find routes which [end within 500 m from Café Seguin in Boulogne-Billancourt](https://routes.pariscyclinggroup.com/routes?filter%5Bstart%5D=Place+de+la+Porte+de+Ch%C3%A2tillon%2C+Petit-Montrouge%2C+14e%2C+Paris%2C+%C3%8Ele-de-France%2C+France+m%C3%A9tropolitaine%2C+75014%2C+France&filter%5Bstart_dist%5D=0.1&filter%5Bstart_latlon%5D=48.8242199%2C2.3192059&filter%5Bend%5D=Caf%C3%A9+Seguin%2C+Cours+de+l%27%C3%8Ele+Seguin%2C+Boulogne-Billancourt%2C+Hauts-de-Seine%2C+%C3%8Ele-de-France%2C+France+m%C3%A9tropolitaine%2C+92100%2C+France&filter%5Bend_dist%5D=0.5&filter%5Bend_latlon%5D=48.8274648%2C2.2348084) (which also start at Place de la Porte de Châtillon, Paris) 


### Tags

> This has been temporarily disabled, pending finding either a resourceful enough hosting (or a sponsor), or enough time to optimize the way the routes are being tagged.

Filters routes by tags. (Currently supports only towns the route is passing through.)

Supports _implied boolean logic_ with keyword searching and its [logical operators](#logical-operators).

For example:

- [`Dampierre Molières`](https://routes.pariscyclinggroup.com/routes?filter%5Btags%5D=Dampierre+Moli%C3%A8res)

  Find routes which pass through at least one of the two towns.

- [`+Dampierre +Molières`](https://routes.pariscyclinggroup.com/routes?filter%5Btags%5D=%2BDampierre+%2BMoli%C3%A8res)

  Find routes passing through both towns.

- [`+Dampierre Molières`](https://routes.pariscyclinggroup.com/routes?filter%5Btags%5D=%2BDampierre+Moli%C3%A8res)

  Find routes that pass through “Dampierre”, but rank them higher if they also pass through “Molières”.

- [`+Dampierre -Molières`](https://routes.pariscyclinggroup.com/routes?filter%5Btags%5D=%2BDampierre+-Moli%C3%A8res)

  Find routes that pass through “Dampierre” but not through “Molières”.
  
- [`Saint*`](https://routes.pariscyclinggroup.com/routes?filter%5Btags%5D=Saint*)

  Find routes that pass through towns such as “Saint-Ouen”, “Saint-Prix”, “Saint-Leu-la-Forêt” etc.

- [`"Les Petits Coins"`](https://routes.pariscyclinggroup.com/routes?filter%5Btags%5D=%22Les+Petits+Coins%22)

  Find routes that pass through town “Les Petits Coins”.


### Segments

> This has been temporarily disabled as Strava does not seem to return segments when fetching all athlete's routes, only when fetching a single route, which is a bummer.

Filters routes by segments the route is passing through.

Supports _implied boolean logic_ with keyword searching and its [logical operators](#logical-operators).

For example:

- [`Muerte Albian`](https://routes.pariscyclinggroup.com/routes?filter%5Bsegments%5D=Muerte+Albian)

  Find routes which pass through at least one of the two segments.

- [`+Muerte +Albian`](https://routes.pariscyclinggroup.com/routes?filter%5Bsegments%5D=%2BMuerte+%2BAlbian)

  Find routes passing through both segments.

- [`+Muerte Albian`](https://routes.pariscyclinggroup.com/routes?filter%5Bsegments%5D=%2BMuerte+Albian)

  Find routes that pass through “Muerte”, but rank them higher if they also pass through “Albian”.

- [`+Muerte -Albian`](https://routes.pariscyclinggroup.com/routes?filter%5Bsegments%5D=%2BMuerte+-Albian)

  Find routes that pass through “Muerte” but not through “Albian”.
  
- [`Côte*`](https://routes.pariscyclinggroup.com/routes?filter%5Bsegments%5D=Côte*)

  Find routes that pass through segments such as “Cote Royale de Meudon”, “Côte de Bièvres”, “Côte de Choisel” etc.

- [`"Butte des Vignes, Chateau de la Madeleine"`](https://routes.pariscyclinggroup.com/routes?filter%5Bsegments%5D=%22Butte+des+Vignes%2C+Chateau+de+la+Madeleine%22)

  Find routes that pass through segment “Butte des Vignes, Chateau de la Madeleine”.



## Logical operators

Fields supporting _implied boolean logic_ can be used with the following logical operators:

- `+`
  
  A leading plus sign indicates that this word _must_ be present in each row that is returned.

- `-`
  
  A leading minus sign indicates that this word _must not_ be present in any of the rows that are returned.

- [no operator]
  
  By default (when neither `+` nor `-` is specified) the word is optional, but the rows that contain it are rated higher.
  
- `*`

  The asterisk serves as the truncation (or wildcard) operator. Unlike the other operators, it should be _appended_ to the word to be affected. Words match if they begin with the word preceding the `*` operator.
  
- `"`

  A phrase that is enclosed within double quote (`"`) characters matches only rows that contain the phrase _literally, as it was typed_. 
