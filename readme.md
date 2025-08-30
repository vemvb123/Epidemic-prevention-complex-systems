# About project
This project is about developing a realistic model of the spread of the COVID-19 virus.
The model's parameters will be based on real data, and some other parameters can be specified. The
best strategy for preventing the spread of COVID-19 will be determined based on the parameters.
Complex Systems is a model that is made up of components. Through the component interactions,
emergent behaviour arises in the system. The component interaction might neither be completely
regular nor completely random

In this project, the following is done:

- Developing a simulation model for COVID-19.
- Analysing different disease prevention strategies, how the parameter affects the components
and the system as a whole.
- Finding an optimal strategy for disease prevention, through a genetic algorithm

The parameters are optimized through a genetic algorithm

<img width="534" height="175" alt="bilde" src="https://github.com/user-attachments/assets/3215b6d8-4bde-4ce8-94e3-80b94683b036" />


Example of a run

<img width="597" height="307" alt="bilde" src="https://github.com/user-attachments/assets/d05ceae8-f076-46bf-8bbd-369ae24a432d" />

Example of a optimized parameter (amount of agent movment)

<img width="651" height="318" alt="bilde" src="https://github.com/user-attachments/assets/bf93b0ed-5885-4cf5-b54a-15e8587f7228" />



<img width="468" height="452" alt="bilde" src="https://github.com/user-attachments/assets/a2d33d2d-d239-4ffe-9fda-6b9e8e78821a" />

This is an example of a step in a simulation.
Red points are infected agents.
Light-blue points are healthy agents.
Dark-blue points are healthy agents that are especially
vulnerable.
Black points are dead agents.


# About code
The bulk of the code is located in PyCx/project

The results are in a result.json file.


The code in the pycxsimulator is gotten from:

https://github.com/hsayama/PyCX






# How to run code
Install all dependencies in the requirments file:

pip install -r requirements.txt

Run the jupyter notebook:

Go to the PyCx folder, the same folder the jupyter notebook is in.

Run:

jupyter-notebook



In the jupyter browser, open the notebook file.

Run the main.py cell.

If that dosen't work, then run the cells for various dependencies first, then run the main.py cell.




