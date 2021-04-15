
    words(): list of str
    sents(): list of (list of str)
    paras(): list of (list of (list of str))
    tagged_words(): list of (str,str) tuple
    tagged_sents(): list of (list of (str,str))
    tagged_paras(): list of (list of (list of (str,str)))
    chunked_sents(): list of (Tree with (str,str) leaves)
    parsed_sents(): list of (Tree with str leaves)
    parsed_paras(): list of (list of (Tree with str leaves))
    xml(): A single xml Element
    Treeraw(): unprocessed corpus contents
