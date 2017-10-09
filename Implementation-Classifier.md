    def train_multinomial_NB(min_indexes, ministries, collumn):
        words_corpus = load_obj('BoW_' + collumn + '_all')
        n = len(kvrdf.vraag)
        condprob = np.zeros((len(words_corpus), len(ministries)))
        prior = np.zeros(len(ministries))
        for i in range(0, len(ministries)):
            ministry = ministries[i]
            class_indexes = min_indexes[ministry]
            n_c = len(class_indexes)
            prior[i] = n_c / n 
            words_c = load_obj('BoW_' + collumn + '_' + ministry)
            words_in_class = sum(words_c.values()) + len(words_c) # add one smoothing
            print words_in_class  
            for j in range(0, len(words_corpus)):
                key = words_corpus.keys()[j]
                condprob[j][i] = (words_c[key] + 1) / words_in_class # add one smoothing
        save_obj(condprob, "condprob_" + collumn)
        save_obj(prior, "prior_" + collumn)
        return 1
