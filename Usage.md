* [Home](Home)
* [Examples and Resources](Examples-and-Resources)
* [Installation](Installation)
* **Usage** (this page)

curvature.py works with Open Street Map (OSM) XML data files. While you can export these from a
small area directly from [openstreetmap.org](http://www.openstreetmap.org/) , you are limited to a
small area with a limited number of points so that you don't overwhelm the OSM system. A better
alternative is to download daily exports of OSM data for your region from
[Planet.osm](https://wiki.openstreetmap.org/wiki/Planet.osm).

This script was developed using downloads of the US state OSM data provided at:
[download.geofabrik.de/openstreetmap](http://download.geofabrik.de/openstreetmap/north-america/us/)

Once you have downloaded a .osm file that you wish to work with, you can run curvature.py with its
default options:

<code>./curvature.py -v vermont.osm</code>

This will generate a vermont.osm.kml file that includes lines for all of the matched segments.

Use

<code>./curvature.py -h</code>

for more options.

    $ ./curvature.py -h
    usage: curvature.py [-h] [-v] [-t] [--no_kml] [--output_path OUTPUT_PATH]
                        [--output_basename OUTPUT_BASENAME] [--colorize]
                        [--min_length MIN_LENGTH] [--max_length MAX_LENGTH]
                        [--min_curvature MIN_CURVATURE]
                        [--max_curvature MAX_CURVATURE] [--add_kml PARAMETERS]
                        [--level_1_max_radius LEVEL_1_MAX_RADIUS]
                        [--level_1_weight LEVEL_1_WEIGHT]
                        [--level_2_max_radius LEVEL_2_MAX_RADIUS]
                        [--level_2_weight LEVEL_2_WEIGHT]
                        [--level_3_max_radius LEVEL_3_MAX_RADIUS]
                        [--level_3_weight LEVEL_3_WEIGHT]
                        [--level_4_max_radius LEVEL_4_MAX_RADIUS]
                        [--level_4_weight LEVEL_4_WEIGHT]
                        [--ignored_surfaces IGNORED_SURFACES]
                        [--highway_types HIGHWAY_TYPES]
                        [--min_lat_bound MIN_LAT_BOUND]
                        [--max_lat_bound MAX_LAT_BOUND]
                        [--min_lon_bound MIN_LON_BOUND]
                        [--max_lon_bound MAX_LON_BOUND]
                        file [file ...]
    
    Find the roads that are most twisty in an Open Street Map (OSM) XML file.
    
    positional arguments:
      file                  the input file. Should be an OSM XML file.
    
    optional arguments:
      -h, --help            show this help message and exit
      -v                    Verbose mode, showing status output
      -t                    Display tabular output
      --no_kml              Do not generate a KML file. By default a KML file is
                            generated with the name of the input file followed by
                            .kml
      --output_path OUTPUT_PATH
                            The path under which output files should be written
      --output_basename OUTPUT_BASENAME
                            The base of the name for output files. This will be
                            appended with a suffix and extension
      --colorize            Colorize KML lines based on the curvature of the road
                            at each segment. Without this option roads will be
                            lines of a single color. For large regions this may
                            make Google Earth run slowly.
      --min_length MIN_LENGTH
                            the minimum length of a way that should be included,
                            in miles, 0 for no minimum. The default is 2.0
      --max_length MAX_LENGTH
                            the maximum length of a way that should be included,
                            in miles, 0 for no maximum. The default is 0
      --min_curvature MIN_CURVATURE
                            the minimum curvature of a way that should be
                            included, 0 for no minimum. The default is 300 which
                            catches most twisty roads.
      --max_curvature MAX_CURVATURE
                            the maximum curvature of a way that should be
                            included, 0 for no maximum. The default is 0
      --add_kml PARAMETERS  Output an additional KML file with alternate output
                            parameters. PARAMETERS should be a comma-separated
                            list of option=value that may include any of the
                            following options: colorize, min_curvature,
                            max_curvature, min_length, and max_length. 
                            Example: --add_kml colorize=1,min_curvature=1000
      --level_1_max_radius LEVEL_1_MAX_RADIUS
                            the maximum radius of a curve (in meters) that will be
                            considered part of level 1. Curves with radii larger
                            than this will be considered straight. The default is
                            175
      --level_1_weight LEVEL_1_WEIGHT
                            the weight to give segments that are classified as
                            level 1. Default 1
      --level_2_max_radius LEVEL_2_MAX_RADIUS
                            the maximum radius of a curve (in meters) that will be
                            considered part of level 2. The default is 100
      --level_2_weight LEVEL_2_WEIGHT
                            the weight to give segments that are classified as
                            level 2. Default 1.3
      --level_3_max_radius LEVEL_3_MAX_RADIUS
                            the maximum radius of a curve (in meters) that will be
                            considered part of level 3. The default is 60
      --level_3_weight LEVEL_3_WEIGHT
                            the weight to give segments that are classified as
                            level 3. Default 1.6
      --level_4_max_radius LEVEL_4_MAX_RADIUS
                            the maximum radius of a curve (in meters) that will be
                            considered part of level 4. The default is 30
      --level_4_weight LEVEL_4_WEIGHT
                            the weight to give segments that are classified as
                            level 4. Default 2
      --ignored_surfaces IGNORED_SURFACES
                            a list of the surfaces that should be ignored. The
                            default is dirt,unpaved,gravel,sand,grass,ground
      --highway_types HIGHWAY_TYPES
                            a list of the highway types that should be included.
                            The default is secondary,residential,tertiary,primary,
                            primary_link,motorway,motorway_link,road,trunk,trunk_link,
                            unclassified
      --min_lat_bound MIN_LAT_BOUND
                            The minimum latitude to include.
      --max_lat_bound MAX_LAT_BOUND
                            The maximum latitude to include.
      --min_lon_bound MIN_LON_BOUND
                            The minimum longitude to include.
      --max_lon_bound MAX_LON_BOUND
                            The maximum longitude to include.
