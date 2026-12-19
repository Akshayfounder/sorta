# Sorta

A text classifier that trains on your own study questions, inside the browser tab. No server, no downloaded model, no account.

## Why

Students drown in their own questions. A chapter leaves forty doubts behind, all written in the same flat list, and the useful ones, the ones that actually block the next hour of study, are invisible in it. Sorta learns from a handful of examples which of your questions are the ones you are stuck on and which are the ones you already own, then sorts the rest.

The point is that the model is yours. It trains on your examples, in your tab, in under a second, and you can read what it learned.

## What it does

- Paste training examples as `label | question`, a few per label
- Press train: a multinomial naive Bayes classifier is built in the page
- See the holdout accuracy: the last example of each label is held back, the model trains on the rest, and the score is what it got right
- See the strongest words per label, so the model is inspectable rather than magic
- Paste new questions and get a label, a confidence, and a warning when the top two labels are close

## How it works

Tokenise (lowercase, strip punctuation, drop stopwords), count words per label, then classify with naive Bayes: the log prior of each label plus the summed log likelihood of each word, with Laplace smoothing so an unseen word never zeroes a label. Confidences come from a softmax over the label scores, and the margin between the top two decides whether the answer is "clear enough" or "worth checking by hand".

Everything is plain JavaScript in one HTML file. Nothing is stored, nothing is sent anywhere, and there is no model download: the model is the counts, and the counts come from what you typed.

## Honest limits

It learns words, not meaning. With five examples per label the holdout score is noisy, and the page says so instead of hiding it. It is a sorting aid, not a grader: the close-call warning exists because the tool knows when it is guessing.

## Run it

Open `index.html`. It trains on the built-in example as soon as the page loads.

## Licence

MIT.
