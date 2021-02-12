This plugin has MapCurve, Squential, Nearest Neighbour, and Wilkersat method concepts. MapCurve method is used for similarity calculation. The other method is used for searching the matching between two features in layer. User can determine the threshold of similarity to make sure the map is similar with his/her assumption.


## Mapcurves (Hargrove et al. 2006)


MapCurve is a algorithm for checking similarity between two maps. MapCurve algorithm is developed by Hargrove et al. (2006). Mapcurves can calculate the similarity proportion. Mapcurve can be applied in vector based maps.

<div align="center">
<img src="https://latex.codecogs.com/svg.latex?GOF_{Mapcurves}=\sum{\frac{C}{C+A}\times\frac{C}{C+B}}"/>
<img src="uploads/79e0483a7fa9a4ce311b13898bb876fa/image.png" />
</div>

## Squential

Squential Method will checking the features in layer within each bounding box (bb) features.

<div align="center">
<img src="uploads/f9e09081a97f5ea91bea66e8fb0c3272/image.png">
</div>

## Nearest Neighbor

Nearest Neighbour Method will checking the features in layer within determined box. Box will constructed in a radius. Radius is determined by user.

<div align="center">
<img src="uploads/d6d582d10f4e7c4832191dd9cd4eaccb/image.png">
</div>

The geometry feature will translated to the center of neighbor before calculating the similarity score.


## Wilkerstat

Wilkerstat Method depends on database system in BPS. The method is matching the primary keys. The keys are PROVNO, KABKOTNO, KECNO, DESANO. (see https://sig.bps.go.id/)
