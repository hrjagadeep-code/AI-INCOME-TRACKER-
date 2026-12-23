# **AI Income Management Tracker**

An AI/ML-powered Income Management Tracker and customer segmentation tool built with **K-Means Clustering** and **Gradio**. It analyzes **Monthly Income** and **Spending Score** to group users into spending segments and visualize where new customers fall in real time.

---

## **Requirements**

- **Python** 3.9 or higher (or **Google Colab**)
- **Libraries:**
  ```text
  InstallationClone the repositoryBashgit clone [https://github.com/hrjagadeep-code/AI-INCOME-TRACKER-.git](https://github.com/hrjagadeep-code/AI-INCOME-TRACKER-.git)
cd AI-INCOME-TRACKER-
Install the required packagesBashpip install pandas numpy matplotlib scikit-learn gradio
Run the notebookOpen INOME_MANGEMENT_TRACKER.ipynb in Google Colab or Jupyter Notebook.Upload kmeans_customer_dataset.csv to /content/kmeans_customer_dataset.csv (if the file is missing, the notebook automatically generates a 200-row sample dataset using numpy).Run the cell to launch the Gradio web interface (generates a public share link).Core Functions & WorkflowData Preprocessing (StandardScaler): Extracts Monthly_Income and Spending_Score from the dataset and standardizes the features so both scales are balanced.K-Means Model (KMeans): Trains an unsupervised clustering model (n_clusters=3, random_state=42) to divide users into 3 segments (Cluster 0, Cluster 1, Cluster 2) and computes original-scale centroids via inverse_transform.predict(income, score):Accepts a user's Monthly Income and Spending Score.Scales the input and predicts the matching cluster.Generates a Matplotlib scatter plot showing all clusters, cluster centroids (X markers), and the new user's position (red * marker).Gradio Interface (gr.Interface): Provides interactive sliders for Monthly Income (0–120) and Spending Score (1–100), displaying the predicted cluster label alongside the live visualization plot.Project FilesAI-INCOME-TRACKER-/
├── INOME_MANGEMENT_TRACKER.ipynb   # Main ML notebook & Gradio app
├── kmeans_customer_dataset.csv     # Income & spending dataset
└── README.md                       # Project documentation
LicenseThis project is open source and available under the MIT License.Code snippet
Click **Add a README** on your repository pag
  numpy
  matplotlib
  scikit-learn
  gradio
