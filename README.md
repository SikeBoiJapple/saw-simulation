# Self-Avoiding Walk Simulation

This project studies **self-avoiding walks (SAWs)** on a 2D lattice, a classic problem in statistical mechanics and combinatorics.  
The goal is to estimate the number of possible walks of length *n* and the connective constant μ, which describes the growth rate of SAWs.

Several simulation methods are implemented and compared:
- **Monte Carlo sampling** — baseline random sampling approach  
- **Importance sampling** — biasing step choices to reduce variance  
- **Pivot algorithm** — applying random pivots to generate new valid walks efficiently  
- **Dimerization** — combining shorter walks into longer ones  

The accompanying report summarizes the theory behind these methods, evaluates their accuracy and convergence, and compares computational trade-offs.  
Results show that advanced methods like pivoting and dimerization provide more efficient exploration of SAWs while producing estimates of μ close to known theoretical values.
