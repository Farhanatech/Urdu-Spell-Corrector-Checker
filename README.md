# Urdu Spell Corrector 

A simple Urdu spell correction tool based on **Levenshtein Distance**. The system compares the input word with a dictionary of Urdu words and returns the closest matches.

##  Features

* Uses **edit distance (Levenshtein Distance)** to identify spelling mistakes.
* Suggests the **top closest correct words**.
* Works on individual Urdu words.

##  Technologies Used

* Python
* Levenshtein distance algorithm
* Urdu words dictionary (text file)

##  How to Run

1. Open the notebook: `Urdu Spell Corrector.ipynb`
2. Run all cells.
3. Enter any incorrect Urdu word.
4. The system will show similar words based on minimum edit distance.

##  Project Structure

```
Urdu Spell Corrector.ipynb
words.txt  # Urdu dictionary file
```

##  Output Example

* Input: غلط لفظ
* Output: Correct word suggestions with minimized distance.


