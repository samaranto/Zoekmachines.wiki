This function classifies a given document and can be used for several datasets (titel, vraag or both). it uses the 
 multinonial  
NB. It tokenizes the input document and stips all stop words.


    def applyMultinomialNB(prior,condprob,collumn, d_index):
    words_corpus = load_obj('BoW_' + collumn + '_all')
    d = return_document(collumn, d_index)
    d = nltk.word_tokenize(d)
    V = load_obj('BoW_' + collumn + '_all')
    score = dict()
    min_index = 0
    for ministry in ministry_indexes:
        score[ministry] = math.log10(prior[min_index])
        for term in d:
            if term == '':
                continue
            index = find_index(term, collumn, words_corpus)
            if index == None:                                       # skip stop words
                continue
            score[ministry] += math.log10(condprob[index][min_index])
        min_index += 1
    arg_max = max(score.values())
    for key in score:
        if score[key] == arg_max:
            return key
        
    # example
    applyMultinomialNB(load_obj('prior_titel'),load_obj('condprob_titel'),'titel', 0)