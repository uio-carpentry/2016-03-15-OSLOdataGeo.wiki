## Spatio-temporal Data Carpentry workshop
### University of Oslo, Norway
**March 15-16, 2016**
<br>**Location:** Kristine Bonnevies Hus, room 2621, Blindernveien 31, 0851 Oslo, Norway
<br>**Time:** 9:00am - 17:00pm

Etherpad: http://pad.software-carpentry.org/2016-03-15-OSLOdataGeo

1. [General Information](#general) <br>
   1.1 [Storyline](#storyline) <br>
   1.2 [Curriculum](#curriculum) <br>
   1.3 [Logistics](#logistics) <br>
2. [Before the workshop](#before) <br>
    2.1 [Setup Instructions](#setup) <br>
    2.2 [Workshop Survey](#surveys) <br>
3. [Workshop materials](#materials)

## <a name="general"></a>General Information 
[Data Carpentry](http://http://www.datacarpentry.org/ "Data Carpentry")'s aim is to teach researchers basic concepts, skills, and tools for working with data so that they can get more done in less time, and with less pain. 
With the emergence of new technologies generating large datasets in	all	domains of research, data analysis is no longer	the	domain of specialists and is instead widely done	by all researchers.	The	goal of Data Carpentry is to provide researchers	training on	the	fundamentals and	best	practices	in	data	analysis	and	management.

The concepts, skills, and tools we teach are domain-independent, but example problem cases and datasets will be taken from Geoscience research and related to spatio-temporal data analysis.

<b>Data Carpentry's teaching is hands-on, so participants are required to bring their own laptops. </b>

We will provide instructions on setting up the required software several days in advance. 


### <a name="storyline"></a>Storyline

Jessica is putting together her dissertation proposal as a part of her PHD program in ecology at University of Boulder, CO. She is interested in exploring some of her field sites to understand how phenology of vegetation (greening in the spring summer and senescence in the winter, varies across multiple sites and through time. Her PhD advisor has given her some data for a few sites which have very different vegetation communities including Harvard Forest (Massachusetts) and San Joachin Experimental Range (California). The data include:


1. Vegetation greenness (NDVI) derived from the Landsat Satellite (30 meter resolution) for both sites for 2 years derived from the landsat sensor in a raster format. 
2. Some high resolution images of the sites. 
3. A canopy height model showing tree height 
4. A DEM (digital elevation model) showing topography. 
5. Site temperature, PAR (Photosynthetic active radiation), Soil temperature, Precipitation and daylength for each day over those two years

Jessica has done some of the things above using her favorite open source GIS tool - QGIS. However that workflow makes it difficult to process and look at multiple years worth of data. She wants to create an efficient reproducible workflow that she can use as she collects data for more sites and years over time to support her dissertation work. She has never opened shapefiles and rasters in a non-gui environment. She also understands what a raster is but doesn’t know where the ndvi data come from.

Jessica would like to create the following outputs to better understand her project:

- Plots of temperature, precipitation, PAR and daylength over the 2 year time period (metrics which related to the greening and browning of plants) compared to NDVI (greenness).
- Basemaps of her site showing
	- The location of the tower that measured the above variables and imagery showing what the site look like. 
	- Tree height
	- Topography
- A time series animation of NDVI for both sites that she can post on her blog.

### <a name="curriculum"></a>Curriculum

Our curriculum includes:

- Day 1 morning: [The shell: command line for data exploration](http://arnsteio.github.io/short-shell-novice/) and [Spatial Data Formats](http://neon-workwithdata.github.io/NEON-R-Spatio-Temporal-Data-and-Management-Intro/R/spatial-data-formats)  and [Coordinate reference systems](http://neon-workwithdata.github.io/NEON-R-Spatio-Temporal-Data-and-Management-Intro/R/intro-to-coordinate-reference-systems)
- Day 1 afternoon: [Vector Data in R](http://neondataskills.org/tutorial-series/vector-data-series/) 
- Day 2 morning: [Raster Data](http://neondataskills.org/tutorial-series/raster-data-series/) and Metadata / Data Management
- Day 2 afternoon: [Raster Time Series Data in R](http://neondataskills.org/tutorial-series/raster-time-series/)

## <a name="logistics"></a>Logistics

Any logistics information - lunch, internet, etc will be included here. 

### <a name="before">Before the Workshop

### <a name="setup"></a>Setup and Software Installation

To participate in this Data Carpentry workshop, you will need working copies of the software described at the setup page. Please make sure to install everything before the start of your workshop. 

Instructors and helpers will be available starting at **8:30am** on the first day to help with any installation issues. Please bring your own laptop and power cord, and plan to come early if you do not have all the required software installed. 

[Setup Instructions](http://neondataskills.org/workshop-event/NEON-Data-Carpentry-Spatio-Temporal-Oslo-03-15)

### <a name="surveys"></a>Workshop surveys

It's important for the instructors to know who the audience is for each workshop. To give us information about 
the participants for the workshop, please fill out a brief pre-workshop survey before the workshop.

TO BE UPDATED i.e. a link to the pre-workshop survey should be given. 

You will also receive a post-workshop survey after the workshop so you can provide feedback and help us gauge the effectiveness of the materials. 

TO BE UPDATED i.e. add a link to the post-workshop survey. 



## <a name="materials"></a>Workshop Materials 

Workshop materials will continue to be updated, and lessons used in the class will be available here.

TO be UPDATED. Give the list of materials and web links.