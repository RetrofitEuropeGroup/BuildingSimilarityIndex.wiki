Footprints are collected from the BAG registration. Each footprint is collected as a two-dimensional polygon. The polygons are rescaled such that the perimiter is of unit length. Then, a turning function is constructed for each polygon by 'walking along' the edges of the polygon and keeping track of the angle between the current and the initial direction. Thus, at any point $s$, the value of the turning function is the turning function $\phi(s)$ is given by the angle that we are traveling at when walking along the edge of the polygon at that point.

This is easier to see in an example. In the Figure below, we start by choosing any corner of the red square as an initial point and define one of the two edges as our initial direction. For instance, we start at te bottom left corner and travel in the right direction. This will be our reference direction for constructing $\phi(s)$. We walk along the edge until we encounter the bottom right corner. We have now traveled $\frac{1}{4}$ of the total perimeter of the square in the initial direction. Thus, $\phi(s)$ is 0 for $s$ in between $0$ and $\frac{1}{4}$. We make a $90^{\deg}$ or $\frac{\pi}{2}$ turn at the bottom right corner and again travel \frac{1}{4} of the length of the total perimeter in that direction, so $\phi(s)$ is $\frac{\pi}{2}$ for $s$ in between $\frac{1}{4}$ and $\frac{1}{2}$. We continue like this until we arrive back at the corner we started. 

![TF_figure](https://github.com/user-attachments/assets/07ee0fd3-5b2b-41ca-ae50-69ade329ea00)

For the red square, we end up with the following turning function:
$$
\phi_{2}(s) = \begin{cases}
                  0 & 0 < s \leq \frac{1}{4} \\
                  \frac{\pi}{2} & \frac{1}{4} < s \leq \frac{1}{2} \\
                  \pi & \frac{1}{2} < s \leq \frac{3}{4} \\
                  \frac{3\pi}{2} & \frac{3}{4} < s \leq 1. 
\end{cases}
$$

$$ 
\phi_{2}(s) =
\begin{array}{ll}
0 & \text{for } 0 < s \leq \frac{1}{4} \\
\frac{\pi}{2} & \text{for } \frac{1}{4} < s \leq \frac{1}{2} \\
\pi & \text{for } \frac{1}{2} < s \leq \frac{3}{4} \\
\frac{3\pi}{2} & \text{for } \frac{3}{4} < s \leq 1.
\end{array}
$$

The domain of the turning function is extended outside of $s \in [0, 1]$ by making it periodic,
$$\phi(s+1) = \phi(s).$$
Similarly, angles are always computed modulo $2 \pi$, so any larger angles are mapped back to the domain $[0, 2\pi)$. 

The dissimilarity, or $l$-distance, between two turning functions, is then given by:

$$\delta_{l}(\phi_1, \phi_2) = \min_{c \in [0, 1]} \frac{1}{2\pi}\left(\int_{0}^{1} | \phi_1(s) - \phi_2(s+c)|^l ds\right)^{1/l}$$

where the factor $\frac{1}{2\pi}$ is added for normalization. Since $\phi(s)$ is a piecewise constant function, the integral reduces to a weighted sum of differences to some power $l$.

The precise shape of the turning function depends on the starting point along the edge. Thus, it is necessary to find the optimal starting point $c$ along the edges of the polygon for one of the two polygons such that the distance between them is minimized. This procedure ensures that the distance metric is rotationally invariant. We approximate this procedure by minimizing the distance starting at all vertices of the polygon. Note that this is an approximation: there might be a starting point somewhere along an edge that minimizes the distance. For the purpose of comparing building footprints, this approximation generally works well: Most corners are sharp and usually close to $\frac{\pi}{2}$, thus the orientation minimizing the distance usually results in a configuration where two right angles coincide somewhere along the polygon.
The distance metric in Equation is a proper normalized distance metric.

The distance metric defined above provides a method for comparing the similarity of two building footprints. However, comparing a large number of buildings (e.g. all buildings in The Netherlands), pairwise is intractable computationally, as this scales quadratically with the dataset size. Rather, the strategy employed here is to find a small number of reference polygons $\mathcal{P}$ with large distinctive power and compute the distance from each building in The Netherlands to this small set of reference polygons. This scales linear with the number of buildings in the dataset.