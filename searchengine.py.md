Here is a short document of the searchengine module

```python
class SearchEngine:
    """
    A Search Engine class responsible for computing TF-IDF scores and assessing 
    similarities within the documents using cosine similarity.
    
    Attributes
    ----------
    tf_idf_dict : Dict[str, npt.NDArray]
        A dictionary containing the TF-IDF scores for each word across all documents.
    tf_idf_sentences_dict : Dict[str, npt.NDArray]
        A dictionary containing the TF-IDF scores for each sentence within a document.
    dp : DataProcessor
        An instance of DataProcessor class to preprocess and tokenize the text data.
    
    Methods
    -------
    __init__(self, paths: List[str])
        Class constructor which initializes the TF-IDF attributes and DataProcessor object.
        
    tf_word_in_all_docs(self, word: str)
        Calculates the term frequency of a word across all documents.
        
    tf_word_in_one_sentence(self, word: str, sentence_str: str)
        Calculates the term frequency of a word within a single sentence.
        
    tf_word_in_doc_sentences(self, word: str, doc_index: int)
        Calculates the term frequency of a word for each sentence in a document.
        
    idf_word_in_all_docs(self, word: str)
        Calculates the inverse document frequency of a word across all documents.
        
    idf_word_in_doc(self, word: str, doc_index: int)
        Calculates inverse document frequency of a word within a specific document.
        
    calculate_tf_idf_all_docs(self)
        Computes the TF-IDF scores for each word across all documents.
        
    calculate_tf_idf_doc(self, doc_index: int)
        Computes the TF-IDF scores for each word for a specific document.
        
    cosine_similarity_of_doc(self, query: str, doc_index: int)
        Computes the cosine similarity between a query and a document.
        
    cosine_similarities_docs(self, query: str)
        Computes the cosine similarities between a query and all documents.
        
    cosine_similarity_of_sentence(self, query: str, doc_index: int, sentence_index: int)
        Computes the cosine similarity between a query and a sentence within a document.
        
    cosine_similarities_doc_sentences(self, query: str, doc_index: int)
        Computes the cosine similarities between a query and all sentences in a document.
        
    get_word_with_highest_tf_in_doc(self, doc_index: int)
        Finds the word with the highest term frequency in a document.
        
    get_top_five_idf_words_in_doc(self, doc_index: int)
        Retrieves the top five words with the highest inverse document frequency in a document.
    """
```