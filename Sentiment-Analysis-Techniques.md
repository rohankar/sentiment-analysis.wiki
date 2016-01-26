We use Sentiment analysis as a classification technique to extract and process any emotional information from the text(traditionally) while[some researchers](http://arxiv.org/abs/1411.5731) are specifically focused on performing the same techniques on images.

You can read more about it [here](http://www.technologyreview.com/view/533061/neural-network-rates-images-for-happiness-levels/).

The simplest form of sentiment analysis is to use a dictionary of positive and negative words. Each word in a sentence has a score, typically +1 for positive sentiment and -1 for negative. Then, we simply add up the scores of all the words in the sentence to get a final sentiment total. Clearly, this has many limitations, one of them being it totally ignores the context surrounding the word. For example, in our simple model the phrase “not good” may be classified as 0 sentiment, given “not” has a score of -1 and “good” a score of +1. A human would likely classify “not good” as negative, despite the presence of “good”.

