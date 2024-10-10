# Feature space construction
The building similarity index stands for the combined feature space containing all relevant data obtained from the 2DBAG and 3DBAG data sources. Firstly, the two-, and three-dimensional metrics described in Basaraner et al. (2017) are computed directly from the data provided by 2DBAG and 3DBAG. These provide a set of numerical features describing the building geometry, usually in the range $[0, 1]$. These geometric features are combined with the footprint features constructed from the [turning functions](https://github.com/RetrofitEuropeGroup/BuildingSimilarityIndex/wiki/Turning-functions-for-2D-shape-comparison) differences with respect to a set of reference shapes. The precise procedure for constructing these features is outlined [below](#2d-footprint-features). 
In addition to these geometrical features, any other building properties can be added to the feature space. The 3DBAG provides a couple of useful properties, such as construction year, total roof area, or number of rooms. Note that these features are usually not normalized, and can live on completely different scales. To incorporate these features into the same space, many properties are scaled using a standard scaler. This rescales the data such that it forms a normal distribution with mean zero and unit variance.
All geometrical features and additional features are combined into a single feature space. In this step, each individual feature is given a weight $w_{k}$. These weights determine the relative importance of each feature compared to the others.For instance, there are $30$ features combined representing the building footprint using $30$ reference polygons. Then it might be a good idea to rescale these features by a factor of $\frac{1}{\sqrt{30}}$.

The similarity between two buildings is given by the Euclidean distance in this feature space,

$$
d(x_{i}, x_{j}) = \sqrt{\sum_{k \in F} w_{k}^{2}(x_{i}^{(k)} - x_{j}^{(k)})^{2}}
$$

where $i,j$ denote the data instances (samples) in the dataset and $k$ sums over all unique features, so $x_{i}^{k}$ denotes the $k$-th feature of the $i$-th data instance.

## 2D footprint features
The distance metric defined above provides a method for comparing the similarity of two building footprints. However, comparing a large number of buildings (e.g. all buildings in The Netherlands), pairwise is intractable computationally, as this scales quadratically with the dataset size. Rather, the strategy employed here is to find a small number of reference polygons $\mathcal{P}$ with large distinctive power and compute the distance from each building in The Netherlands to this small set of reference polygons. This scales linear with the number of buildings in the dataset.

The procedure for finding an appropriate set of reference polygons is based on principal component analysis (PCA). Initially, a random set of polygons is chosen by choosing a small random sample of building footprints and combining them with a small set of randomly generated parameterized polygons. 1000 complexes were combined into an initial dataset. Using PCA, the reference polygons were selected that , i.e. with the largest weight in the first principle components. All other polygons were replaced by a new random set of generated polygons and building footprints. This procedure was repeated until a set of $30$ reference polygons with substantial distinctive power was chosen.

![fs_geo](https://github.com/user-attachments/assets/b206e0a4-eff3-4b89-bb8d-1382450a9464)

The Figure above shows a feature space with four reference polygons and building footprints. 
