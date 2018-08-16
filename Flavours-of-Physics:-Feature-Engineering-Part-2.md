After having some great success with my own feature engineering models in improving my ROC score, I decided to borrow some engineered features used by one of the top submission scores. This kaggler had a background in particle physics and was able to recreate a number of kinematic features such as Energies of the initial particle and the Energies of their decay products, momenta (both transverse and longitudinal etc.). I will walk through a small derivation of this process. 

we are given the total momenta and the transverse momenta of each of the decay products (p0,1,2_p & p0,1,2_pt).

The momenta in the z-direction can be calculated using: p_z = Sqrt( p_total * p_total - p_t * p_t)
Using the above formula I calculated each of the particles momentum in the z-directions.

Then we can sum up these to find the total momentum in the z-direction of the decay products = total z-momentum of the mother particle due to conservation of energy. Additionally because we already were given the transverse momentum of the tau particle we can find the total momentum of the tau particle by using: p = Sqrt( pt * pt + pz * pz )

Next if we have the total momentum all we need is velocity to find the estimated mass through p = mv. We are given the features FlightDistance (distance from Tau to the primary vertex) and LifeTime. It follows v = FlightDistance/LifeTime, and thus we can get an estimate of the mass. 

However there is a seperate way to also calculate the mass that involves find the energies of each of the decay products. 

To find the energy of each of the decay products, first let us recognize that (from relativity) Energy^2 =  (pc) ^2 + (mass * c^2 )^2

Thus we can calculate each of the energies of the decay products using the reconstructed total momentum of each decay product as found above as well as taking the mass of the muon to be 105.658 MeV/c^2. Thus once we have the energies of each of the decay products we can simply sum them up to find energy of the mother particle (because energy is a conserved quantity).

Then once we have the energy of the initial particle we can estimate it's mass by simply rearranging to get mass = Sqrt (E^2 - p^2). This way we have two calculated Masses of these particles. However, as will be discussed later if we simply add these masses as features to train on we will be crushed on the mass agreement test. Thus, one unique way of avoiding it was discovered by Alexander Gramolin which was to instead use the difference between these two calculated masses as a feature instead of either of the masses themselves. 

Now, once I had calculated all these features that one of the top submissions used I attempted to put them into my single XGBoost model and see how well my classifier worked. However, when I submitted the predictions I earned a crazy high Cramer-von Mises test score of 0.22 (far higher than the allowed threshold of 0.02). Thus I needed to make some changes if I wanted the model to work. 