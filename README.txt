Lab 5: Graph Analysis and Recommender Systems

Requirements:
- Python 3 with Pandas, Matplotlib, NetworkX, SciPy
- Jupyter Notebook, JupyterLab, VS Code, or another .ipynb-compatible environment

Tested with Python 3.12.16, NetworkX 3.7, Pandas 3.1.0, Matplotlib 3.11.2, SciPy 1.18.1 (Miniforge environment).
If a library is missing, run in the same kernel: pip install networkx scipy

Files:
- Lab5.ipynb
- README.txt
- data/movie_ID_name.csv (movie id and movie name)
- data/movie_ID_sim_movie_ID.csv (pairs of similar movies)

Getting Started:
Extract the ZIP, keep the folder structure unchanged, open Lab5.ipynb, and run the cells in order. All libraries are imported in the first code cells; if one is missing, install it in the same kernel and restart.

Output Guidelines:
print() for values, display() for DataFrames, plt.show() for plots. Follow the variable names given in each exercise.

Submission:
Run all cells, save Lab5.ipynb with outputs included, zip it, and upload the .zip file to Moodle.

Lab Sections:
Part 1: Loading the two files, building an undirected graph, drawing it
Part 2: Average degree, connected components, diameter, average path length, PageRank
Part 3: Jaccard similarity and movie recommendations on the same graph