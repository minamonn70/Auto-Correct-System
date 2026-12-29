# Auto-Correct System

A Python/Jupyter Notebook implementation of a word auto-correction system built from a text corpus. The project processes **Shakespeare's text**, calculates word probabilities, generates likely spelling corrections, and demonstrates minimum edit distance using dynamic programming.

## Features

- Reads and preprocesses the text corpus.
- Counts unique words and calculates each word's probability.
- Generates spelling candidates by applying:
  - Letter deletion
  - Adjacent-letter switching
  - Letter replacement
  - Letter insertion
- Finds corrections at one or two edit distances.
- Calculates the minimum edit distance between two strings.
- Builds and displays a dynamic-programming edit-distance matrix.

## Project Files

| File | Description |
| --- | --- |
| `Auto Correct System.ipynb` | Main Jupyter Notebook containing the implementation and examples |
| `shakespeare.txt` | Text corpus used to build the vocabulary and word probabilities |
| `README.md` | Project documentation |

## How It Works

1. The corpus is converted to lowercase and split into words.
2. A word-frequency dictionary is created from the corpus.
3. Each word's probability is calculated as:

   `word frequency / total number of words in the corpus`

4. When a word is checked, the system looks for:
   - The word itself if it is already in the vocabulary
   - Words in the vocabulary that are one edit away
   - If none exist, words in the vocabulary that are two edits away
5. The minimum edit distance module calculates how many insertions, deletions, and substitutions are needed to transform one string into another.

## Requirements

- Python 3.9 or newer
- Jupyter Notebook or JupyterLab

The notebook uses:

- `numpy`
- `pandas`

The Python standard library modules `re` and `collections.Counter` are also used.

## Installation

Open PowerShell or Command Prompt in the project directory and create a virtual environment:

```powershell
cd D:\Auto-Correct-System
py -m venv .venv
.\.venv\Scripts\Activate.ps1
```

Install Jupyter and the required packages:

```powershell
python -m pip install --upgrade pip
python -m pip install jupyterlab notebook numpy pandas
```

If PowerShell blocks virtual-environment activation, enable it for the current PowerShell process:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\.venv\Scripts\Activate.ps1
```

## Running the Project

1. Activate the virtual environment:

   ```powershell
   cd D:\Auto-Correct-System
   .\.venv\Scripts\Activate.ps1
   ```

2. Start JupyterLab:

   ```powershell
   jupyter lab
   ```

   Alternatively, use Jupyter Notebook:

   ```powershell
   jupyter notebook
   ```

3. Open `Auto Correct System.ipynb`.
4. Run all cells in order with **Run All**.

Keep the notebook in the project directory so that `shakespeare.txt` can be found by `process_data('shakespeare.txt')`.

## Example Usage

The notebook demonstrates correction for `brazil`:

```python
my_word = 'brazil'
corrections = get_corrections(my_word, probs, vocab, 2, verbose=True)

for word, probability in corrections:
    print(word, probability)
```

It also calculates the edit distance between two strings:

```python
matrix, minimum_edits = min_edit_distance('waht', 'what')
print('Minimum edits:', minimum_edits)
print(matrix)
```

## Editing or Extending the Corpus

Replace or update `shakespeare.txt`, then rerun the notebook from the beginning. The vocabulary and probabilities will be rebuilt from the new text file.

To test another misspelled word, change `my_word` in the correction example and rerun that notebook cell.
