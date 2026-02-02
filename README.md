# Combinatorics-Applet

An interactive Jupyter notebook applet for exploring combinatorics concepts including factorials, permutations, and combinations.

## 🚀 Quick Start - Run Interactive Notebook

### Option 1: Run on Binder (Recommended - No Installation Required)

Click the badge below to launch the interactive notebook in your browser:

[![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/rebekahkuss/Combinatorics-Applet/HEAD?labpath=combinatorics_applet.ipynb)

This will open the notebook in a live environment where you can interact with all the widgets and modify the code.

### Option 2: Run Locally

If you prefer to run the notebook on your own computer:

1. **Clone the repository:**
   ```bash
   git clone https://github.com/rebekahkuss/Combinatorics-Applet.git
   cd Combinatorics-Applet
   ```

2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

3. **Launch Jupyter Notebook:**
   ```bash
   jupyter notebook combinatorics_applet.ipynb
   ```

## 📚 What's Inside

The notebook includes interactive calculators for:

- **Factorial Calculator** - Calculate n! for any number
- **Permutations Calculator** - Calculate P(n, r) = n! / (n-r)!
- **Combinations Calculator** - Calculate C(n, r) = n! / (r! × (n-r)!)
- **All-in-One Calculator** - Compare all three concepts side-by-side

Each calculator features interactive sliders that update results in real-time as you adjust the values.

## 🎓 Educational Use

This applet is perfect for:
- Learning combinatorics concepts
- Teaching mathematics courses
- Exploring relationships between permutations and combinations
- Quick calculations for homework or research

## 🛠️ Adding Your Own Code

To add your own Jupyter notebook code to this repository:

1. Create your Jupyter notebook (`.ipynb` file) with your applet
2. Add any required Python packages to `requirements.txt`
3. Commit and push your changes to the repository
4. The Binder link will automatically work with your new notebook

## 📝 Requirements

- Python 3.10+
- ipywidgets
- jupyter
- notebook

All dependencies are listed in `requirements.txt` and will be installed automatically when using Binder.

## 🤝 Contributing

Feel free to add more combinatorics calculators or improve existing ones! Some ideas:
- Multinomial coefficients
- Stirling numbers
- Bell numbers
- Catalan numbers

## 📄 License

This project is open source and available for educational purposes.