## Problem
A common problem, particularly with data coming from Instagram, that the tag is a composition of many words, sometime sentences, condensed in one string, for example ```#awesomedayofmylife```

This string is easily understandable for a human but not for computer, and to be able to analyze correctly the tag (and don't lose information) we need to split it in the correct form ```aweseome day of my life```, and not in something like ```a we some day of my life``` 

## Solution 
The current solution based on *NLP* is to use a corpus (*brown* form *NLTK*) and to create a word list with relative frequency and to find between all the possible combination the one that maximize the probability:
```
p("awesome day of my life") = p("awesome")*p("day")*p("of")*p("my")*p("life")
```
To do so we have to compute all possible sub sentences of the tag and to check every of it, the solution used is an iterative function:
```python
    def recursive_split(self, term):
        if len(term) == 1:
            return self.freq(term), [term]
        if self.find_word(term):
            max_freq = self.freq(term)
        else:
            max_freq = 0
        res = [term]
        for i in range(len(term), 0, -1):
            word = term[0:i]
            if self.find_word(word):
                ff = self.freq(word)
                fr, rest = self.recursive_split(term[i:])
                ff = ff*fr
                if ff > max_freq:
                    max_freq = ff
                    res = [word]
                    res.extend(rest)
        return max_freq, res
```
This function return the parsed sentence as well as its probability
## Performance

The initial performance of the algorithm were very bad, around 1s to split ```#dayofmylife``` and more than 10s to parse ```#awesomedayofmylife``` due to some performance issues of *NLTK*, for this reason I choose to transfer the frequency list in a dictionary and use it to compute the probability, now for the tag ```#awesomedayofmylife``` it takes only 0.0003s to split it correctly

## Results
A real example can be tested using the ```demo_split.py```, the output should be something like:
```
makeupartist -> makeup artist
somewhere -> somewhere
life -> life
beautyblogger -> beautyblogger
timeflies -> time flies
instadaily -> instadaily
like44like -> like 44 like
makeuplife -> makeup life
workinggirl -> working girl
lifeofadventure -> life of adventure
letsgosomewhere -> lets go somewhere
```

**Over the top 1000 English hash tag it has percision of 91.7% and it takes 0.04s to split all 1000 tags (average per tag 0.04ms)**

The major problem is the corpus the is not updated with current web terms, as *blog, blogger, instagram, iphone etc*
