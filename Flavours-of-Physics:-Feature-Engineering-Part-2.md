After having some great success with my own feature engineering models in improving my ROC score, I decided to borrow some engineered features used by one of the top submission scores. This kaggler had a background in particle physics and was able to recreate a number of kinematic features such as Energies of the initial particle and the Energies of their decay products, momenta (both transverse and longitudinal etc.). I will walk through a small derivation of this process. 

we are given the total momenta and the transverse momenta of each of the decay products (p0,1,2_p & p0,1,2_pt).

The momenta in the z-direction can be calculated using: p_z = Sqrt( p_total * p_total - p_t * p_t)
Using the above formula I calculated each of the particles momentum in the z-directions.

Then we can sum up these to find the total momentum in the z-direction of the decay products = total z-momentum of the mother particle due to conservation of energy. Additionally because we already were given the transverse momentum of the tau particle we can find the total momentum of the tau particle by using: p = Sqrt( pt * pt + pz * pz )