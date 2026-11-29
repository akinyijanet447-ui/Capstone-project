# Capstone-project
Question 2: A project on optimizing delivery routes for a Food Delivery Service
(Optimization and Data Analysis)

Group members: 
1. JANET JUMA - 676094
2. MILAN NJAGE - 676432
3. JOY MWANIKI - 676180
4. ISAAC MWANGI - 676296

WHAT THIS SCRIPT DOES
   1. Acquires delivery data (synthetic, Nairobi area) and cleans it.
   2. Builds a distance matrix from coordinates (Haver sine formula).
   3. Adds a time-dependent traffic model (rush-hour congestion near the CBD).
   4. Builds a cost matrix (time cost + distance cost).
   5. Finds a route with Nearest Neighbor, then improves it with simulated annealing (2-opt reversal and swap moves).
  6. Visualizes the route and compares it with baselines.

 The core reusable function is optimizeRoute(C, cfg) near the bottom:
  1. input : cost matrix C (depot = row/col 1)
  2. output: optimized route as a vector of indices, starting and ending at 1.

/MATLAB Drive/matlabFolder/CapstoneGroup1.m
