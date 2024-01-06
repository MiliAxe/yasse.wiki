Here is a short document of the visualizer module
```python
class Visualizer:
    """
    A class used to convert the TF-IDF and Cosine Similarity data structure into a visualizable format.
    
    Attributes
    ----------
    tf_idf_matrix : csr_matrix
        A CSR matrix of raw TF-IDF data (CSR stands for Compressed Sparse Row)
    tf_idf_word_index : Dict[int, str]
        A dictionary to map the indexes to the words
    searchengine : SearchEngine
        A search engine to take the data from
    
    Methods
    ----------
    __init__(self, *args)
        Class constructor, initialize the search engine by passing a search engine directly or passing a list of paths to make a search engine
    
    generate_tfidf_word_dict(self)
        Initializes the tf_idf_word_index dictionary
    
    generate_tfidf_matrix(self)
        Initializes the tf_idf_matrix using vstack array and then transposing it
    
    decompose_to_2d(self)
        Converting the raw data array into a 2D visualizable array
    
    compute_clusters(self, cluster_count)
        Fitting the data into different clusters using kmeans imported from sklearn library
    
    plot_clusters(self)
        Plotting all of the data clustered and visualizable
    """
```