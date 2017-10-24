## Resources:
* Arrow functions, `map()`, `reduce()`:
    * [Exploring JS Book](http://exploringjs.com/es6/ch_core-features.html#sec_from-func-expr-to-arrow-func)
    * [FunFunFunction Video](https://www.youtube.com/watch?v=6sQDTgOqh-I)
    * [map documentation](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/map), [reduce documentation](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/reduce)
* Bayesian Classification:
    * [A2Z notes](http://shiffman.net/a2z/text-analysis/#naive-bayesian-text-classification)
    * [A Plan for Spam by Paul Graham](http://www.paulgraham.com/spam.html)
    * [JS Bayes Classifier](https://github.com/shiffman/bayes-classifier-js) (in progress)
* Word2Vec
    * [Allison Parrish Tutorial](https://gist.github.com/aparrish/2f562e3737544cf29aaf1af30362f469)
    * [JS word2vec code](https://github.com/shiffman/p5-word2vec) (in progress)
* Tracery and CFG:
    * [A2Z Notes](http://shiffman.net/a2z/cfg/)
    * [Tracery](http://tracery.io/)

## Assignment (Due Tues, Oct 24)

Create an exercise around one of the following three topics (or combine more than one!). Feel free to build on top of something you've done previously this semester or start something new. There are a lot of ideas below, just pick one small thing to try!

### Bayesian Classification
* Use the [Bayes Classifier](https://github.com/shiffman/bayes-classifier-js) library to build a simple example that classifies text according to some training data. What happens with training data from user input vs. larger datasets from, for example, [Project Gutenberg](https://www.gutenberg.org/).
* Contribute to the [Bayes Classifier](https://github.com/shiffman/bayes-classifier-js) library itself: [list of issues](https://github.com/shiffman/bayes-classifier-js/issues)
* Try one of these other two Bayes classifier libraries: [TTEZEL](https://github.com/ttezel/bayes), [NODE NATURAL](https://github.com/NaturalNode/natural#classifiers)
* Create a visualizaton to explain Bayesian reasoning: For inspiration you might consider this [Explaining Bayesian Problems](https://www.youtube.com/watch?v=D8VZqxcu0I0) video or [The Monty Hall Problem](https://en.wikipedia.org/wiki/Monty_Hall_problem).

### Word2Vec
* Using the [color vectors example](https://github.com/shiffman/p5-word2vec/tree/master/word_color_vectors), compute the average color of a text or try one of the other ideas described in [Allison Parrish's tutorial](https://gist.github.com/aparrish/2f562e3737544cf29aaf1af30362f469)
* Contribute to the [word2vec library](https://github.com/shiffman/p5-word2vec) itself: [list of issues](https://github.com/shiffman/p5-word2vec/issues)
* Compute the average vector for a chunk of text (sentence, paragraph, longer text). Then display the words closest to that average vector.
* Experiment with poetry generation using word vectors and average sentence vectors as in [Allison Parrish's tutorial](https://gist.github.com/aparrish/2f562e3737544cf29aaf1af30362f469).
* Try generating word vectors by training off of your own data. Investigate [gensim](https://radimrehurek.com/gensim/models/word2vec.html)

### Context-Free Grammars
* Invent your own grammar and use one of the [existing examples](https://github.com/shiffman/A2Z-F17/tree/master/week7-word2vec-cfg) to generate text with it.  [There](http://www.cs.utsa.edu/~wagner/CS3723/grammar/examples2.html) [are](http://cs.union.edu/~striegnk/courses/nlp-with-prolog/html/node37.html) [lots](http://marvin.cs.uidaho.edu/Teaching/CS445/grammar.html) of [example grammars](http://matt.might.net/articles/grammars-bnf-ebnf/) you can find online, though you will likely have to reformat them to be the grammar syntax from my example or JSON.
* Rework any of the example programs to use something other than text (or, at least, text that represents language) as its basic unit. For example: musical notes, songs in playlists, pixels in an image, shapes in a drawing, etc.
* Build a grammar that pulls its terminal words from [Wordnik](https://www.wordnik.com/).
* Build a grammar based on a source text [as demonstrated here](https://shiffman.github.io/A2Z-F17/week7-word2vec-cfg/04_cfg_generate_grammar/) — [source code](https://github.com/shiffman/A2Z-F17/tree/master/week7-word2vec-cfg/04_cfg_generate_grammar).  
* Getting results from a context-free-grammar can be tricky. Consider a twitter bot, and the conciseness of 140 characters.  Something short and sweet, highly structured ideas may work well:
    * A coffee drink order generator.
    * An apology generator.
    * An ITP project idea generator.
    * A knock knock joke generator.

## Questions?
* add your question here (name)

## Homework Links
* name, links, etc.
* Koji, [learn about nltk and gensim](https://github.com/orz-orz-orz-orz-orz/a2z/tree/master/week7)
* Nouf - 
* Yeseul -- 
* Richard -- [Word2Vec - 2Color....2WordAgain](https://www.richardlapham.com/itp/2017/10/24/color-word2vec)
* Michael -- [Forest : Tree - (context free music)](https://iamnotdocumentedyetbutiamavailablefordemo.mgs.nyc/)
* Swapna
* Melissa --
* Tong --
* Jenn -- [Good News Generator, using Tracery example](https://jenntis.github.io/A2Z-Week7/)
* Laura -- 
* Kenzo --
* Nitish -- 
* Paula -- [Even dreams think](http://www.paulaleonvendagar.com/2017/10/24/poetry-with-markov-and-rita/)
* Annie --
* Utsav --
* Zach --
