Here is a short document about the structure of the module:

```python
class DataProcessor:
    """
    A class used to process and analyze text data from documents.
    
    Attributes
    ----------
    paths : List[str]
        A list of file paths to be processed
    occur_dict : Dict[str, Dict[int, npt.NDArray]]
        A dictionary holding the occurrence count of each word in every document
    sentences_size : List[int]
        A List holding the number of sentences per document
    sentences : List[List[set]]
        A nested list containing sets of words for each sentence in every document
    word_count_in_each_doc : npt.NDArray
        A numpy array counting words in each document

    Methods
    -------
    __init__(self, path=None)
        Class constructor, initializes the paths list, and adds file if a path is provided
        
    add_dir(self, dir)
        Adds all files in the given directory to the paths list
        
    add_file(self, path)
        Adds a single file path to the paths list
        
    all_sentences(self)
        Creates a list of SentencePosition instances for all sentences with words present
        
    sentence_positions(self, word)
        Fetches the positions of all sentences that contain the given word
        
    generate(self)
        Processes the documents and populates occur_dict with word occurrences
        
    get_closest_word_all_docs(self, word)
        Returns the closest word to the given word across all documents
        
    get_closest_word_doc(self, word, doc_index)
        Returns the closest word to the given word in a specific document
        
    check_word(self, word)
        Checks if the word is present in the occur_dict, raises KeyError if not
        
    sentence_at(self, sp)
        Gets the sentence at a given document and sentence index
        
    document_sentences(self, doc_index)
        Fetches all sentences from a specified document
        
    occurences(self, word)
        Returns total occurrences of a word across all documents
        
    document_occurences(self, word, index)
        Returns the number of occurrences of a word in a specified document
        
    count_sentences_in_document(self, doc_index)
        Counts the number of sentences in a given document
        
    count_sentences_with_word_in_document(self, word, doc_index)
        Counts sentences that contain the specific word in a given document
        
    docs_occurances_list(self, word)
        Returns a numpy array of word occurrences in all documents
        
    document_words(self, doc_index)
        Retrieves all unique words from a specific document
        
    __str__(self)
        Returns a string representation of the occurrence dictionary
    """

@dataclass
class SentencePosition:
    """
    Data class used by the DataProcessor to keep track of the position of sentences.
    
    Attributes
    ----------
    doc_index : int
        The document index in the list of documents
    sentence_index : int
        The sentence index within a document
    """

def sentencize(text: str) -> List[str]:
    """
    Splits a string into a list of sentences using a simple regex.
    
    Parameters
    ----------
    text : str
        A string containing text that needs to be split into sentences
        
    Returns
    -------
    List[str]
        A list of sentences
    """

def tokenize(text: str) -> List[str]:
    """
    Tokenizes a string by converting it to lower case, removing punctuation,
    and splitting into words.
    
    Parameters
    ----------
    text : str
        A string of text that needs to be tokenized
        
    Returns
    -------
    List[str]
        A list of words
    """
```