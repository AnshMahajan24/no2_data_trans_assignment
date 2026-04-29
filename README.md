## Overview

This project performs a nonlinear transformation on NO₂ (Nitrogen Dioxide) concentration data and estimates its Gaussian probability density function (PDF).

The goal is to:
-Apply a sinusoidal transformation based on roll number parameters
-Estimate Gaussian parameters (mean and variance)
-Compute the analytical PDF
-Visualize the distribution along with the fitted Gaussian curve

# Mathematical Model
- Transformation
The original NO₂ values 𝑥 are transformed using:
![Formula](1.png)

Where:
a(r)=0.15
b(r)=1.5


This introduces controlled non-linearity into the dataset.

2️⃣ Gaussian Parameter Estimation

After transformation, we estimate:
![Parameter Est](2.png)
	​

# Gaussian PDF
![ ](3.png)

# Requirements

Install dependencies:

```bash
pip install pandas numpy matplotlib
```



# Output

The program prints:
![Values](4.png)

It also displays:
![Curve](5.png)


# Visualization Explanation

Histogram → Empirical distribution of transformed NO₂ data
Smooth curve → Theoretical Gaussian fit

If the curve aligns well with the histogram, the data approximately follows a normal distribution after transformation.

# Learning Objectives

Data preprocessing
Nonlinear transformation
Statistical parameter estimation
Probability density modeling
Data visualization

# Applications

Environmental data analysis
Statistical modeling
Signal transformation studies
Probability distribution fitting