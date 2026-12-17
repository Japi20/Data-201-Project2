# Data-201-Project2

How accurately can a regression tree and a random forest estimate how far a candidate protein structure deviates from its experimental reference?

In this [analysis](Data_201_Project_2.ipynb), I used nine physicochemical properties to predict that deviation, measured by root mean square deviation (RMSD) in ångströms (Å). Each row in [CASP.csv](CASP.csv) represents one candidate structure, called a *decoy*. A single protein can have many decoys.

I randomly split the decoys into training (70%) and test (30%) sets. On the same test set, the random forest had a prediction error (RMSE) of **3.606 Å**, about 30% lower than the single regression tree’s **5.163 Å**.

## What counts as an unseen example?

Imagine training a facial recognition model to decide whether two photographs show the same person. You have 100 photographs of each person.

- **Random split by photograph.** Can the model match new photos of people it saw during training?
- **Grouped split by person.** Can it do the same for people it has never seen?

Both questions are valid. The difference is what the model has seen before. Here, each protein corresponds to a person and each decoy to a photograph. Even after removing duplicate rows, two different decoys can still represent the same protein.

Because `CASP.csv` has no protein identifiers, I couldn’t check whether decoys of the same protein appeared in both sets. The results tell us which model performed better on unseen decoys. They leave open how well either model would perform on entirely unseen proteins.

That distinction motivated my DATA 201 final project. Using a dataset with protein identifiers, I can compare random and grouped splits directly. **How much does prediction error change when we hold out entire proteins instead of individual decoys?**
