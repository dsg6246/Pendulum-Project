## Development Entry 3
Date: 11/12/26 Topic: Simple Visualization of a triple Pendulum
1. What I Completed
    * I wrote a NumPy and MatPlotLib code that calculated where each point of the pendulum would be at a given point in time given the angle and lengths of the pendulums. 
2. Problem, challenge, or design decision
    * Since I was only practicing drawing the pendulum and figuring out nuances, there wasn't many challenges. However, I kept editing the code to try different ways of figuring out the points and drawing the lines in differnt ways to make them stand out.
3. What I tried and what happened
    * I tried using adding each theta seperatley but discovered that I could use np.cumsum to make a prefix sum to make the process easier.  
4. What I learned
    * I learned how to use the patches extension from matplotlib to draw arcs on my grid. I used them to draw the angles on the diagrams and make them more neat. I also learned about annotations and math fString formatting to write equations on my graph. 

## Development Entry 2
Date: 10/4-11/11 Topic: ODE State-Space Conversion and Numerical Solvers
1. What I Completed
    * I learned how to convert a second order ODE into a coupled first-order system so that numerical systems can process it. I learned both Euler's method and a fourth-order Runge-Kutta from scratch in Numpy. I also generated a log-log convergance plot comparing error vs step sizes.   
2. Problem, challenge, or design decision
    * Since I hadn't learned differential equation solvers, I taught myself how to translate higher-order derivatives into state vectors. Calculating the RK4 steps by hand and keeping track of k-values was difficult at first so it needed practice.
3. What I tried and what happened
    *  I practiced drills on converting second order ODEs into first order systems. I also wrote out RK4 steps by hand and checked k values with my NumPy implementation. When plotting the trajectories against SciPy's solve_ivp, my RK4 matched almost exactly, while forward Euler slowly drifted away from the true solution and backward Euler damped out too fast. On the Lorenz system, my RK4 stayed on top of the SciPy solution for the whole run. 
4. What I Learned
    * I learned that the order of a method decides how fast its error shrinks, which I could see in the slopes of the log-log plot (about 1 for Euler and 4 for RK4).



## Development Entry 1
Date: 9/1/26-10/4/26 Topic: Math and Mechanical Foundations for systems
1. What I Completed
    * I covered the mathematical and mechanical foundations for multilink systems. I covered equations such as dot products, trigonometry, more matrix operations, and linear algebra (eigenvalues/eigenvectors, diagonalization, span, basis, independence, and state-space representation).
2. Problem, challenge, or design decision
    * The math required for the project used math I hadn't yet learned, requiring me to make my own connections between calculus and linear algebra to physical mechanics. This allowed me to properly model systems and prepare for futures bugs. 
3. What I tried and what happened
    * I manually worked through linear systems and verified them with np.linalg.solve. I also reviewed different trigonometry properties and applied calculus to multi-variable vectors. I also explored how symmetry, determanints, and invertability relate to systems. 
4. What I Learned
    * I learned how to connect linear algebra to systems in an intuitive way.  


## Development Entry 0
Dates: 8/20/26-8/30-26 Topic: Learning foundations
1. What I Completed
    * I setup my workflow for the project and startet learning the fundamentals of NumPy and MatPlotLib. I practiced array creation, indexing, broadcasting, reductions, matrix multiplication, and solving linear systems.  
2. Problem, challenge, or design decision
    * I realized that traditional Python For Loops that I have used for competitive programming are too slow for heavier matrix math and kinematics. I switched to using vecotrized equations and practiced graphing so that future projects would be faster and easier to visualize.
3. What I tried and what happened
    * I tested np.linalg.solve on linear systems to prepare for dynamics equations in the future. I also practiced plotting different equations so I could learn how to not distort different spatial features. 
4. What I Learned
    * I learned how to think in terms of arrays and how to use faster techniques to improve runtime. Using code such as "fig,ax = plt.subplots()" gives the user more control over their graphs and should be used to improve visuals.
