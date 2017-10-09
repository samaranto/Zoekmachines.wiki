Computing the mutual information was first done for one term in a class. And then iteratively being looped over all terms in all classes. It was however time consuming and could have been done more efficiently using for example an inverted index.
The implementation is as follows:

    def mutual_information_vraag(t,c):
        N1 = N11_N01_vraag(t,c)
        N11 = N1[0]
        N01 = N1[1]
        N2 = N10_N00_vraag(t,c)
        N10 = N2[0]
        N00 = N2[1]
        N11 += 1
        N01 += 1
        N10 += 1
        N00 += 1
        N += 4

        step1 = (N11 / N) * np.log2((N * N11 / ((N11 + N10) * (N11 + N01))))
        step2 = (N01 / N) * np.log2((N * N01 / ((N01 + N00) * (N11 + N01))))
        step3 = (N10 / N) * np.log2((N * N10 / ((N11 + N10) * (N10 + N00))))
        step4 = (N00 / N) * np.log2((N * N00 / ((N01 + N00) * (N10 + N00))))
        mutualinformation_tc = step1 + step2 + step3 + step4
        return np.nan_to_num(mutualinformation_tc)

And for all terms in all classes:

    def all_ml_title():
        files = load_obj('BoW_titel_all')
        for c in ministries:
            mutual_dict = {c: mutual_information_title(t,c) for t in files}
            print mutual_dict.most_common(10)
        return mutual_dict
    alltitle = all_ml_title()