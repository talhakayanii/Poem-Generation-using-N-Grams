# Poem Generation using N-Grams
## Description:

This project generates poems in the style of Shakespeare or Robert Frost using n-gram models (unigrams, bigrams, and trigrams). By processing text from both Shakespeare's and Robert Frost's works, the system learns the patterns and structures of their language, allowing for the generation of random verses that mimic their styles.

## Features:

N-Gram Models: The project creates unigram, bigram, and trigram models to represent word relationships in the source texts.

Random Verse Generation: Based on the selected n-gram model, it generates random verses with a defined structure.

Shakespeare & Frost Styles: Allows the user to choose between generating a poem in Shakespeare's or Robert Frost's style.

Interactive Input: Users can input their choice of style, and the system will generate poems accordingly.

## Key Steps:

Text Tokenization: Tokenizes the works of Shakespeare and Robert Frost using word_tokenize from the nltk library.

N-Gram Model Generation: Creates unigram, bigram, and trigram models from the tokenized texts.

Verse Generation: Based on the n-gram model, random verses are generated, with the first word chosen based on capitalization (to start the verse properly).

Poem Output: The user can choose the style of the poem, and the program generates a poem with 3 stanzas, each containing 4 verses.
